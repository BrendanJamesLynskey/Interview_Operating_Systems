# Lock-Free Patterns — Interview Questions

**Subject:** Operating Systems
**Topic:** Lock-Free Queues, RCU, Hazard Pointers, Memory Reclamation
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is the difference between lock-free, wait-free, and obstruction-free?

**Answer:**

Three progress guarantees, from weakest to strongest:

- **Obstruction-free:** If a single thread runs in isolation (no contention), it will make progress in a bounded number of steps. With contention, it might livelock indefinitely.

- **Lock-free:** At least one thread in the system will make progress in a bounded number of steps. Others might retry forever, but at least someone is advancing.

- **Wait-free:** Every thread will make progress in a bounded number of steps, regardless of what other threads do. No starvation possible.

**Examples:**

- A CAS-loop increment is lock-free: under contention, some threads retry forever, but the winner commits each round.
- A fetch-and-add (x86 `LOCK XADD`) is wait-free: every caller completes in a fixed number of instructions regardless of contention, because the hardware serialises them.
- A compare-and-swap *without* any back-off or helping mechanism is obstruction-free only.

**Practical consequence:**

- **Wait-free is hard.** Designing wait-free data structures is a specialised skill. Most "lock-free" libraries are actually lock-free, not wait-free.

- **Lock-free is usually good enough** for general use. Under realistic contention, the retry chains are bounded by the number of contending threads.

- **Obstruction-free is rarely useful** for production code. It was an intermediate step in the theoretical development but does not provide the guarantees real systems need.

**Interview test:** A candidate who uses "lock-free" and "wait-free" interchangeably is missing a meaningful distinction. Being able to articulate the difference signals knowledge of concurrent data structure theory beyond the cookbook level.

### Q2. Describe a simple lock-free stack (Treiber stack).

**Answer:**

A **Treiber stack** (R. K. Treiber, 1986) is the classic lock-free LIFO. The top-of-stack is a single atomic pointer; push and pop manipulate it via CAS.

```c
struct node { int value; struct node *next; };
_Atomic(struct node*) top = NULL;

void push(int v) {
    struct node *n = malloc(sizeof(*n));
    n->value = v;
    struct node *old_top;
    do {
        old_top = atomic_load(&top);
        n->next = old_top;
    } while (!atomic_compare_exchange_weak(&top, &old_top, n));
}

struct node* pop(void) {
    struct node *old_top, *new_top;
    do {
        old_top = atomic_load(&top);
        if (old_top == NULL) return NULL;
        new_top = old_top->next;
    } while (!atomic_compare_exchange_weak(&top, &old_top, new_top));
    return old_top;
}
```

**How it works:**

- **Push:** Create the new node, set its `next` to the current top, then CAS the top to point at the new node. If another thread changed the top in the meantime, the CAS fails and we retry — rereading the current top.

- **Pop:** Read the current top and its next pointer. CAS the top to `next`. If another thread popped or pushed in between, CAS fails and retry.

**Why it is lock-free:** If N threads are concurrently manipulating the stack, each iteration at most one CAS commits and the others must retry. That one thread always makes progress, so the system advances.

**The ABA trap:**

Pop is vulnerable to ABA. A pop reads `top = A` and `A->next = B`. Before the CAS, another thread pops A, pops B, and pushes A again. The CAS succeeds (top is still A) and sets top to B — but B has been freed!

**Memory reclamation:** This is the hard part of lock-free data structures. You cannot free `A` after popping because some other thread may still have a pointer to it from its own in-flight pop. Solutions (see later questions): hazard pointers, RCU, epoch-based reclamation, tagged pointers.

**When to use a Treiber stack:** High-throughput LIFO access where lock contention dominates. Cache-pathological at high contention due to the single hot atomic variable. For very high rates, use multiple shards or a per-CPU structure.

### Q3. What is Read-Copy-Update (RCU)?

**Answer:**

**RCU** is a synchronisation mechanism optimised for data structures where reads vastly outnumber writes. Readers never acquire locks; writers create new copies and swap pointers atomically.

**Pattern:**

1. **Reader:** Dereference a shared pointer, read the data, mark that the read is complete (for kernel RCU, this is implicit at scheduler or preemption points).

