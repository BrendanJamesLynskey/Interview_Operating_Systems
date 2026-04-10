# Locks and Atomics — Interview Questions

**Subject:** Operating Systems
**Topic:** Spinlocks, Mutexes, Futex, CAS, Memory Barriers
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is an atomic operation and why can't you use a regular read-modify-write?

**Answer:**

An **atomic operation** executes as a single indivisible unit from the perspective of other threads. Either the full operation has happened or none of it has — there is no intermediate state that another thread can observe.

**Regular read-modify-write (RMW) is not atomic.** Consider `counter++`:

```
1. load  counter → r1
2. add   r1, 1 → r1
3. store r1 → counter
```

Between steps 1 and 3, another thread can also read the old counter, increment, and store — producing a lost update. Both threads see the initial value, both write `initial + 1`, and the counter increases by 1 instead of 2.

**Atomic alternative:** The hardware provides instructions that combine read, modify, and write into a single indivisible operation:

- **x86 `LOCK ADD [counter], 1`** — bus-locked (or cache-line-locked) add.
- **x86 `LOCK XADD [counter], 1`** — returns old value.
- **x86 `LOCK CMPXCHG`** — compare-and-swap (CAS).
- **ARM LL/SC** — load-linked / store-conditional pair. If any other core wrote the line between LL and SC, the SC fails and the operation must retry.
- **RISC-V `amoadd.w`** — atomic memory operation.

**C/C++ layer:** `std::atomic<int> counter; counter.fetch_add(1)` compiles to the hardware atomic. You do not need to write assembly.

**Why this matters:** Any code that claims to be lock-free or uses shared counters across threads must use atomic operations. Doing RMW with regular loads and stores is simply a bug, regardless of how many "volatile" keywords you add.

### Q2. What is a spinlock and when is it appropriate?

**Answer:**

A **spinlock** is a lock where waiters busy-wait (spin) in a tight loop until the lock becomes available, rather than blocking and waking via the kernel.

**Basic implementation (test-and-set):**

```c
void spin_lock(atomic_int *lock) {
    while (atomic_exchange(lock, 1)) { }  // spin
}
void spin_unlock(atomic_int *lock) {
    atomic_store(lock, 0);
}
```

**Improved (test-and-test-and-set):**

```c
void spin_lock(atomic_int *lock) {
    do {
        while (atomic_load(lock)) { _mm_pause(); }  // spin in cache
    } while (atomic_exchange(lock, 1));
}
```

The inner loop only reads, which does not generate coherence traffic (the line stays in Shared state). Only when the lock appears free does the thread attempt the atomic exchange, which is a coherence-expensive write.

**When spinlocks are appropriate:**

1. **Expected contention is brief** — shorter than the cost of a context switch (~1–5 µs).
2. **Kernel context** where sleeping is impossible (interrupt handlers, kernel critical sections with preemption disabled).
3. **Contention is rare** — the fast path is uncontended.
4. **Real-time systems** that cannot afford the non-determinism of kernel blocking.

**When spinlocks are a mistake:**

1. **Long critical sections** — spinning on a multi-millisecond critical section wastes enormous CPU.
2. **More waiters than CPUs** — at least one spinning thread is not holding the lock and not making progress, causing cascading contention.
3. **User-space with preemption** — if the lock holder gets preempted, waiters spin uselessly until the holder is scheduled again. Can cause priority inversion.

**Hybrid approach — adaptive spinlock:** Spin briefly (maybe 100–1000 iterations), then block via futex. Best of both worlds. Linux's pthread mutex does this in the "adaptive" mode (`PTHREAD_MUTEX_ADAPTIVE_NP`).

### Q3. What is compare-and-swap (CAS) and what is its role in lock-free programming?

**Answer:**

**CAS** is an atomic operation that:

1. Reads the current value of a memory location.
2. Compares it to an expected value.
3. If equal, writes a new value.
4. Returns whether the swap succeeded (or the observed old value).

In pseudocode: `bool cas(addr, expected, new) { atomic { if (*addr == expected) { *addr = new; return true; } else return false; } }`

