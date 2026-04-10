# Context Switch — Interview Questions

**Subject:** Operating Systems
**Topic:** Context Switch Mechanics, Cost Analysis, TLB Effects, Cache Pollution
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What state must be saved and restored on a context switch between two user threads in different processes?

**Answer:**

The full set of state involved:

1. **General-purpose registers:** 16 (x86-64) or 31 (AArch64) integer registers plus flags/CPSR.

2. **SIMD registers:** 16 or 32 vector registers at 128–512 bits each. On x86-64, lazy-saved on first SIMD use after switch (via CR0.TS trap) on some designs; always-saved on modern cores because the lazy trick causes more harm than good on SIMD-heavy workloads.

3. **Program counter / instruction pointer.**

4. **Stack pointer.**

5. **Thread-local storage pointer:** FS (on x86-64) or TPIDR (on ARM).

6. **Page table base register:** CR3 on x86-64, TTBR0/TTBR1 on AArch64. Loading this is the step that triggers a TLB flush (unless PCID/ASID is used).

7. **Control and segment registers (mostly unchanged):** Segment descriptors on x86, debug registers on both.

8. **Floating-point and status registers:** Rounding mode, exception state.

9. **Pending signal mask, signal handlers, credentials** — these are per-thread but not hardware state; they live in the task struct and are swapped logically, not physically.

**Between threads of the same process:** The page table stays the same. No CR3 reload, no TLB flush. Items 1–5 and 8 are swapped; item 6 is not. Item 9 is already shared (signal handlers are process-wide in most modes).

**Why the process boundary is expensive:** Reloading CR3 on x86 without PCID triggers a full TLB flush. Until PCID arrived in mainstream Linux use (circa 2018), every process-boundary switch would cost an additional ~100–500 TLB misses as the new task warmed up. With PCID, only the relevant ASID is selected and the old TLB entries remain in place.

### Q2. What does "context switch cost" actually measure, and how is it measured?

**Answer:**

The term "context switch cost" is ambiguous. There are two distinct numbers:

**1. Direct cost:** The time spent inside the scheduler, saving and restoring state. This is the "kernel work" time. On modern x86 it is ~1–3 microseconds, dominated by register save/restore and page-table switching.

**2. Indirect cost:** The time the new task spends running inefficiently because caches, TLB, branch predictor, and prefetchers are cold from the previous task's working set. This is much harder to measure because it depends on the workload.

**Direct cost measurement:**

- `perf stat -e context-switches workload`: counts the switches. Combined with `perf bench sched pipe` (which measures bare-bones switch latency): a pipe-based ping-pong gives a ~2 µs/switch number on modern hardware.

**Indirect cost measurement:**

- Run a benchmark that is cache-sensitive (e.g., a traversal of a 10 MB array) with and without concurrent scheduling pressure. The difference is the indirect cost.
- Use `perf stat -e cache-misses,dTLB-load-misses` during a context-switch-heavy workload to see the cold-start miss penalty.
- Compare CPU-bound workloads with and without `taskset` pinning — pinned tasks avoid cross-CPU cache loss.

**Realistic total cost:**

For a task with a working set that fits in L2 but not L1, a context switch costs:

- ~2 µs direct + ~50 µs cold L1 miss bursts on resumption = **~50 µs total**.

For a task with a working set larger than L2:

- ~2 µs direct + several hundred µs of L2/L3 misses on resumption = **~0.5 ms total**.

**Implication:** Context switches at rates above ~1000/sec/core start consuming non-trivial CPU for their own overhead, plus much more for cache warming. Above 10,000/sec/core, the system is spending most of its time on switches, not work.

### Q3. How does a blocking syscall cause a context switch?

**Answer:**

Flow of a blocking `read()` on an empty pipe:

1. **User task calls `read(fd, buf, 1)`.** This traps into the kernel via `syscall` / `svc`.

2. **Kernel entry saves user-mode state.** The user registers are saved to the task's kernel stack.

3. **`sys_read()` runs** and eventually calls the pipe's read method, `pipe_read()`.

4. **`pipe_read()` finds the pipe empty.** It needs to wait.

5. **Add the task to the pipe's wait queue.**

6. **Set task state to `TASK_INTERRUPTIBLE`.** It is no longer runnable.

7. **Call `schedule()`** — the central scheduler entry point.

8. **Scheduler picks the next runnable task** from the run queue (or enters idle if none).

9. **Context switch** — save current task's kernel stack pointer, load next task's. Restore next task's kernel state and return from its prior `schedule()` call.

