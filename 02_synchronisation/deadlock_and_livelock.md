# Deadlock and Livelock — Interview Questions

**Subject:** Operating Systems
**Topic:** Deadlock, Livelock, Priority Inversion, Lock Ordering
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What are the four conditions for deadlock (Coffman conditions)?

**Answer:**

Deadlock requires all four of the following simultaneously:

1. **Mutual exclusion** — resources are not sharable; at most one holder at a time.
2. **Hold and wait** — threads hold already-acquired resources while waiting for more.
3. **No preemption** — the system cannot forcibly revoke a resource from its current holder.
4. **Circular wait** — a cycle of threads each waiting on a resource held by the next.

**Break any one condition → no deadlock.** The practical lock-ordering rule (always acquire locks in a globally-defined order) eliminates condition 4.

**Example of all four:**

Thread A holds lock L1, wants L2.
Thread B holds lock L2, wants L1.

Mutual exclusion: both L1 and L2 are mutexes. Hold and wait: both threads are waiting while holding. No preemption: the kernel does not take a mutex from a thread. Circular wait: A → L2 → B → L1 → A.

Neither thread can make progress. Classic two-lock deadlock.

### Q2. What is the difference between deadlock and livelock?

**Answer:**

- **Deadlock:** Threads are blocked on locks or conditions that will never become true. The system makes no progress, and the blocked threads consume no CPU.

- **Livelock:** Threads are actively running but making no progress — they keep retrying operations that keep failing due to other threads. CPU is burned continuously without work being done.

**Deadlock example:** As in Q1 — two threads blocked on a cycle of mutexes.

**Livelock example — two polite people:** Two threads both want a resource. Each sees the other waiting and "politely" backs off. Both back off simultaneously, see each other waiting again, back off again. Forever.

In code, this often looks like:

```c
while (true) {
    if (try_acquire(L1)) {
        if (try_acquire(L2)) return;  // success
        release(L1);                    // give up, try again
    }
    sleep_a_bit();
}
```

Two threads running this, one starting with L1 and the other with L2, can livelock if they both fail their second acquire simultaneously and back off at the same rate.

**Detection:**

- Deadlock: `gdb` on the hung process shows blocked threads (`info threads` → all in `futex_wait`). `pstack` or `lldb` reveals the cycle. Linux `/proc/$PID/wchan` shows what each thread is waiting on.
- Livelock: the process is consuming CPU but making no progress. `perf top` shows threads in a retry loop. Harder to diagnose because nothing is "blocked".

**Prevention:**

- Deadlock: lock ordering, try-lock with timeouts, or whole-program lock hierarchy analysis.
- Livelock: randomised back-off (exponential with jitter), bounded retry with fall-through, or avoidance by not using try-lock loops.

### Q3. What is priority inversion?

**Answer:**

Priority inversion occurs when a high-priority task is indirectly blocked by a lower-priority task. See `Interview_Operating_Systems/01_processes_and_threads/scheduling.md` Q8 for the full discussion.

**Summary:** A high-priority task H waits on a lock held by a low-priority task L. A medium-priority task M (not using the lock) can preempt L indefinitely, leaving L unable to release the lock and H unable to run. Net effect: M effectively blocks H, even though M has lower priority than H.

**Famous case:** NASA Mars Pathfinder, 1997. A high-priority telemetry task blocked on a mutex held by a low-priority task, which was preempted by a medium-priority task. The high-priority task missed deadlines, triggering a watchdog reset.

**Fix:** Priority inheritance — when H blocks on L's mutex, temporarily boost L to H's priority so L can run and release. After release, L drops back.

---

## Intermediate

### Q4. Describe lock ordering as a deadlock prevention technique. What are its limitations?

**Answer:**

**Lock ordering** is a discipline where every piece of code that might need multiple locks acquires them in a globally-consistent order. If all threads follow the same order, no circular wait can form, and the fourth Coffman condition is broken.

**Practical rule:** Assign each lock a global order (an integer, an address, or a natural precedence). Code that needs locks L1 and L2 always acquires whichever has the lower order first, then the higher.

**Linux kernel example:** The VFS (virtual filesystem) has a documented lock order for inode locks: parent before child, lower inode number before higher. Any code that violates this order is a bug and will be rejected at review.

**Limitations:**

1. **Requires complete knowledge of all locks the code might touch.** In a library or plug-in system, you may not know what the caller holds. Abstraction breaks ordering.

2. **Does not compose.** A function that acquires L1 and L2 in the right order may be called from code that already holds L3. If L3 ordering is L2 < L3 < L1, the outer code was wrong to hold L3 before calling inner code, but the error propagates.