**Hardware realisation:**
- **x86 `LOCK CMPXCHG`** — single instruction.
- **ARM LL/SC** — load-linked / store-conditional pair; CAS is built on top.
- **RISC-V `amoswap.w`** combined with a compare; or LR/SC.

**Role in lock-free programming:**

CAS enables **optimistic concurrency**: read a value, compute a new one, try to install it with CAS. If another thread changed the value in between, CAS fails and you retry. No locks.

**Canonical example — lock-free increment:**

```c
int atomic_inc(atomic_int *p) {
    int old, new;
    do {
        old = atomic_load(p);
        new = old + 1;
    } while (!atomic_compare_exchange_weak(p, &old, new));
    return new;
}
```

The loop retries if another thread changed `*p` between the load and the CAS. On success, the increment atomically went from `old` to `new`.

**More complex example — lock-free stack push:**

```c
void push(atomic_node_ptr *head, node *n) {
    node *old_head;
    do {
        old_head = atomic_load(head);
        n->next = old_head;
    } while (!atomic_compare_exchange_weak(head, &old_head, n));
}
```

If a different thread pushed (or popped) between the load and the CAS, this thread's CAS sees a different head and retries.

**Complications:**

1. **ABA problem:** A value that changes from A to B and back to A will fool a naive CAS into thinking nothing changed. See `lock_free_patterns.md`.

2. **Unbounded retries under contention:** Under heavy contention, retries compete for the line and starve. Lock-free does not guarantee wait-freedom.

3. **Spurious failure:** `compare_exchange_weak` can fail even when the value is unchanged (on LL/SC architectures where a context switch between LL and SC trips the store-conditional). The algorithm must handle this as just another retry.

**Interview angle:** Being able to write a CAS loop for a simple operation (counter increment, push/pop on a stack) is a standard interview exercise. Understanding *why* the loop must retry, and *when* lock-free still starves, is the senior-level differentiator.

---

## Intermediate

### Q4. What is a memory barrier, and why are they needed in multithreaded code?

**Answer:**

A **memory barrier** (fence) is an instruction that prevents the compiler and the processor from reordering memory operations across it.

**Why they are needed:**

Modern CPUs execute out of order, and caches are not instantly coherent across cores. A store by core 0 may not become visible to core 1 for tens of cycles. Loads and stores by a single core can be reordered by the pipeline — subject to the memory consistency model (TSO on x86, weaker on ARM).

Without barriers, a programmer cannot assume "after I write X, if any other thread sees the new X, they also see my earlier writes". Reordering breaks this.

**Classic producer-consumer pattern:**

```c
// Producer
data = 42;            // (1)
ready = 1;            // (2)

// Consumer
while (ready == 0) {} // (3)
int x = data;         // (4)
```

On a weak memory architecture (ARM, POWER) without barriers:

- The producer may reorder (1) and (2) — nothing in the core's pipeline says it can't. After reorder, the consumer can see `ready=1` before `data=42`.
- The consumer may reorder (3) and (4). It may speculatively execute (4) — loading `data` — before (3) completes.

Result: the consumer reads stale `data` even though it thinks it has synchronised via `ready`.

**Fix with release/acquire:**

```c
// Producer
data = 42;
atomic_store_explicit(&ready, 1, memory_order_release);  // store with release fence

// Consumer
while (atomic_load_explicit(&ready, memory_order_acquire) == 0) {}  // load with acquire fence
int x = data;
```

The **release** store ensures (1) is visible before (2). The **acquire** load ensures (3) happens before (4). The hardware now guarantees the pattern is correct.

**x86 and ARM differences:**

- **x86 (TSO):** Strong enough that most ordering is free. Only store-load reordering is possible, requiring `MFENCE` or `XCHG` to prevent it. Release/acquire are essentially free in generated code (plain `mov` suffices for acquire-load and release-store).

- **ARM (weak):** Essentially any reordering is allowed. Acquire-load is `LDAR`, release-store is `STLR` (ARMv8), with hardware-level one-sided fences. Full fence is `DMB ISH`. Barriers are relatively expensive (tens of cycles).