10. **(Much later)** Another task writes to the pipe, which wakes the waiting task via `wake_up_interruptible(&pipe->waitq)`.

11. **Waker's path:** Set the waited task's state to `TASK_RUNNING`, add it back to a run queue. This does not immediately run it — it just makes it runnable.

12. **On the next scheduling decision, the waited task is selected.**

13. **Control returns to inside `schedule()`** for that task, and then up the call stack to `pipe_read()`.

14. **`pipe_read()` retries the operation,** now successful (data is available).

15. **Return to user space** with the read count.

**Key observations:**

- A blocking syscall involves **two context switches** — one when the task blocks, one when it wakes. Each has the full cost discussed in Q2.

- Between the two switches, the blocking task's cache lines are gradually evicted by whatever is running in its place. The cold-cache cost on wake-up is proportional to how long the block lasted.

- This is why **async I/O (epoll, io_uring, aio)** is preferred for high-throughput servers: one thread manages many I/O operations without blocking on any of them, avoiding the context-switch amplification.

**Tight loop cost:** A worker thread that repeatedly does `read(); process(); read(); process();` on small requests can spend >50% of its runtime on context switch overhead if each read blocks briefly. This is one of the classic "why is my async rewrite 5× faster?" scenarios.

---

## Intermediate

### Q4. Compare the cost of switching between two threads of the same process vs two threads of different processes.

**Answer:**

**Same process (intra-process thread switch):**

- No CR3 reload. TLB stays valid. No TLB flush overhead.
- Kernel stacks are different, so kernel-level save/restore is the same as any switch.
- User stacks are different, so the cache working set for the thread-local portion changes.
- SIMD registers are saved/restored normally.
- Heap and static data are shared, so their cache lines remain valid for the new thread if both threads were touching the same data.

**Different processes (inter-process thread switch):**

- CR3 reload. Without PCID, this flushes the entire TLB. With PCID, only the new ASID is selected but the old entries remain (they may be reclaimed later if the TLB fills).
- Completely different address spaces — L1, L2, L3 caches hold the old process's data, which is irrelevant to the new one. The new process suffers cold-cache misses on its own working set.
- User page tables are different — different physical pages for heap, stack, text.
- If the two processes share nothing (no shared libraries mapped to the same VAs, different binaries), the cache overlap is near-zero.

**Numerical difference:**

- **Direct cost:** Same-process switch ~1 µs; cross-process switch ~2–3 µs (extra CR3 load, bigger kernel bookkeeping).
- **TLB cost:** Same-process switch = 0; cross-process without PCID = 50–200 TLB misses @ ~20 cycles each = ~1–4 µs additional; cross-process with PCID = 0 (assuming the ASID is hot).
- **Cache cost:** Highly workload-dependent. Same-process with shared data: near 0 indirect cost. Cross-process: depends on working set — can be 10–1000 µs of cold-cache runtime.

**When this matters:**

- **Lots of processes, small working sets:** Cross-process switch cost is dominated by the CR3 reload and a bit of TLB work. On PCID systems, this is nearly free. Linux running 100 processes per core with frequent switches is fine.

- **Lots of processes, large working sets:** Cross-process switches evict each other's caches, and performance degrades rapidly. This is why servers tend to use a few processes with many threads, not many processes with few threads each.

- **Multithreading within one process:** Cheap switches, cache reuse, easy data sharing. The common design for compute-heavy servers (database engines, web servers, game servers).

**Design implication:** "Threads are cheaper than processes" is a cache and TLB statement, not a creation-cost statement. The creation difference (page table setup) is amortised over the lifetime; the per-switch difference affects every context switch.

### Q5. What is PCID (Process Context Identifier) and how does it reduce context switch cost?

**Answer:**

**PCID** is an x86 feature that tags each TLB entry with a 12-bit ID identifying the address space it belongs to. When a CR3 load switches address spaces, the TLB is **not** flushed; instead, the hardware simply starts using a different ASID for lookups. Entries from other ASIDs remain in the TLB, invisible to the current one.

**Hardware support:**

- Intel: Introduced in Westmere (~2010), but not used by Linux until Kaiser/KPTI in 2018 when the cost of TLB flushes became intolerable (see Meltdown mitigation).
- AMD: ASID support in x86-64 from the start, with similar semantics.

**Linux usage:**

- Without PCID, every CR3 reload on a context switch flushes the TLB. The incoming task incurs tens to hundreds of TLB misses before steady-state operation.
- With PCID, each process is assigned a short-lived PCID. Context switches just load the new PCID-tagged CR3. TLB entries for both old and new processes coexist.
- Linux recycles PCIDs in LRU fashion; when the pool (4096 entries on x86) is exhausted, the oldest is reused with a forced flush of its entries.

