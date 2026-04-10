# Quiz — Processes and Threads

**Subject:** Operating Systems
**Topics covered:** Processes, threads, scheduling, context switch
**Format:** Multiple-choice and short-answer questions. Answers at the end.

---

### Q1. What is the single most important thing that distinguishes a process from a thread in Linux?

a) Threads share memory, processes don't.
b) Threads use less memory.
c) Processes have higher priority.
d) Threads are created faster.

---

### Q2. After `fork()`, what does the child inherit from the parent that is shared (not copied)?

a) Open file descriptors (referring to the same underlying file objects).
b) Memory (via copy-on-write until either process writes).
c) Credentials and working directory.
d) All of the above.

---

### Q3. A blocking syscall on a pipe causes how many context switches (assuming another process eventually writes)?

---

### Q4. Under CFS, a task with nice value -5 gets what fraction more CPU than a nice 0 task, roughly?

a) 5% more
b) 25% more
c) 60% more
d) 2× more

---

### Q5. What is priority inversion, and which classic space mission was famously affected by it?

---

### Q6. Which Linux scheduler policy runs tasks in FIFO order within a priority level, never time-slicing?

a) SCHED_OTHER
b) SCHED_BATCH
c) SCHED_FIFO
d) SCHED_RR

---

### Q7. What does PCID (Process Context Identifier) do, and why does it matter for KPTI?

---

### Q8. A system has 16 cores and 128 worker threads handling a shared work queue. Throughput decreases as more workers are added. Name two likely causes.

---

### Q9. What is the difference between a voluntary and an involuntary context switch?

---

### Q10. A futex-based uncontended mutex lock takes approximately how many CPU cycles?

a) ~1 cycle
b) ~20 cycles
c) ~500 cycles
d) ~5000 cycles (syscall overhead)

---

### Q11. Why do modern Linux kernels eagerly save FPU state on context switch, rather than using the traditional "lazy save on first FPU use" approach?

---

### Q12. On a dual-SMT system, what does "core scheduling" (CONFIG_SCHED_CORE) prevent, and why?

---

## Answers

**A1.** (a). Threads share the address space, file descriptors, and other process state. Processes are isolated. This is *the* defining difference; everything else (creation cost, context switch cost) follows from it.

**A2.** (d). File descriptors are inherited but the kernel file object is shared. Memory is COW (logically copied but physically shared until written). Credentials and working directory are inherited as values.

**A3.** Two context switches: one when the calling process blocks (schedule out), one when it is woken and scheduled back in.

**A4.** Roughly 60% more. Each nice step is about 10% CPU change, and nice -5 is 5 steps above 0, so approximately 1.10^5 ≈ 1.6×.

**A5.** Priority inversion: a high-priority task is blocked waiting on a lock held by a low-priority task, which is preempted by a medium-priority task. NASA's Mars Pathfinder in 1997 famously hit this bug, requiring a remote priority-inheritance fix.

**A6.** (c). SCHED_FIFO runs same-priority tasks in FIFO order without time slicing. SCHED_RR adds time slicing at the same priority level.

**A7.** PCID is an x86 feature that tags TLB entries with a 12-bit address-space identifier. On context switch, loading a new CR3 no longer flushes the TLB — entries from different address spaces coexist. Critical for KPTI because KPTI adds an extra CR3 reload on every syscall (user vs kernel page table); without PCID, this would cause TLB flushes on every syscall, destroying performance (~30% slowdown). With PCID, the two page tables share the TLB and KPTI overhead drops to ~5%.

**A8.** Likely causes: (1) over-subscription causing excessive context switching — 8 runnable tasks per core, each getting short time slices, switching frequently; (2) contention on the shared work queue (lock bouncing, thundering herd on wake-ups, cache line ping-pong on head/tail pointers). Fix: reduce worker count to match CPU count, or use per-worker queues / work stealing.

**A9.** Voluntary: the task gives up the CPU willingly (blocking on I/O, waiting on a lock, sleeping). Involuntary: the task is preempted against its will (time slice expired, higher-priority task became runnable). Both show up in `/proc/$PID/status` as separate counters.

**A10.** (b). An uncontended futex mutex is a single atomic CAS — ~20 cycles. No syscall, no kernel work. This is why futex-based locks are fast in the common case.

**A11.** Because almost all code uses SIMD instructions shortly after a context switch — memcpy implementations, libc internals, JIT-generated code. The "lazy save" traps on first use, which almost always fires, making the trap cost exceed the save cost. Additionally, LazyFP side-channel vulnerabilities (CVE-2018-3665) made lazy save a security risk. Eager save with efficient XSAVE instructions is both safer and faster.

**A12.** Core scheduling prevents SMT siblings of a physical core from running tasks from different "trust domains" simultaneously. It exists because microarchitectural side-channel attacks (L1TF, MDS) let a task on one SMT sibling leak data from the other. Without core scheduling, the only mitigation was disabling SMT entirely. With core scheduling, each task gets a cookie; the scheduler only co-schedules siblings with matching cookies.