**Compiler barrier vs CPU barrier:**

- A **compiler barrier** (`asm volatile("" ::: "memory")` or `std::atomic_signal_fence(...)`) only prevents the compiler from reordering. No CPU instructions are generated. Insufficient for multithreading, sufficient for signal handlers on the same thread.

- A **CPU barrier** (`__sync_synchronize`, `atomic_thread_fence`) emits an actual fence instruction that the CPU respects.

**Interview insight:** Reasoning about memory barriers is a senior skill. A candidate who says "use volatile" for thread synchronisation has no idea what they're doing — volatile only prevents compiler optimisation, not hardware reordering, and has no memory semantics guarantees.

### Q5. What is the ABA problem in lock-free code, and how is it solved?

**Answer:**

**ABA:** A thread reads a value A from a shared variable. Between that read and a subsequent CAS, another thread changes the value to B and then back to A. The original thread's CAS succeeds (value matches), but the program is in a different state than expected — the "same" A is no longer the same A.

**Classic example — lock-free stack pop:**

```c
node* pop(atomic_node_ptr *head) {
    node *old_head, *new_head;
    do {
        old_head = atomic_load(head);
        if (old_head == NULL) return NULL;
        new_head = old_head->next;
    } while (!atomic_compare_exchange_weak(head, &old_head, new_head));
    return old_head;
}
```

Thread T1 reads `old_head = A`, reads `A->next = B`. Before CAS:

- T2 pops A (head becomes B).
- T2 pops B (head becomes C).
- T2 frees A and B (returned to allocator).
- T2 allocates something, gets A back (same address), pushes it with next = D. Head is now A again.

T1 resumes, does CAS: head is A (matches), so CAS succeeds, head becomes B (which T1 still has as `new_head`). But B was freed! The stack is now corrupted — it points to reclaimed memory.

**Solutions:**

**1. Tagged pointers (pointer + counter):**

Use a double-width atomic holding both a pointer and a counter. Every push/pop increments the counter. Even if the pointer value repeats, the counter never does.

```c
struct tagged_ptr { node *p; uint64_t tag; };
// Use atomic_compare_exchange on 128-bit tagged_ptr
```

Requires hardware double-width CAS (`CMPXCHG16B` on x86-64, LDAXP/STLXP on AArch64).

**2. Hazard pointers:**

Each thread publishes which pointers it is currently accessing in a per-thread "hazard" slot. A thread freeing a node first checks whether any other thread has it hazarded; if so, defers the free.

- Prevents ABA because a popped node cannot be freed and reused while any thread still has a pointer to it.
- Requires a scan of all hazard slots on each free — higher cost but no double-CAS requirement.

**3. RCU (Read-Copy-Update):**

Readers are fast and unsynchronised. Writers wait for a "grace period" (all existing readers complete) before actually freeing. Used heavily in the Linux kernel.

- Extremely fast reads.
- Writes have amortised cost of the grace period wait.
- Requires integration with thread tracking.

**4. Epoch-based reclamation:**

Each thread declares an epoch; freed nodes are placed in a bucket keyed by epoch and reclaimed when all threads have advanced past that epoch. Middle ground between hazard pointers and RCU.

**Which to use:** For most user-space lock-free code, hazard pointers (via std::experimental) or tagged pointers are practical. For kernel code or ultra-high-read-rate data structures, RCU. For textbook examples, tagged pointers are cleanest.

### Q6. What is a mutex and how does it differ from a semaphore?

**Answer:**

**Mutex** (mutual exclusion): A binary lock that protects a critical section. One thread holds it at a time; others wait. The holder is tracked — only the holder can release it. Recursive mutexes can be acquired multiple times by the same holder and require matching releases.

**Semaphore:** A counter. `wait()` decrements (blocking if zero); `post()` increments (waking a waiter if any). Counted semaphores can go above 1, making them useful for counting permits (e.g. "5 slots available in this buffer").

**Distinctions:**