**Kernel PCIDs with KPTI:**

After KPTI, each process has *two* page tables — a user-only one and a kernel-including one. Without PCID, every syscall would flush the TLB twice. With PCID:
- Each process has two PCIDs (user and kernel).
- Syscall entry/exit switches between them without flushing.
- Context switch still works normally.

This is why KPTI is tolerable on PCID systems (~5% overhead on syscall-heavy workloads) but catastrophic on non-PCID systems (~30% overhead) — the difference is whether the TLB flush is on every syscall or not.

**ARM ASIDs:** Very similar concept, 8 or 16 bits depending on the implementation. Used from the beginning of ARMv7.

**Measurement:** On a pre-KPTI workload that creates thousands of processes per second, enabling PCID reduces `perf stat dTLB-load-misses` counts by ~10× and restores ~5–10% of baseline throughput.

### Q6. A server has worker threads that wake up from a shared work queue. As the worker count grows from 8 to 128 on a 16-core machine, throughput decreases. What's happening?

**Answer:**

Classic over-subscription + wake-up contention. Three interacting effects:

**1. Excess context switching.**

With 128 workers on 16 cores, each core has 8 runnable tasks on average. The CFS time slice is `max(min_granularity, latency / N)` = `max(0.75 ms, 6 ms / 8)` = 0.75 ms. Every 0.75 ms, each worker is preempted and replaced.

- Context switch rate: 16 cores × (1 / 0.75 ms) = ~21,000/sec.
- Each switch costs ~2 µs direct + cold-cache indirect.

Even at a conservative 10 µs total cost, that is 16 × 10 µs / 0.75 ms = **21% of total CPU lost to switching**.

**2. Thundering herd on the shared work queue.**

A shared condvar or lock-based queue wakes all waiters on each item arrival. Only one worker gets the item; the rest cycle through wake-up, lock attempt, re-sleep. This amplifies the scheduler work further.

**3. Cache and false sharing.**

128 workers poking a shared work queue head pointer bounce that cache line between cores. Every lock acquisition is a coherence miss. If the queue has a mutex plus a head pointer on the same cache line, the contention is even worse.

**Diagnostics:**

- `perf stat -e context-switches`: if the rate per second per core exceeds ~5000, context switching is significant.
- `perf top`: if `__schedule`, `pick_next_task_fair`, and `futex_wait` dominate, the scheduler is the bottleneck.
- `perf c2c`: if the work-queue lock cache line shows up as highly-contended, false sharing or lock contention is the issue.

**Fixes:**

1. **Reduce worker count to match CPU count.** 16 workers on 16 cores is often optimal.

2. **Per-worker queues.** Each worker has its own queue; a dispatcher assigns items. No contention on dequeue.

3. **Work-stealing deques.** Each worker has a local deque; idle workers steal from others' tails. Minimal contention in the common case.

4. **Wake-one instead of wake-all.** Use `pthread_cond_signal` not `broadcast`; use `EPOLLEXCLUSIVE` on epoll-based dispatch.

5. **Batching.** Workers take multiple items per dequeue to amortise locking cost.

**Rule of thumb:** Thread count should match CPU count for compute-bound work. For I/O-bound work, slightly more (to cover blocking) — but consider async I/O, which lets one thread cover thousands of I/O ops without any extra threads.

---

## Advanced

### Q7. Describe lazy FPU save and why modern systems have moved away from it.

**Answer:**

**Lazy FPU save** (also called "FPU save on demand") was a classic optimisation where the floating-point/SIMD register state was not saved on every context switch. Instead:

1. On context switch, the kernel sets the `TS` (Task Switched) bit in CR0. The FPU registers are NOT saved.
2. If the new task doesn't use FPU, no save/restore ever happens — saved cost.
3. If the new task does use FPU, the first FPU instruction raises a `#NM` (Device Not Available) exception.
4. The kernel handles `#NM`: saves the previous task's FPU state, loads the new task's FPU state, clears `TS`, and resumes.

**Why it existed:** Historical FPUs were slow to save/restore (x87 state is ~100 bytes, SSE adds 512, AVX adds more). Many tasks never touched the FPU. Lazy save avoided spending hundreds of cycles on state that would not be used.

**Why modern systems have moved to eager save:**

1. **FPU-using code is universal now.** Memcpy implementations use SIMD. Libc internals use SSE. Browsers, databases, almost everything touches SIMD in the first few microseconds after a context switch. The "lazy save avoided work" assumption is false: the trap almost always fires.