3. **Recursive locks and condition variables complicate the story.** Condition variable wait releases the mutex temporarily, then re-acquires — during the release, other locks may become held in an unexpected order.

4. **Deadlock detection tools are still needed.** Even with ordering, bugs slip through. Tools like `lockdep` (Linux kernel) and ThreadSanitizer observe runtime lock acquisitions and report ordering violations.

**`lockdep` specifically:** Linux kernel's runtime deadlock detector. Every lock type is classified; every acquire/release sequence is recorded. Lockdep builds a graph of "A was taken before B" observations. If it ever sees "B was taken before A", it flags a potential deadlock even if no deadlock has actually occurred. This catches bugs before they manifest in production.

### Q5. How do you debug a deadlock in a running Linux process?

**Answer:**

**Step 1: Confirm deadlock.**

- `top -H -p $PID`: are all threads showing 0% CPU?
- `ps -eLo pid,tid,stat,wchan:32,comm | grep $PID`: state `S` with a waiting reason indicates blocked; `D` is uninterruptible sleep.
- If any thread is actively running (`R`), it's probably not a full deadlock — possibly livelock or just slow.

**Step 2: Attach to the process.**

```bash
gdb -p $PID
(gdb) info threads        # list all threads and their states
(gdb) thread apply all bt # backtrace every thread
```

Each thread's backtrace should end in `__futex_abstimed_wait_common` or `pthread_mutex_lock` or similar. The frames above show who was trying to acquire what.

**Step 3: Correlate locks.**

- For each thread, note which lock it is currently waiting on (the first argument to futex_wait).
- Trace backwards: what locks has this thread *already* acquired before getting stuck?
- Look for the cycle: thread A holds X, waits for Y; thread B holds Y, waits for X. Bingo.

**Step 4: `/proc/$PID/task/$TID/stack`** (kernel stack of each thread, if in a kernel wait):

```
cat /proc/$PID/task/*/stack
```

Shows where in the kernel each thread is sleeping. Useful for filesystem and I/O related hangs.

**Step 5: For live production systems, use `bpftrace` or `perf lock`:**

```bash
perf lock record -p $PID
perf lock report
```

Shows which locks are contended and for how long. Not a deadlock detector per se, but useful for identifying pathological contention.

**Step 6: `lockdep` in kernel bugs.**

If the hang involves kernel code and `CONFIG_LOCKDEP` is enabled, the kernel log (`dmesg`) will likely show a `possible recursive locking` or `possible circular dependency` warning pointing at the exact locks involved.

**Common gotchas:**

- **Glibc futex stacks** don't always show the lock address clearly — you may need to step back into the caller.
- **C++ destructors with mutexes** running during exception unwinding can deadlock in surprising ways.
- **Forked process with pthread**: the child inherits mutexes in whatever state they were in when the parent forked. If they were locked, the child's copies are locked forever.

### Q6. Explain the difference between `try_lock`, `timed_lock`, and plain `lock`. When to use each?

**Answer:**

- **`lock` (blocking):** Acquire the lock or wait indefinitely. Use when you always need the lock and cannot proceed without it.

- **`try_lock`:** Attempt to acquire; return immediately with success or failure. Use when you can do useful alternative work if the lock is busy, or when you want to avoid blocking in a context where blocking is disallowed.

- **`timed_lock`:** Attempt to acquire with a timeout. Return success or timeout after the specified interval. Use when blocking is acceptable but only up to a point.

**Use cases:**

**`try_lock`:**

1. **Opportunistic cache update.** "If I can grab this lock, refresh the cache; if not, the value is good enough." Never blocks the caller.

2. **Deadlock avoidance.** When acquiring multiple locks in a non-standard order, use try_lock on the second one. If it fails, release the first and start over.

3. **Real-time code.** Hard RT tasks cannot block; try_lock or fail fast.

**`timed_lock`:**

1. **Detect contention problems.** If a lock should be held briefly, a timeout of 1 second that fires indicates pathological contention or a bug — log and take corrective action.

2. **User-facing timeouts.** A request has a deadline; if the lock isn't available within the remaining budget, abort rather than exceed the deadline.

3. **Upgrade paths.** Try to upgrade a reader lock to writer with a timeout; if failed, release the reader and re-acquire as writer (which may wait longer but avoids a stuck state).

**Caveats:**

1. **`try_lock` followed by retry is an invitation to livelock.** A tight loop of try-lock / release / try-lock can starve others. Use exponential backoff.

2. **`timed_lock` is not as precise as you think.** The wait wakes after *at least* the timeout, not exactly. Spurious wakeups and scheduler latency can extend it.