| Property | Mutex | Semaphore |
|---|---|---|
| Owner tracking | Yes — only holder releases | No — any thread can post |
| Count | Binary (held or not) | Can be >1 |
| Priority inheritance | Possible | Not typically |
| Typical use | Critical section | Producer-consumer signalling, resource counting |

**Why the distinction matters:**

1. **Error detection.** A mutex with owner tracking can detect the bug "thread B releases a mutex held by thread A" and report an error. A semaphore cannot — any thread can call `post()`.

2. **Priority inheritance.** PI only makes sense with owner tracking. A mutex can boost the holder's priority when a higher-priority waiter arrives. A semaphore has no notion of "holder".

3. **Recursive acquire.** A mutex can be made recursive (counting acquires by the same thread). A semaphore used for mutual exclusion cannot, because it doesn't know who "the same thread" is.

**Using a semaphore as a mutex:** Initialise the semaphore to 1. `wait()` to acquire, `post()` to release. This works but loses error detection, priority inheritance, and recursion support. Also, the "release" is logically separated from ownership — any thread can post, which is a footgun.

**Using a mutex as a counting semaphore:** You can't. A mutex is binary. Use a condition variable with a counter, or a proper semaphore.

**POSIX:**
- Mutex: `pthread_mutex_t`, `pthread_mutex_lock`, `pthread_mutex_unlock`.
- Condition variable: `pthread_cond_t`, `pthread_cond_wait`, `pthread_cond_signal`, `pthread_cond_broadcast`. Used with a mutex for signalling.
- Semaphore: `sem_t`, `sem_wait`, `sem_post`, `sem_trywait`.

**Interview tip:** If asked "implement X with just a mutex" or "just a semaphore", understand that condition variables plus a mutex can build anything, while a single semaphore is usually insufficient for multi-flag signalling patterns.

---

## Advanced

### Q7. Walk through how a futex-based mutex handles the uncontended, contended, and wake-up paths.

**Answer:**

A modern user-space mutex uses three states: 0 = unlocked, 1 = locked (no waiters), 2 = locked (has waiters). This distinguishes "released a lock with no one waiting" (no syscall needed) from "released a lock with waiters" (need to syscall wake).

**Uncontended acquire (fast path):**

```c
int mutex_trylock(atomic_int *m) {
    int expected = 0;
    return atomic_compare_exchange_strong(m, &expected, 1);
}
```

Single atomic CAS. If the lock was 0, it is now 1 and we own it. Zero syscalls. Zero kernel involvement. Approximately 20 cycles on modern hardware.

**Contended acquire (slow path):**

```c
void mutex_lock(atomic_int *m) {
    int expected = 0;
    // Try fast path
    if (atomic_compare_exchange_strong(m, &expected, 1)) return;

    // Contended path
    while (atomic_exchange(m, 2) != 0) {
        // Either already 1 (locked, no waiters) or 2 (locked, has waiters).
        // In either case, atomic_exchange sets it to 2 ("has waiters") and returns the old value.
        // If the exchange saw 0, we acquired it with state 2 — a slight inefficiency but correct.
        syscall(SYS_futex, m, FUTEX_WAIT, 2, NULL, NULL, 0);
        // Returned from wait because:
        //   - someone wake us (lock may still be held)
        //   - EAGAIN: lock wasn't 2 when we tried to wait (retry)
    }
}
```

The key trick: the lock is upgraded to state 2 before sleeping. This records "there are waiters" so the unlocker knows to wake.

**Release (with wake if necessary):**

```c
void mutex_unlock(atomic_int *m) {
    if (atomic_exchange(m, 0) == 2) {
        // State was 2 ("has waiters") — at least one thread is blocked, wake it.
        syscall(SYS_futex, m, FUTEX_WAKE, 1, NULL, NULL, 0);
    }
    // If state was 1 (no waiters), we released without syscalls.
}
```

**The uncontended release path is also syscall-free.** If no one is waiting, state transitions from 1 to 0 and we return. Only when state was 2 do we make the wake syscall.

**Invariants:**