2. **Writer:** Make a complete copy of the data structure, modify the copy, atomically swap the shared pointer to the new version.

3. **Reclamation:** The old version cannot be freed immediately — readers might still be using it. Instead, wait for a **grace period** — a time after which no reader could possibly still be using the old version — then free.

**Kernel RCU example:**

```c
// Reader (no locks!)
rcu_read_lock();
struct foo *p = rcu_dereference(shared_ptr);
use(p);
rcu_read_unlock();

// Writer
struct foo *new_p = kmalloc(...);
*new_p = *old_p;
new_p->field = new_value;
rcu_assign_pointer(shared_ptr, new_p);
synchronize_rcu();   // wait for grace period
kfree(old_p);
```

**Why readers don't need locks:**

- `rcu_read_lock()` and `rcu_read_unlock()` are typically no-ops on preemption-disabled kernels (they just disable preemption), or zero-cost markers on preemptable ones.
- The reader's pointer dereference returns a consistent snapshot: either the old version (still valid, not yet freed) or the new version (complete, because the writer constructed it fully before publishing).
- No atomic operations or barriers in the fast-path read.

**Grace period:**

A grace period is over when every thread has gone through a quiescent state (in Linux kernel RCU: a context switch, or explicit `rcu_read_unlock()` in preemptible RCU). At that point, no thread can be holding a reference to a pre-update version.

**Write cost:** Significant. Creating a copy, publishing it, and waiting for a grace period (typically milliseconds in the Linux kernel) is expensive. RCU only makes sense when reads vastly outnumber writes — say, 100:1 or better.

**When used:**

- Linux kernel uses RCU extensively: directory entries (dcache), routing tables, module lists, file descriptor tables.
- Userspace RCU (via liburcu) is used in some high-performance applications.

**Interview insight:** RCU is one of the few genuinely new synchronisation primitives of the last 30 years and is central to Linux kernel performance. A candidate who understands why readers are lock-free and when RCU outperforms a rwlock shows deep systems knowledge.

---

## Intermediate

### Q4. What are hazard pointers and how do they solve memory reclamation in lock-free code?

**Answer:**

**Hazard pointers** (Maged Michael, 2002) are a memory-reclamation scheme for lock-free data structures. Each thread publishes, in a known location, the pointers it is currently dereferencing ("hazardous"). Before freeing a node, a thread scans all hazard slots to check if any are pointing at it; if so, the free is deferred.

**Mechanism:**

Each thread has N hazard pointer slots. For each slot:

```c
_Atomic(void*) hazard[MAX_THREADS][NUM_HAZARDS_PER_THREAD];
```

**To dereference safely:**

```c
void* safe_load(void **p) {
    void *ptr;
    do {
        ptr = atomic_load(p);
        atomic_store(&hazard[my_tid][0], ptr);  // publish
    } while (ptr != atomic_load(p));  // re-check
    return ptr;
}
```

The loop ensures the hazard pointer was published *before* the value is used, and that the value didn't change in between (which would mean another thread could have freed it).

**To free a node:**

1. Add the node to a thread-local "retired" list.
2. When the retired list grows to some threshold, scan all hazard pointers across all threads. 
3. For each retired node, if no hazard pointer references it, free it. Otherwise keep it.

**Cost:**

- **Read:** One extra atomic store (to publish the hazard pointer) + the re-check. A few extra cycles per dereference.
- **Write:** A full scan of hazard pointers, which is O(N) in the number of threads. Amortised over the retirement batch, typically acceptable.

**Strengths:**

- No grace period wait — freeing happens as soon as it is safe, not after a fixed delay.
- Works with any number of threads without requiring grace-period infrastructure.
- No ABA problem: even if a pointer value repeats, the hazard check prevents reuse of a concurrently-accessed node.

**Weaknesses:**

- Bounded number of hazard pointers per thread — need to know the maximum depth of traversal in advance.
- Scan cost grows with thread count.
- Slightly more complex to implement correctly than RCU.

**Standardisation:** C++26 is expected to include hazard pointers in the standard library as `std::hazard_pointer`, based on Facebook Folly's implementation.

**When to use:**