3. **`try_lock` does not provide a memory barrier in all cases** — some implementations, depending on whether it succeeded, have weaker ordering. Consult your standard library's documentation.

---

## Advanced

### Q7. What is the difference between convoy effect and thundering herd?

**Answer:**

- **Convoy effect:** A long queue of threads forms behind a slow or long-holding lock. Each waits, acquires, does its brief work, releases — but the queue persists because the arrival rate matches the service rate. Even after the slow holder leaves, the threads stay bunched together, serially acquiring and releasing the lock.

- **Thundering herd:** Many threads wake simultaneously on a single event, all try to acquire the same resource, only one succeeds, and the rest go back to sleep (wasted wake-up work).

**Key difference:**

- Convoy is about *sustained* contention — threads queue up and stay queued, causing throughput loss from serialisation.
- Thundering herd is about *burst* wake-ups — a momentary spike of wake-ups that mostly do no work.

**Example of convoy effect:**

A shared job queue with 100 worker threads, protected by a single mutex. Jobs arrive at 1000/sec; each needs the mutex for 1 ms to dequeue. At 1 ms per dequeue and 100 workers, the mutex is a queue of workers, each waiting behind the previous. The effective throughput is limited to 1000 dequeues/sec — no better than a single worker. Adding more workers makes it worse, not better.

**Fix:** Per-worker queues, lock-free MPSC (multi-producer single-consumer), sharded locks.

**Example of thundering herd:**

10 processes waiting on `accept()` on the same socket. A new connection arrives. The kernel wakes all 10. Each tries to `accept()`; one succeeds, nine get `EAGAIN`. The 9 wake-ups were wasted.

**Fix:** `SO_REUSEPORT`, `EPOLLEXCLUSIVE`, or single-acceptor pattern.

**Interview insight:** Both are about sub-optimal use of a shared resource, but they are different mechanisms and require different fixes.

### Q8. What is deadlock detection vs deadlock prevention vs deadlock avoidance?

**Answer:**

Three distinct strategies for handling deadlock:

**Deadlock prevention:** Break one of the four Coffman conditions before it can be satisfied.

- Break mutual exclusion: make resources sharable (hard — some resources are inherently exclusive).
- Break hold-and-wait: acquire all resources at once (hard for dynamic needs).
- Break no-preemption: allow the OS to take locks back (hard — programs aren't prepared to lose state).
- Break circular wait: enforce lock ordering. **This is the practical choice.**

**Deadlock avoidance:** Make resource allocation decisions based on future needs to avoid states that might lead to deadlock.

- **Banker's algorithm** (Dijkstra): before granting a resource request, check if the resulting state is "safe" — i.e., there exists a sequence in which all processes can complete. If not, make the requesting process wait.
- Requires knowing each process's maximum resource needs in advance.
- Rarely used in practice because the requirement is unrealistic. Mostly academic.

**Deadlock detection and recovery:** Let deadlocks happen, but detect them and recover.

- Periodically check the resource allocation graph for cycles.
- On deadlock, break the cycle by killing a process or rolling back a transaction.
- Common in database systems, which have natural rollback via transactions.

**When each is used:**

- **Prevention** is used in kernels and manually-written concurrent code. Lock ordering is enforced by discipline and tools (lockdep).
- **Avoidance** is used in specialised batch systems where resource needs are known in advance. Almost never seen in general-purpose systems.
- **Detection and recovery** is used in databases — the transaction abstraction gives natural rollback, and a deadlock-detector can safely kill one transaction and restart it.

**Database example (PostgreSQL):** Every 1 second, a deadlock detector scans the wait-for graph. If it finds a cycle, it aborts one of the transactions (usually the "youngest" victim) and sends it an error. The client can retry. This is why database APIs always ask you to handle "serialization failure" — it is a normal part of operation, not an unusual error.

### Q9. Describe priority ceiling protocol and when it is preferred over priority inheritance.

**Answer:**

**Priority ceiling protocol (PCP):** Each lock is assigned a **priority ceiling** equal to the maximum priority of any task that can acquire it. When a task acquires the lock, its priority is immediately boosted to the ceiling — *before* any contention occurs.

**Contrast with priority inheritance (PI):** PI boosts the holder only when a higher-priority waiter arrives. PCP boosts preemptively on acquire.

**Example:**

Tasks H (priority 20), M (priority 15), L (priority 10). H and L both use lock X; M does not. X's ceiling = 20 (max of H and L).

Under PCP, when L acquires X, L's priority immediately becomes 20. It now has the same priority as H, so M cannot preempt it. Even if H becomes runnable and preempts L (they're at the same priority; L continues running), H will block on X until L releases.