- State is always 0, 1, or 2.
- State 1: locked, no waiters (or there are waiters but they're in the window between waking and checking).
- State 2: locked, at least one waiter (guaranteed by the contended-acquire path setting it before sleeping).
- On release, if state was 2, wake at least one.

**Corner cases:**

1. **Spurious wake-up:** The kernel can return from `FUTEX_WAIT` without any actual wake. The loop handles this by re-checking the lock state.

2. **Race between waking and re-acquiring:** A thread is woken but another thread acquires the lock first. The woken thread sees the lock non-zero and spins back to `FUTEX_WAIT`.

3. **Lost wake-up:** A waiter is about to call `FUTEX_WAIT` but the kernel has already woken everyone. The `FUTEX_WAIT` includes an `expected` value check — if the lock is no longer 2, the syscall returns immediately rather than blocking.

4. **Last waiter releases to 2 incorrectly:** When the last waiter acquires, the lock is still marked 2 (has waiters). The next release wakes "nobody". This is a tiny inefficiency — one wasted wake syscall — but correct.

**Why this is elegant:** All complexity is in the contended path. The uncontended path is two atomic ops. On typical code where 99%+ of lock acquisitions are uncontended, a futex-based mutex costs nearly nothing.

**Performance comparison:**
- Uncontended: ~20 ns per acquire/release pair.
- Contended with immediate handoff: ~5 µs (syscall round trip).
- Contended with actual blocking: depends on how long the lock is held — milliseconds easily if the lock is genuinely contested.

### Q8. Why are atomic operations not "free" even on uncontended data?

**Answer:**

An atomic operation on x86 costs ~15–25 cycles uncontended, compared to ~1 cycle for a plain memory access. This is not cheap, and it persists even when the line is in the local cache and no coherence traffic is generated.

**Why the overhead exists:**

1. **Memory ordering enforcement.** Atomic operations on x86 imply full memory barriers (`LOCK` prefix carries a fence). The pipeline must drain pending loads and stores around the atomic, preventing reordering.

2. **Cache line ownership.** The core must have the line in Modified state (exclusive, dirty-capable) to complete the atomic. If it's in Shared, a state transition is required. If another core has it Modified, the current core must request ownership. Even when the line is already Modified locally, the atomic-specific path through the cache takes extra cycles.

3. **Pipeline serialisation.** The core cannot execute subsequent loads/stores out of order past the atomic. This limits ILP on tight sequences.

4. **Uncore coordination.** Even locally-cached atomics must coordinate with the memory ordering machinery, which is a shared resource.

**Numbers on modern Intel:**

| Operation | Uncontended cycles |
|---|---|
| Regular load | 4 (L1 hit) |
| Regular store | 1–2 (posted to store buffer) |
| Atomic load (relaxed) | 4 |
| Atomic load (acquire) | 4 |
| Atomic store (release) | 1–2 |
| Atomic exchange / fetch_add | 15–25 |
| Compare-and-swap | 15–25 |
| `mfence` (store-load fence) | 30–60 |

**Implication:** Atomic increments on a hot counter in a tight loop cost **20×** what a regular increment costs. If the counter is contended (multiple cores), the cost explodes to hundreds or thousands of cycles due to cache-line bouncing.

**Optimisation patterns:**

1. **Per-thread counters summed at read time.** Each thread increments a thread-local counter (no atomic needed). A reader sums all per-thread counters with one pass. Trades read cost for write cost — worth it when writes dominate. Linux percpu counters work this way.

2. **Batched updates.** Accumulate locally and flush to the shared counter every N updates. Reduces atomic count by Nx.

3. **Sharded locks.** Spread contention across N locks, each covering a subset. Only pay coherence cost on intra-shard contention.

4. **Relaxed memory order.** On ARM and RISC-V, `memory_order_relaxed` atomics are cheaper than `acquire/release/seq_cst`. On x86 the difference is smaller.

### Q9. What is a reader-writer lock, and when does it outperform a mutex?

**Answer:**

A **reader-writer lock** (rwlock) allows multiple readers to hold the lock simultaneously, or a single writer exclusively. It is useful when reads dominate and writes are rare.

**Interface:**

```c
pthread_rwlock_t lock;
pthread_rwlock_rdlock(&lock);  // shared
pthread_rwlock_wrlock(&lock);  // exclusive
pthread_rwlock_unlock(&lock);
```

**When rwlock outperforms a mutex:**

1. **High read-to-write ratio** (say, 100:1 or better).
2. **Non-trivial critical sections** — long enough that parallelism of reads matters.
3. **Low contention** — readers don't heavily compete with writers.

**When a rwlock is worse than a mutex:**

1. **Writes are frequent** — writers block all readers, creating periodic stalls. A plain mutex is simpler and faster.

2. **Short critical sections** — the rwlock's overhead (tracking reader count atomically, supporting writer escalation) exceeds the benefit of parallelism.

3. **Writer starvation** — if readers always have the lock, a writer can wait indefinitely. Some rwlock implementations are "writer-preferring" (no new readers once a writer is waiting), which helps but can hurt read throughput.

**Implementation subtleties:**

- A reader acquiring the lock must atomically increment a reader count. Under heavy read contention, this counter becomes a cache-line contention point — all cores competing to increment.

- A writer must wait until the reader count is zero, which means the writer watches the counter and must handle the race between "count is zero" and "a new reader is arriving".

- **Scalable rwlocks** use per-CPU or per-reader state to eliminate the shared counter, trading more work on the writer for less work on the reader. Linux `brlock` (big reader lock) was an extreme example.

**RCU as an alternative:** For very high read rates where even incrementing a counter is too expensive, RCU readers are almost free (just a mark that they are in a read-side critical section). Writers instead create new copies and swap pointers. Readers never acquire any lock at all. This is the technique used throughout the Linux kernel for hot data structures.

**Interview insight:** Most cases that seem like "I need a rwlock" are better served by a plain mutex (if writes are common enough) or by RCU (if reads are extremely hot). Rwlocks occupy a narrow middle ground and are often not the right answer.

### Q10. How does priority inheritance interact with lock-free code, and why can't they coexist naturally?

**Answer:**

**Priority inheritance** requires the kernel to know which thread holds each lock, so it can boost the holder when a high-priority waiter arrives. Lock-free code has no "holder" — it just has threads operating on atomic shared state. The two cannot interact the same way.

**Problem:** A real-time thread using lock-free code can still be starved by a lower-priority thread that indirectly owns the shared state. Classic example:

```
RT thread: CAS(head, expected, new)  // retries until succeeds
Low-priority thread: continuously modifying head
```

Each RT CAS sees head change and retries. The low-priority thread (somehow scheduled alongside) always wins the race. RT thread spins forever, burning CPU, never making progress. This is **livelock**, not deadlock — everyone is running, no one is advancing.

**Why priority inheritance doesn't help:** There is no "lock" to inherit on. The low-priority thread is not holding anything; it is just actively writing. Boosting it would make it run faster, not make the RT thread succeed.

**Solutions:**

1. **Wait-free algorithms:** Stronger than lock-free. Every thread is guaranteed to make progress in a bounded number of steps, regardless of what other threads do. Very rare in practice because wait-free algorithms are hard to design and slow in the common case.

2. **Bounded retry + fallback:** Try lock-free CAS for N iterations. If all fail, fall back to a lock-based path. This combines the common-case speed of lock-free with the worst-case bound of a lock (which can use PI).

3. **Avoid priority inversion by structure:** Put all accesses to the critical data at the same priority level. Real-time code that uses lock-free data structures must not share those structures with lower-priority producers.

4. **Back-off:** After a failed CAS, wait a short random time. Reduces contention by giving other threads space, but introduces non-determinism — not suitable for hard real-time.

5. **Helping:** A thread finding another's operation in progress helps complete it rather than competing. Used in some academic wait-free structures. Complex and rare in practice.

**Interview insight:** "Lock-free" is not the same as "wait-free" and not the same as "real-time safe". A candidate who conflates these is missing the nuance. Lock-free guarantees *system* progress (at least one thread advances); wait-free guarantees *per-thread* progress. RT systems need wait-free or bounded-retry patterns, not arbitrary lock-free.