- You need lock-free reads but cannot tolerate the RCU grace-period wait on writes.
- You want bounded memory usage (RCU's grace period can accumulate deferred-free nodes unboundedly under heavy writer load).
- You are building a general-purpose lock-free data structure library.

### Q5. Explain epoch-based reclamation.

**Answer:**

**Epoch-based reclamation** (EBR) is a simpler, lower-overhead middle ground between hazard pointers and RCU.

**Concept:**

- A global epoch counter increments periodically (e.g., after every N operations or per grace period).
- Each thread, on entering a critical section, reads and publishes the current global epoch into its per-thread "local epoch".
- When a thread retires a node, it tags the node with the current global epoch.
- A retired node can be freed when every thread's local epoch is strictly greater than the node's retirement epoch.

**Mechanism:**

```c
_Atomic(int) global_epoch = 0;
_Atomic(int) local_epoch[MAX_THREADS];

void enter() {
    atomic_store(&local_epoch[tid], atomic_load(&global_epoch));
}

void exit() {
    atomic_store(&local_epoch[tid], INACTIVE);
}

void retire(node *n) {
    n->retire_epoch = atomic_load(&global_epoch);
    my_retired_list.push(n);
}

void try_reclaim() {
    int min_active = INT_MAX;
    for (int t = 0; t < MAX_THREADS; t++) {
        int e = atomic_load(&local_epoch[t]);
        if (e != INACTIVE && e < min_active) min_active = e;
    }
    // Any retired node with epoch < min_active is safe to free.
    for (node *n : my_retired_list) {
        if (n->retire_epoch < min_active) free(n);
    }
}
```

**Why it works:**

- A thread that entered before an epoch bump cannot have seen retirements tagged with later epochs.
- If all active threads are at epoch ≥ E, any node retired with epoch < E is not referenced by anyone and can be freed.
- The global epoch is bumped when all threads have advanced past the current one.

**Comparison with RCU:**

- RCU's grace period is a "wait for all threads to quiesce once". EBR's epoch is a numerical tag that records causality.
- RCU often has tighter integration with scheduler (quiescent states are context switches). EBR is pure user-space.
- EBR reads are slightly more expensive than RCU reads (atomic store on enter) but doesn't require scheduler integration.

**Weakness shared with RCU:** If a single thread stalls inside a critical section (long computation, page fault), its local epoch doesn't advance and reclamation for the entire data structure stalls. Production implementations include fail-safes like "if a thread hasn't advanced in too long, force retire it" or similar.

**Used in:** Crossbeam (Rust), Jun (Java), Facebook Folly, and several academic projects.

### Q6. What is a lock-free MPSC (multi-producer single-consumer) queue, and why is it simpler than MPMC?

**Answer:**

An **MPSC queue** has many producers enqueueing and a single consumer dequeueing. The asymmetry is the simplification.

**The single-consumer advantage:** The consumer does not need atomic operations on the "head" pointer — only one thread ever reads from it. All contention is at the tail, where producers race to append.

**Intrusive MPSC queue (Dmitry Vyukov's design):**

```c
struct node { _Atomic(node*) next; ... };
_Atomic(node*) tail = &stub;
node *head = &stub;  // only consumer touches this

void enqueue(node *n) {
    n->next = NULL;
    node *prev = atomic_exchange(&tail, n);  // claim the slot
    prev->next = n;                           // link to previous tail
}

node* dequeue(void) {
    node *h = head;
    node *next = atomic_load(&h->next);
    if (next != NULL) {
        head = next;
        // h is safe to return (but the consumer may want to keep the stub)
        return h;
    }
    return NULL;  // empty or not yet linked
}
```

**Why this works:**

- **Enqueue:** `atomic_exchange` gives the producer exclusive ownership of "being the previous tail" — no two producers can both be the previous. Then the producer links the previous tail to itself.

- **Dequeue:** The consumer reads `head->next` without any atomic. If it's not NULL, a producer has already linked; the consumer advances head. If it's NULL, the queue appears empty (though a producer might be mid-link).

**Subtlety — the "mid-link" case:**

Between the producer's `atomic_exchange(&tail, n)` and the `prev->next = n`, the tail points at `n` but `prev->next` is still NULL. The consumer sees the old head (which was `prev` before the link) with `next = NULL`. The consumer concludes the queue is empty — even though a new element is about to be linked.

This is the one wrinkle: the MPSC queue can appear empty when it actually has elements in mid-link. The consumer must either:

1. **Busy-wait** on `head->next` for a short while, or
2. **Signal and retry** when it knows new items have been enqueued, or
3. **Accept the false-empty** if the workload can tolerate a delay.

**Comparison with MPMC (Michael-Scott queue):**

An MPMC queue needs CAS on both head and tail, plus careful ABA protection, plus memory reclamation logic. The code is 3× longer and each operation costs more due to CAS retries.

**When to use MPSC:**

- **Event loop thread** (single consumer) receiving events from many producers. Node.js, Rust Tokio, game engines.
- **Logging pipeline** where many application threads write logs that a single logger thread processes.
- **Work-stealing deques** where the owner is the single consumer but others can steal (push to tail only).

**Performance:** A well-tuned MPSC queue on x86 costs ~20 cycles per enqueue under moderate contention — an order of magnitude faster than a mutex-protected queue.

---

## Advanced

### Q7. Describe the Michael-Scott queue and its advantages over the Treiber stack.

**Answer:**

The **Michael-Scott queue** (1996) is a lock-free FIFO queue that supports both enqueue and dequeue from multiple concurrent threads, using only single-word CAS.

**Structure:** A singly-linked list with separate `head` and `tail` pointers. The queue always has at least one dummy node (the head), so the head and tail are never both NULL.

```c
struct node { T value; _Atomic(node*) next; };
_Atomic(node*) head;
_Atomic(node*) tail;
// Initially: head = tail = dummy node
```

**Enqueue:**

```c
void enqueue(T value) {
    node *n = allocate(); n->value = value; n->next = NULL;
    for (;;) {
        node *t = atomic_load(&tail);
        node *next = atomic_load(&t->next);
        if (t == atomic_load(&tail)) {               // consistency check
            if (next == NULL) {
                if (CAS(&t->next, NULL, n)) {        // link new node
                    CAS(&tail, t, n);                 // advance tail (may fail, OK)
                    return;
                }
            } else {
                CAS(&tail, t, next);                  // help: tail was lagging
            }
        }
    }
}
```

**Dequeue:**

```c
bool dequeue(T *out) {
    for (;;) {
        node *h = atomic_load(&head);
        node *t = atomic_load(&tail);
        node *next = atomic_load(&h->next);
        if (h == atomic_load(&head)) {                // consistency check
            if (h == t) {
                if (next == NULL) return false;       // queue is empty
                CAS(&tail, t, next);                  // help: tail was lagging
            } else {
                *out = next->value;
                if (CAS(&head, h, next)) {            // advance head
                    free(h);  // or defer with hazard pointers
                    return true;
                }
            }
        }
    }
}
```

**The "helping" mechanism:**

When enqueue or dequeue notices the tail pointer is lagging behind the actual last node (because another thread linked but hasn't updated the tail yet), it helps complete the update via CAS. This avoids having threads block waiting for another thread's half-completed operation.

**Key subtleties:**

1. **Consistency checks:** Between reading a pointer and using it, another thread could have advanced. The double-check (`h == atomic_load(&head)`) catches this.

2. **Tail might lag:** The design intentionally does enqueue in two steps (link + advance tail). A thread could be preempted between the two. Other threads help by noticing and completing the advance.

3. **Dequeue on empty queue:** Return false; do not consume the dummy node.

**Advantages over Treiber stack:**

- FIFO ordering, useful for work queues.
- Both ends support concurrent operation (the stack's single top is a hotspot).
- The helping mechanism means stalled threads cannot block the queue's progress.

**Disadvantages:**

- Three CAS operations worst case per op.
- Memory reclamation is still hard — the dequeued node may be referenced by a concurrent dequeue. Requires hazard pointers, RCU, or similar.
- Performance under high contention degrades sharply; throughput plateau is lower than per-queue partitioned designs.

**Real-world use:** Java's `ConcurrentLinkedQueue` is based on Michael-Scott. C++ Boost.Lockfree and folly provide variants.

### Q8. How does RCU's "grace period" actually work in the Linux kernel?

**Answer:**

A **grace period** is a time window after which no thread could still be referencing pre-update versions of RCU-protected data. The kernel must detect when this condition holds, because only then is it safe to free the old data.

**The definition:**

A grace period is ended when *every* CPU has gone through a **quiescent state** since the grace period began. A quiescent state is any moment when a CPU is definitely not inside an RCU read-side critical section.

**Quiescent states include:**

1. **Context switch** — if a CPU context-switches, then whatever was running on it before cannot still be inside an RCU read-side critical section (classical RCU disables preemption during such critical sections).

2. **Idle loop** — if a CPU goes idle, it is not in any critical section.

3. **Return to user space** — a CPU transitioning from kernel to user mode is leaving any kernel RCU critical section.

4. **Explicit `rcu_qs()` call** — for long-running kernel loops, explicit quiescent-state reports.

**The implementation — Tree RCU:**

Linux uses a hierarchical data structure to track grace periods:

1. **Per-CPU:** Each CPU has a bit indicating "has this CPU reported a quiescent state in the current grace period?".

2. **Hierarchy:** CPUs are grouped into "leaf nodes", which are grouped into intermediate nodes, up to a root node. When all CPUs in a leaf report QS, the leaf reports up. When all leaves under a node report, it reports up. When the root reports, the grace period is over.

3. **Parallel scalability:** The tree lets different CPUs update different parts of the hierarchy without contending on a single lock. Essential for large machines.

**Call_rcu and synchronize_rcu:**

- `call_rcu(node, free_func)`: register a callback to be invoked at the end of the next grace period. Writer returns immediately.
- `synchronize_rcu()`: block until a grace period completes. Writer waits.

For high-throughput writers, `call_rcu` is preferred because the writer doesn't block. Callbacks accumulate and are processed in batches when grace periods end.

**Typical grace-period length:** 1–10 ms on a busy system. This is the "latency" of RCU writes — not latency until the write is visible (immediate, at `rcu_assign_pointer`) but latency until the old version can be freed.

**Preemptible RCU:** On `CONFIG_PREEMPT_RCU` kernels, an RCU read-side critical section does *not* disable preemption. Instead, the reader increments a per-task counter on `rcu_read_lock` and decrements on `rcu_read_unlock`. A grace period must wait for all such counters to drop to zero. Enables lower latency for real-time kernels.

**Costs:**

- Callback processing: each grace period may invoke thousands of queued callbacks. If they are expensive, the RCU "grace period kworker" threads become busy.
- Memory overhead: pending callbacks sit in memory until the grace period ends. Under heavy writer load, this can accumulate.
- Writer latency: `synchronize_rcu` is a multi-millisecond wait. Not suitable for synchronous writer paths.

**Why this is elegant:** Readers pay almost nothing (no atomic ops in classical RCU). Writers pay a bit for the wait. The cost is shifted to the side that is rarer, which is the right trade-off for read-dominated data.

### Q9. Explain the "seqlock" and when it outperforms RCU.

**Answer:**

A **seqlock** is a lock primitive optimised for writer-rare, reader-heavy scenarios where the protected data is *small* enough to be read atomically with a version check.

**Structure:**

```c
struct seqlock {
    atomic_uint seq;  // increments on each write
    int data;
};

int read_seqlock(struct seqlock *sl) {
    uint s;
    int value;
    do {
        s = atomic_load(&sl->seq);
        if (s & 1) continue;   // odd = write in progress, retry
        value = sl->data;
        atomic_thread_fence(memory_order_acquire);
    } while (atomic_load(&sl->seq) != s);  // changed during read? retry
    return value;
}

void write_seqlock(struct seqlock *sl, int new_data) {
    atomic_fetch_add(&sl->seq, 1);   // odd
    sl->data = new_data;
    atomic_fetch_add(&sl->seq, 1);   // even again
}
```

**How it works:**

- The sequence number is even when data is consistent, odd while a write is in progress.
- Readers read the seq, read the data, then re-read the seq. If unchanged (and even), the read is valid.
- Writers atomically bump the seq to odd, write the data, then bump to even.
- Readers never hold a lock; writers don't wait for readers. Writers can proceed even if readers are mid-read.

**When it outperforms RCU:**

1. **Small data.** The data must be small enough to read within a single retry — otherwise the retry probability under contention kills throughput. Scalar values, small structs (time, counters, simple statistics).

2. **Rare writes.** Writes force all in-progress readers to retry. If writes are frequent enough, readers retry indefinitely.

3. **No allocation.** Seqlock doesn't require allocating a new version of the data; the write updates in place. RCU requires allocation and free on every write, with a grace period wait.

**Linux kernel examples:**

- **Timekeeping (`jiffies_64`, `xtime`):** Reading the current time happens billions of times per second, written once per tick. A seqlock lets readers run without synchronisation and handles the rare write cleanly.

- **`task->nr_cpus_allowed`:** Per-task CPU affinity, read often, written rarely.

**When it is a bad fit:**

1. **Large data.** If a single read cannot be completed quickly, the probability of a write interrupting grows, forcing repeated retries.

2. **Frequent writes.** Writers bump the seq, and readers always retry. Throughput collapses.

3. **Pointer-indirect data.** If the data contains pointers, the reader might chase a dangling pointer during the retry window. Seqlock only works safely for inline data.

**Interview insight:** Seqlocks are common in kernel code but rare in user-space. Knowing what they are and when they beat RCU is a signal of kernel-level familiarity.

### Q10. Why is "memory_order_seq_cst" expensive on ARM but free on x86?

**Answer:**

The C11/C++11 `memory_order_seq_cst` requires that there be a single total order of all sequentially-consistent operations across all threads. This is the strongest memory order — no reordering is allowed, and operations appear in a global order consistent with program order on each thread.

**On x86:**

x86 already provides **Total Store Order (TSO)**, which is almost sequentially consistent. Loads appear in program order, stores appear in program order (to any observer), and the only allowed reordering is load-past-older-store-to-different-address (handled by the store buffer).

The cost of seq_cst on x86:

- **Seq_cst load:** Plain `mov`. Free — TSO already orders loads.
- **Seq_cst store:** Must ensure the store is not reordered with later loads. Typically emitted as `mov` + `mfence`, or as `xchg` (which is implicitly fenced on x86). The `mfence` or `xchg` costs ~30 cycles.

So on x86, seq_cst loads are free and seq_cst stores are ~30 cycles. This is "almost free".

**On ARM (weak memory):**

ARM allows arbitrary reordering except around explicit barriers. The default memory order is very weak.

- **Seq_cst load:** Must include a full acquire fence to prevent any subsequent memory op from being reordered before it. ARMv8's `LDAR` provides a one-sided acquire barrier — reasonably cheap, but still pays for the fence.
- **Seq_cst store:** Must include a full release fence + also a full barrier *after* the store to prevent later loads from being reordered before. Typically emitted as `DMB ISH; STLR; DMB ISH` or similar. Costs 20–50 cycles per fence.

So on ARM, both loads and stores of seq_cst variables carry explicit barriers — much more expensive than plain loads/stores.

**Numerical comparison (typical modern cores):**

| Op | x86 | ARM |
|---|---|---|
| Plain load | 4 cycles | 4 cycles |
| Plain store | 1 cycle | 1 cycle |
| Relaxed atomic load | 4 cycles | 4 cycles |
| Acquire atomic load | 4 cycles | 6 cycles (LDAR) |
| Release atomic store | 1 cycle | 6 cycles (STLR) |
| Seq_cst atomic load | 4 cycles | 10-30 cycles |
| Seq_cst atomic store | 30 cycles (xchg or mfence) | 30-50 cycles |

**Why this matters in practice:**

1. **Code written for x86** that uses `seq_cst` heavily often runs much slower on ARM because the costs that were hidden on x86 become explicit.

2. **C11/C++11 default is `seq_cst`.** `std::atomic<int> x; x++;` implies seq_cst. Most lock-free code uses this default and accepts the ARM cost.

3. **`acquire` and `release` are cheaper on ARM** than seq_cst. If you can get away with them, do. Only use seq_cst when you genuinely need the global total order (rare in practice — usually acquire/release suffices).

4. **Cross-architecture benchmarking is essential.** A lock-free algorithm tuned for x86 may need completely different choices on ARM. "Write once, run everywhere" does not mean "perform everywhere".

**Interview insight:** Memory-order costs are a production reality on mobile and server ARM, and they're a frequent source of performance surprises when code moves between architectures. A candidate who understands the asymmetry demonstrates real experience with concurrent systems beyond x86.
