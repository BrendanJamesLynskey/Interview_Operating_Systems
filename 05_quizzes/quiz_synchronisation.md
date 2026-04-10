# Quiz — Synchronisation

**Subject:** Operating Systems
**Topics covered:** Locks, atomics, memory barriers, lock-free programming, deadlock
**Format:** Multiple-choice and short-answer questions. Answers at the end.

---

### Q1. A CAS operation is atomic. What three steps does it combine into one indivisible operation?

---

### Q2. Which of the following is NOT one of the four Coffman conditions for deadlock?

a) Mutual exclusion
b) Hold and wait
c) Priority inversion
d) Circular wait

---

### Q3. What is the difference between lock-free and wait-free?

---

### Q4. On ARM, an acquire-load instruction is used to:

a) Lock a mutex atomically.
b) Ensure no subsequent memory operations are reordered before the load.
c) Prevent other cores from reading the same location.
d) Flush the cache.

---

### Q5. Describe the ABA problem with a concrete example.

---

### Q6. Why is `std::atomic<int>` `memory_order_seq_cst` store expensive on x86?

---

### Q7. A tight loop does `counter.fetch_add(1, std::memory_order_relaxed)` from 8 threads on 8 cores, all on the same `counter` variable. Throughput is far below what you'd expect from 8-thread parallelism. Why?

---

### Q8. In a Treiber stack (lock-free stack), what does a pop operation need for memory reclamation to be safe?

---

### Q9. A semaphore can be used to implement a mutex, but what capability does it lose compared to a dedicated mutex?

a) Recursive acquisition.
b) Owner tracking (for priority inheritance and error checking).
c) The ability to wait indefinitely.
d) Both a and b.

---

### Q10. What does `FUTEX_CMP_REQUEUE` do, and why is it used for condition variables?

---

### Q11. Explain priority ceiling protocol (PCP) in one or two sentences and how it differs from priority inheritance.

---

### Q12. Why does the Linux kernel use RCU instead of a reader-writer lock for many data structures?

---

## Answers

**A1.** Read the current value, compare to an expected value, and if equal, write a new value — all atomically. Returns whether the swap succeeded.

**A2.** (c). The four Coffman conditions are mutual exclusion, hold and wait, no preemption, and circular wait. Priority inversion is a separate phenomenon.

**A3.** Lock-free: at least one thread is guaranteed to make progress in any bounded interval (the system advances, though individual threads may retry forever). Wait-free: every thread is guaranteed to make progress in a bounded number of steps, regardless of other threads. Wait-free is strictly stronger and much harder to achieve.

**A4.** (b). Acquire semantics prevent later memory operations from being reordered before the load. On ARM, `LDAR` provides a one-sided acquire barrier at load time.

**A5.** A thread reads a shared pointer value A. Before its CAS, another thread pops A, pops B, frees both, allocates a new node that happens to receive address A again, and pushes it. The first thread's CAS sees A and succeeds, but the "A" is a different object with different contents — the stack is now corrupted. Fixes: tagged pointers (include a counter), hazard pointers, or epoch-based reclamation.

**A6.** x86's TSO model allows loads to be reordered past older stores (via the store buffer). A seq_cst store must prevent later loads from being reordered before the store — this requires draining the store buffer with `mfence` or an `xchg` instruction, which costs ~30 cycles. Seq_cst loads are free on x86 because TSO already provides sufficient ordering.

**A7.** Cache line contention. All 8 cores are bouncing the single cache line holding `counter` between their L1 caches. Each fetch_add requires the executing core to have the line in Modified state, forcing invalidation of the other 7 copies. Effective throughput is limited by the coherence fabric, not by atomic operation cost. The fix is to shard the counter (per-CPU counters summed at read time) or batch updates.

**A8.** A memory reclamation scheme that prevents freeing a node while another thread may still be dereferencing it. Common options: hazard pointers (threads publish which nodes they're accessing), RCU (delay free until a grace period ends), epoch-based reclamation, or tagged pointers + double-width CAS.

**A9.** (d). Semaphores have no owner tracking, so priority inheritance is impossible and double-release by a non-holder is undetectable. Recursive acquisition is similarly impossible because the semaphore doesn't know who "the same thread" is.

**A10.** `FUTEX_CMP_REQUEUE` moves waiters from one futex to another in a single atomic operation. It's used in condition variable `broadcast` implementations: wake one thread from the condition-variable futex, and move the remaining waiters to the associated mutex's futex. This avoids thundering herd — if you woke all waiters, they'd all try to acquire the mutex and most would go back to sleep, wasting wake-ups. Requeuing moves them directly to the mutex queue where they'll wake one at a time as the mutex is released.

**A11.** Priority ceiling protocol assigns each lock a static "ceiling" priority equal to the highest priority of any task that might acquire it. When a task acquires the lock, its priority is immediately boosted to the ceiling. Priority inheritance, in contrast, is dynamic: the holder's priority is only boosted when a higher-priority waiter actually arrives. PCP is simpler (no chain propagation) and has bounded worst-case blocking, but requires static knowledge of lock usage.

**A12.** RCU makes readers almost free (no locks, no atomic operations in classical RCU), at the cost of more expensive writes (must wait for a grace period before freeing old versions). For read-dominated data (kernel directory entries, routing tables), this trade-off dominates. A rwlock would require readers to increment an atomic counter, which becomes a cache-line contention point under heavy read load. RCU avoids this completely.