2. **`#NM` trap cost exceeds the save cost.** The trap itself is a privilege transition and a non-trivial chunk of code. Modern `XSAVE` can store/restore AVX-512 state in ~30–50 cycles. The trap is slower.

3. **Security — Spectre v2 / LazyFP.** LazyFP (CVE-2018-3665, 2018) exploited the `#NM` trap to leak FPU register state across context boundaries. The speculative FP state of the *previous* task could be read by the new task before the kernel handled the trap. The fix was to always eagerly save/restore, making lazy save a liability not a win.

4. **XSAVE hardware support is efficient.** The `XSAVE` family of instructions (XSAVE, XSAVEOPT, XSAVEC, XSAVES) writes the FPU/SIMD state compactly and only saves portions that are dirty. The hardware makes eager save cheap.

**Linux state:** Modern Linux uses eager FPU save (since ~4.14). Lazy FPU save is gone. The kernel always saves/restores on every context switch.

**Interview insight:** This is a good example of a classic kernel optimisation that was wiped out by changing workload assumptions and security requirements. "Lazy save" was taught for years; now it is an anti-pattern.

### Q8. Explain core scheduling (SMT gang scheduling) in modern Linux and why it exists.

**Answer:**

**Core scheduling** is a feature (merged into Linux 5.14, 2021) that ensures the two SMT siblings of a physical core only run tasks from the same "trust domain" simultaneously. If a high-security task is running on sibling 0, sibling 1 must run either another task from the same trust domain or the idle task — not an untrusted task.

**Motivation — L1TF and MDS side channels:** Microarchitectural data sampling attacks (MDS, L1TF, CacheOut, ZombieLoad) let a malicious task running on one SMT sibling leak data from the sibling thread. If the sibling is processing kernel data or another tenant's data, the attacker can extract it through timing side channels.

**Without core scheduling:** Two untrusted tenants running on the same physical core share microarchitectural state and can potentially leak from each other. The only mitigation was to disable SMT entirely, losing ~30% throughput on the affected cores.

**With core scheduling:** Each task is tagged with a **cookie** (a 64-bit identifier representing a trust domain). When scheduling, the CPU enforces that both SMT siblings either run tasks with the same cookie or run idle. Cross-cookie execution on sibling threads is forbidden.

**Cookie assignment:** Set by `prctl(PR_SCHED_CORE, ...)`. Typically:
- All threads of a single process share a cookie (threads inside a process trust each other).
- Different processes get different cookies by default.
- A cloud orchestrator (Kubernetes with runtime integration) assigns the same cookie to all processes of one tenant.
- Untrusted workloads get unique cookies.

**Cost:**

- When only one tenant has runnable work, the sibling sits idle — losing the SMT throughput benefit for that core.
- Scheduler complexity increases — pick-next-task must find a matching-cookie task for both siblings.
- Typical overhead: 10–20% throughput loss in pathological cases, near-zero if the workload mix allows frequent cookie matches.

**Use cases:**

1. **Cloud multi-tenancy.** Same tenant on both siblings, not cross-tenant.
2. **Kernel vs user trust:** The kernel's tasks get one cookie, user tasks another (though this has significant performance cost).
3. **Hypervisor workloads.** A VM's vCPUs share a cookie so they don't leak to other VMs' vCPUs.

**Alternatives considered:**

- **Disable SMT entirely** — simplest but loses ~30% throughput. Used by some high-security environments (AWS Nitro-based workloads can opt out of SMT).
- **Application-level partitioning** — put workloads on physically separate cores via cpuset. Works but requires static allocation.
- **Hardware fixes** — Intel's newer cores have some L1TF mitigations built in, but not comprehensive. Core scheduling is the software mitigation for the general case.

**Interview insight:** Core scheduling is a modern (post-2021) feature motivated by a specific class of security problems. A candidate who knows it exists and can explain the cookie-based enforcement demonstrates they track recent kernel security work.

### Q9. What is a "syscall fast path" and how does VDSO avoid context switches?

**Answer:**

A **syscall fast path** is an optimisation for frequently-called, cheap syscalls that returns data without fully entering the kernel — specifically without saving all user state and switching to kernel mode's privileged execution.

**VDSO (Virtual Dynamic Shared Object):** A shared library-like structure the kernel maps into every process's address space containing:

1. **Code** for a few specific "syscalls" (`gettimeofday`, `clock_gettime`, `getcpu`, `time`).
2. **Data pages** containing current time, CPU ID, and other frequently-needed kernel-maintained data.