**Advantages of PCP over PI:**

1. **No chain propagation.** With PI, if task A blocks on a lock held by B, and B is blocked on a lock held by C, then A's boost must propagate to both B and C. PCP has no such chain — each task is already at the ceiling of whatever it holds.

2. **Bounded worst-case blocking.** With PCP, a task can be blocked by at most one lower-priority task (the one currently holding a lock with high ceiling). This bound is analysable statically. PI's bound depends on the lock-holding structure and can be harder to reason about.

3. **No deadlock on nested locks.** A task holding lock X at priority 20 cannot acquire lock Y (with ceiling 15) without lowering its priority — which PCP forbids. This rules out certain deadlock patterns at the language level.

4. **Simpler kernel implementation.** No need to track who is waiting on whom; just look up the lock's ceiling and apply it on acquire.

**Disadvantages:**

1. **Requires static analysis.** The ceiling must be known at lock creation time. This means knowing in advance which tasks will acquire which locks. Fine for embedded real-time systems; hard for general-purpose.

2. **Potentially excessive boosting.** A task using a lock with a high ceiling is boosted even when no high-priority task needs the lock, temporarily blocking middle-priority tasks that could have run.

3. **Not supported on Linux.** PCP is available in RTOS (VxWorks, RTEMS) but not in mainstream POSIX.

**When preferred:**

- **Hard real-time embedded** where response time is provably bounded and task-lock relationships are known in advance.
- **Safety-critical systems** where deadlock must be impossible by construction, not just unlikely.
- **Small kernels** where the complexity of PI with chaining is undesirable.

**Interview insight:** PCP is the theoretically cleaner option, but PI dominates in general-purpose systems because its dynamic nature doesn't require static analysis. Knowing both and their trade-offs signals real-time systems expertise.

### Q10. How do transactional memory and hardware transactional memory (HTM) avoid deadlock?

**Answer:**

**Transactional memory (TM)** is a concurrency abstraction where a block of code is marked as a **transaction** — it either executes atomically (all its memory operations appear to happen instantaneously) or it aborts (its effects are rolled back). There are no explicit locks.

```c++
transaction {
    account[from] -= amount;
    account[to]   += amount;
}
```

Under TM, this block either completes atomically or fails — but there is no lock to deadlock on. Two transactions that conflict (both touching `account[from]` and `account[to]` at the same time) are handled by the TM runtime: one aborts and retries, the other commits.

**Why no deadlock:**

1. **No holding.** A transaction doesn't "hold" resources in the deadlock sense. It reads and writes speculatively, validating at commit.

2. **Abort-and-retry is the recovery.** On conflict, one transaction aborts. No special deadlock detector needed.

3. **Composition is natural.** Nested transactions are just atomic regions within larger atomic regions. No "lock ordering" problem.

**Hardware transactional memory (HTM):**

- **Intel TSX (Transactional Synchronization Extensions):** Provides `XBEGIN` / `XEND` instructions that start and commit transactions. Hardware tracks read and write sets in the cache; on commit, the state becomes visible atomically. On conflict (another core writes a read-set line, or the write set is invalidated), the transaction aborts and jumps to a fallback handler.
- **POWER8 / POWER9 HTM:** Similar concept.
- **ARM TME:** Transactional Memory Extension, announced but with limited deployment.

**Limits of HTM:**

1. **Bounded capacity.** The read/write set must fit in the L1 cache. Large transactions overflow and abort.

2. **Bounded duration.** A transaction that runs too long may be aborted by timer interrupts, TLB operations, or context switches.

3. **No system calls.** Syscalls cannot be rolled back; they abort the transaction.

4. **Fallback required.** Every HTM region needs a software fallback path (a traditional lock) for cases where the transaction repeatedly aborts.

**Security issue:** Intel TSX was disabled on most consumer CPUs in 2021 due to side-channel attacks (TAA — TSX Asynchronous Abort) that let transactions leak data. It remains available on server parts with mitigations. ARM TME proposals are evaluating these lessons.

**Software TM (STM):**

- Pure software implementation. Transactions use per-word version numbers and validate at commit.
- 10–100× slower than hardware TM or locks in the common case.
- Used in academic research and some specialised runtimes (Haskell's STM is the most widely-used production example).

**Interview insight:** TM is elegant in theory but hard in practice. HTM exists on real hardware but has enough caveats that it hasn't displaced locks. A candidate who knows TM's appeal and its deployment obstacles shows a balanced understanding of the field.