**How it works for `clock_gettime(CLOCK_MONOTONIC)`:**

1. The user calls `clock_gettime()`.
2. libc's implementation jumps to the VDSO code, not to a `syscall` instruction.
3. The VDSO code reads the current time from a kernel-maintained data page, applies any rate-scaling adjustment, and returns — all in user mode.
4. No syscall, no context switch, no trap.

**Cost comparison:**

- Real syscall: ~100 ns (syscall entry, user-to-kernel state save, kernel work, return, user-to-kernel state restore).
- VDSO call: ~10 ns (function call + a few reads).

**The kernel's side:** It maintains the data pages with each tick, writing the current time into a memory-mapped region visible to all processes. Updates use a sequence counter so user reads can detect mid-update races and retry.

**Which syscalls are VDSO-eligible:**

- `clock_gettime(CLOCK_MONOTONIC / CLOCK_REALTIME / CLOCK_BOOTTIME / ...)` — time reads
- `gettimeofday` — deprecated but still VDSO
- `time` — even cheaper
- `getcpu` — which CPU am I running on
- `clock_getres` — resolution query
- On some architectures: `sigreturn` and a few other signal-related helpers

**What VDSO cannot do:**

- Anything that requires kernel mutation: `write`, `read`, `mmap`, `fork`, etc.
- Anything requiring capability checks: `setuid`, `mount`, etc.
- Anything that blocks.

**Why this matters:** Applications that call `clock_gettime()` millions of times per second — profilers, telemetry, tracing libraries, event loops — would be crippled by a 100 ns-per-call syscall cost. VDSO makes this effectively free.

**Interview insight:** VDSO is the answer to "how is `clock_gettime()` so fast?" and showcases the principle that the kernel can hand out read-only data to user space without requiring a syscall for every access.

### Q10. Describe how CPU frequency scaling interacts with context switching, and why a scheduler might make frequency-aware decisions.

**Answer:**

Modern CPUs can run at many different frequencies — from a low idle frequency (say 800 MHz) to a high turbo frequency (say 5 GHz), with transitions taking tens to hundreds of microseconds. The choice of frequency affects both performance and power.

**Frequency governors:**

- **`performance`** — always at maximum frequency. No DVFS. Good for benchmarks; bad for power.
- **`powersave`** — always at minimum frequency. Terrible performance.
- **`ondemand`** (old) — samples CPU utilisation every ~10 ms; ramps up on busy, down on idle.
- **`schedutil`** (current default) — uses CFS load signals to directly drive frequency decisions, tightly integrated with the scheduler.
- **Intel `intel_pstate`** — hardware-assisted P-state selection, more aggressive.

**Interaction with context switching:**

1. **Frequency is per-core (usually).** A core running a busy task may be at 4 GHz while an adjacent core at idle is at 800 MHz. When a task migrates, it inherits the new CPU's current frequency — possibly a jarring drop if the new CPU was idle.

2. **Frequency transition latency.** Ramping from idle to max takes ~100 µs on modern hardware. For a just-woken task expecting peak performance, this is a significant fraction of its first time slice.

3. **Periodic P-state updates.** Schedutil updates target frequency every 10 ms (or on significant load change). A task that wakes, runs for 5 ms, and sleeps again may never see the high-frequency state.

**Scheduler awareness:**

- **Wake on cache-warm core** is good for cache but may land on a slow-frequency core. The scheduler weighs both.
- **Wake on fast-frequency core** wakes faster but may lose cache. Schedutil prefers this for latency-sensitive wake-ups.
- **Energy model-aware scheduling** (EAS, used in Android and some Linux deployments) models each CPU's energy cost vs performance and places tasks to minimise total energy.

**Big.LITTLE and heterogeneous cores:**

On big.LITTLE or Intel P/E-core systems, cores have fundamentally different performance and efficiency curves. A small core at full frequency is still slower than a big core at the same power. The scheduler must decide:

- **Latency-sensitive task** → big core.
- **Throughput task** → spread across available cores, preferring efficiency.
- **Background / idle / batch task** → small cores if possible.

Android's EAS has used this approach since 2016. Linux upstream gained proper EAS support more recently; Windows added thread-director-based scheduling for Intel Alder Lake.

**Interview insight:** A modern scheduler is not just about fairness and priority — it is a joint optimisation across CPU frequency, cache locality, power, and heterogeneous core capacity. A candidate who can articulate this multi-dimensional trade-off, beyond "put the task on a free CPU", demonstrates awareness of current kernel work.
