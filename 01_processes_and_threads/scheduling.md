# Scheduling — Interview Questions

**Subject:** Operating Systems
**Topic:** Scheduler Classes, CFS, Run Queues, Load Balancing, Real-Time
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is a scheduler and what decisions does it make?

**Answer:**

A **scheduler** is the kernel subsystem that decides which runnable task runs on which CPU, and for how long. Its core decisions:

1. **Which task runs next on a given CPU?** Picked from the per-CPU run queue by the scheduler's policy.
2. **When to preempt the running task?** On tick, on wake-up of a higher-priority task, on voluntary yield, or at expiration of a time slice.
3. **Which CPU to run a task on?** Assigned at wake-up and re-evaluated by load balancers.
4. **When to migrate tasks between CPUs?** Periodic balancing or when a CPU goes idle while another is overloaded.

**Constraints the scheduler balances:**

- **Throughput:** Maximise useful work per second.
- **Latency:** Minimise time from task wake-up to first run ("wakeup latency") and from task wake-up to task completion (end-to-end latency).
- **Fairness:** Every task gets its allotted share.
- **Priority:** High-priority tasks run before low-priority ones.
- **Locality:** Prefer the cache-warm CPU where the task last ran.
- **Power:** Consolidate work on fewer cores when possible; let idle cores sleep.

**These constraints conflict.** Fairness and latency can fight priority. Locality and load balancing fight each other. Throughput and power fight. The scheduler is the arbiter.

### Q2. What is a scheduler class in Linux and what are the main ones?

**Answer:**

Linux has a **modular scheduler** where different scheduler classes handle different kinds of tasks. Each class has its own policy; the framework dispatches tasks to the class that owns them.

**Classes, in priority order (highest first):**

1. **`stop_sched`** — Not for user tasks. Used for "migration threads" that preempt anything to run urgent kernel work.

2. **`dl_sched` (Deadline, SCHED_DEADLINE):** Hard-real-time Earliest Deadline First (EDF) scheduler. Tasks specify a runtime, period, and deadline; the scheduler guarantees the runtime will complete before the deadline if admission control accepts the task.

3. **`rt_sched` (Real-time, SCHED_FIFO / SCHED_RR):** Fixed-priority real-time. SCHED_FIFO runs until it blocks or yields; SCHED_RR is the same but with round-robin within a priority level. 99 priority levels (1–99, higher is more important). Runs before any non-RT task.

4. **`fair_sched` (CFS, SCHED_OTHER / SCHED_BATCH / SCHED_IDLE):** The default scheduler for normal user tasks. Nice-weighted virtual-time fairness.

5. **`idle_sched`** — The idle task. Runs when nothing else is runnable.

**Dispatch logic:** On every scheduling decision, the framework asks each class in priority order "do you have a task to run?". The first class that says yes supplies the next task. This means a single runnable SCHED_FIFO task will always run before any SCHED_OTHER task.

**User API:**

- `sched_setscheduler(pid, policy, param)` — change a task's policy.
- `nice(value)` — adjust CFS weight (SCHED_OTHER only).
- `chrt -r -p 50 $PID` — shell command to set a task to SCHED_RR priority 50.

**Real-time caveats:**

- SCHED_FIFO with no blocking can starve *everything else* including the kernel. Linux provides `RLIMIT_RTTIME` and the sysctl `sched_rt_runtime_us` to cap total real-time CPU usage.
- `mlockall()` is usually needed to prevent page faults from introducing non-determinism.
- Real-time tasks on a non-RT_PREEMPT kernel can still be delayed by kernel sections with preemption disabled. For true determinism, use the PREEMPT_RT patchset (merged into mainline Linux 6.12 as the real-time configuration option).

### Q3. What is a run queue, and why is it per-CPU rather than global?

**Answer:**

A **run queue** is the data structure holding runnable tasks waiting for CPU time. In Linux, each CPU has its own run queue (`struct rq`) containing:

- The CFS red-black tree of runnable fair tasks.
- Per-class sub-queues for RT and deadline tasks.
- The currently-running task.
- Load metrics, idle state, and load-balancing statistics.

**Why per-CPU:**

1. **Lock contention.** A global run queue would be a single point of contention on wake-up and preemption. Every core calling the scheduler would serialise through one lock. On a 128-core machine this becomes catastrophic.

2. **Cache locality.** A task woken on a CPU is inserted into that CPU's run queue without touching another CPU's cache lines. No coherence traffic for the common case.

3. **NUMA friendliness.** Different NUMA nodes can be handled independently. A task on node 0 does not disturb node 1's scheduler state.

**Why this creates complications:**

1. **Load imbalance.** If one CPU gets many wake-ups and another gets few, the first will be overloaded while the second is idle. A **load balancer** runs periodically to migrate tasks and equalise load.

2. **Wake-up placement.** When a task is woken, which CPU should it go on? Choices: its previous CPU (cache-warm), the waker's CPU (possibly sharing cache if hot data was just produced), an idle CPU (reducing latency), or the least-loaded CPU (fairness). Linux uses a heuristic weighing all of these via `select_task_rq_fair()`.

3. **Global fairness is hard.** Each per-CPU queue maintains its own fair ordering, but there is no guarantee of global fairness across CPUs without periodic balancing. Linux accepts brief imbalances and corrects them at balancer intervals.

**Contrast — global run queue designs:** Simpler schedulers (early Linux 2.4, BSD 4.4) used a single global run queue with a single lock. They scaled terribly past a handful of cores. The O(1) scheduler (Linux 2.6 early) introduced per-CPU queues, and CFS continued in that vein.

---

## Intermediate

### Q4. Explain load balancing in Linux. What events trigger it, and what factors weight the decision?

**Answer:**

**Load balancing** moves tasks between per-CPU run queues to equalise CPU utilisation. It is invoked:

1. **Periodically** via a tick-driven timer (`scheduler_tick` → `trigger_load_balance`). Frequency depends on the system's load and CPU's current idle state.

2. **When a CPU becomes idle** (`newidle_balance`): if this CPU has nothing to do, look for work on a neighbour before going idle.

3. **When a task wakes up** (`select_task_rq`): pick the best CPU for the newly-runnable task, which may be different from its previous CPU.

4. **When a task is forked:** choose a good initial CPU for the new task.

5. **Explicitly** via sysfs: writing to `/sys/fs/cgroup/...` cpuset or affinity masks forces migration.

**The sched domain hierarchy:**

Linux models CPU topology as a tree of **scheduling domains**. For a typical dual-socket server:

```
NUMA (across sockets)
  └── Socket (across dies/chiplets)
       └── LLC (shared L3)
            └── SMT (hyperthread siblings)
```

Load balancing walks up this tree. At each level, it measures load across sibling groups and migrates tasks if imbalance exceeds a threshold. Balancing is cheaper at lower levels (SMT: no cache loss) and more expensive at higher levels (NUMA: full cache reload + remote memory access cost).

**Balance decision weights:**

- **CPU weight sum** — total nice-weighted load on each run queue.
- **CPU capacity** — some CPUs may have lower nominal capacity (e.g. big.LITTLE, cores throttled by thermal limits).
- **Load average** over various windows — instantaneous load is noisy; averaged load is more reliable.
- **Cache-hot task reluctance** — a task that has run recently on a CPU is "cache hot" and the scheduler is reluctant to move it (governed by `sched_migration_cost_ns`).
- **NUMA preference** — tasks are preferred to stay near their memory.

**Imbalance threshold:** The balancer only moves tasks if the imbalance exceeds a threshold proportional to the domain level. Small imbalances at the SMT level are rebalanced aggressively; small imbalances at the NUMA level are tolerated.

**Cost of balancing:** Load balance itself is a scan over per-CPU statistics plus a migration if needed. On a large machine this can be 10–100 microseconds. Migration itself is cheap (just changing which CPU's run queue holds the task) but the downstream cost — cold caches, TLB misses on the new CPU — is substantial.

### Q5. What is the difference between SCHED_FIFO and SCHED_RR?

**Answer:**

Both are real-time policies with fixed priorities (1–99, higher runs first). The difference is in what happens when multiple tasks at the same priority level are runnable:

**SCHED_FIFO (First-In, First-Out):**

- A running task continues until:
  1. It blocks (waiting on I/O, a lock, etc.).
  2. A higher-priority task becomes runnable and preempts it.
  3. It explicitly yields (`sched_yield`).
- Same-priority tasks never preempt each other. Once a SCHED_FIFO task of priority P starts, it runs until one of the above conditions.
- Within a priority level, the order is FIFO — the task that became runnable earliest runs first.

**SCHED_RR (Round-Robin):**

- Same as SCHED_FIFO except a running task is preempted after its time slice expires if another task of the same priority is waiting.
- The time slice is configurable via `sched_rr_get_interval()` (default ~100 ms).
- The preempted task is added to the tail of its priority queue; the next same-priority task runs.
- Higher-priority preemption still happens normally.

**When to use which:**

- **SCHED_FIFO** for exactly-one-task-per-priority-level systems. If you guarantee no two tasks share a priority, time-slicing is irrelevant and FIFO's simpler semantics are cleaner. This is the idiomatic way to design hard-real-time.

- **SCHED_RR** when multiple threads genuinely need to share a priority and you want them to alternate. Rare in well-designed real-time systems.

**Common mistake:** Setting all threads to SCHED_FIFO with the same priority hoping for "fast, real-time" behaviour. What you get is cooperative multitasking — the first thread to run hogs the CPU until it blocks, starving the others. The cure is either distinct priorities or SCHED_RR.

**Danger:** A tight loop in a SCHED_FIFO task with the highest priority starves *all* other work on its CPU, including kernel threads and some system services. On a single-CPU system this can hang the machine; on a multi-CPU system other CPUs keep running but the affected CPU is useless. Linux's `sched_rt_runtime_us` / `sched_rt_period_us` throttle protects against this by capping total real-time CPU consumption.

### Q6. How does voluntary vs involuntary context switch differ, and why does the distinction matter?

**Answer:**

- **Voluntary context switch:** The task actively gives up the CPU. Common causes: blocking on I/O, waiting on a lock, sleeping (`nanosleep`), explicit `sched_yield()`.

- **Involuntary context switch:** The task is preempted against its will. Common causes: time-slice expiration, higher-priority task becoming runnable, load balancer migration.

**Observability:**

- `/proc/$PID/status` shows `voluntary_ctxt_switches` and `nonvoluntary_ctxt_switches` counters.
- `perf stat -e context-switches,cpu-migrations` reports both together.
- A task with high involuntary switches is being preempted often — either because higher-priority work is contending, or because its time slice is shorter than its compute burst.

**Why the distinction matters:**

1. **Performance tuning.** A CPU-bound task with many involuntary switches is losing time to preemption overhead. Solutions: raise priority (if the task is actually latency-critical), increase the CFS time slice, move the task to an isolated CPU, or reduce the competing workload.

2. **Latency analysis.** A task with a *voluntary* context switch is waiting for something specific (lock, I/O). If this is too frequent, the workload is I/O-bound or contention-bound and scaling up won't help without fixing the root cause.

3. **Fairness tuning.** If a low-priority task has many involuntary switches, it is being starved by higher-priority work. You may need to adjust priorities or use `cpuset` isolation.

4. **Capacity planning.** Involuntary switches above ~10,000/sec/core typically indicate the system is overloaded and should be scaled out or partitioned.

**Example analysis:**

A server with 1000 worker threads running on 8 CPUs, showing 200k context switches/sec. Naively that is 25k/sec/core — very high.

- If *voluntary*: workers are blocking on I/O most of the time. The real question is whether the I/O layer is the bottleneck. Fix: better batching, fewer syscalls, async I/O.
- If *involuntary*: workers are CPU-bound but there are too many of them. Fix: reduce thread count to match CPU count, use a thread pool sized to `nproc`.

Both show the same "context switches/sec" number but require opposite remedies. The voluntary/involuntary split is how you tell which.

---

## Advanced

### Q7. Describe how the CFS runqueue uses vruntime and the "minimum granularity" concept.

**Answer:**

CFS maintains per-task **virtual runtime** (`vruntime`) representing how much CPU a task has consumed, adjusted by its nice-derived weight:

$$\Delta \text{vruntime} = \Delta \text{wall time} \times \frac{\text{NICE\_0\_LOAD}}{\text{task weight}}$$

A task at nice 0 (weight 1024) accumulates vruntime at wall-clock rate. A higher-priority task (weight 2048) accumulates at half that rate — so it looks "younger" than nice-0 tasks and runs preferentially. A lower-priority task (weight 512) accumulates at double rate and falls behind.

**The red-black tree:** CFS stores runnable tasks in a self-balancing BST keyed by vruntime. The leftmost node is always the smallest-vruntime task — the one to run next. O(log N) insertion, O(1) leftmost access (cached pointer).

**Running a task:**

1. Remove from tree (it's now running).
2. Record its start wall time.
3. At each tick, update `curr->vruntime += (wall_time_elapsed * NICE_0_LOAD / curr->weight)`.
4. Check if curr should be preempted:
   - If its execution exceeds `sched_min_granularity_ns`, AND
   - A different task with smaller vruntime exists in the tree (`curr->vruntime > leftmost->vruntime + buffer`),
   - Then mark for preemption.
5. On preemption, reinsert curr with its updated vruntime.

**Minimum granularity:**

The `sched_min_granularity_ns` sysctl (default ~0.75 ms) is the minimum time a task runs before it can be preempted. Without this, a tight contention scenario (many equal-priority tasks) would cause the scheduler to preempt on every tick, thrashing.

**Target latency:**

The `sched_latency_ns` sysctl (default ~6 ms) is the period over which CFS tries to give every runnable task at least one slice. The per-task slice is:

$$\text{slice} = \max\left(\text{sched\_min\_granularity\_ns}, \frac{\text{sched\_latency\_ns}}{\text{num runnable}}\right)$$

For 1 runnable task: slice = 6 ms (the whole latency period).
For 8 runnable tasks: slice = 0.75 ms each (the minimum).
For 20 runnable tasks: slice stays at 0.75 ms, total period extends to 15 ms — fairness window grows when the system is heavily loaded.

**Sleep and vruntime catch-up:**

A task that sleeps for a long time has an old vruntime. If it came back without adjustment, it would monopolise the CPU until its vruntime caught up to the minimum, starving everything else. CFS avoids this by capping the wake-up vruntime at `cfs_rq->min_vruntime - sched_latency_ns / 2` (approximately): the task is given some credit for sleeping but not so much that it hogs the CPU.

**Fork handling:** A newly-forked task gets its parent's current vruntime so it starts competing fairly. Some variants add a small penalty so the parent cannot clone itself to gain more CPU.

**Interview insight:** CFS's elegance is that it encodes fairness as an invariant on vruntime without needing heuristic "interactivity boosts" like the O(1) scheduler needed. Tasks that sleep a lot naturally have lower vruntime and get picked first on wake-up; CPU hogs naturally have higher vruntime and get deprioritised. No special cases.

### Q8. What is CPU isolation and how does it help low-latency workloads?

**Answer:**

**CPU isolation** dedicates one or more CPUs to a specific workload, excluding the kernel's general-purpose scheduling and load balancing from touching them. A latency-critical task can run alone on an isolated CPU with essentially no interruption.

**Linux mechanisms:**

1. **`isolcpus=` kernel command-line parameter.** Tells the scheduler not to run any task on the specified CPUs during normal scheduling. Tasks are only placed there via explicit affinity.

2. **`nohz_full=` kernel parameter.** Removes the scheduler tick from specified CPUs when only one task is running on them — eliminating the periodic 1 kHz timer interrupt.

3. **`rcu_nocbs=` kernel parameter.** Offloads RCU grace-period callbacks from isolated CPUs, preventing RCU work from running there.

4. **`taskset` / `sched_setaffinity()`** — pin a task to specific CPUs.

5. **cpuset cgroups** — group-level CPU restriction. A cgroup can be restricted to a set of CPUs.

**What isolation eliminates:**

1. **Scheduler ticks** (1 kHz by default in Linux) — with `nohz_full`, no tick on CPUs running one task. Saves ~1 µs per tick.

2. **Timer interrupts** — fewer periodic interrupts.

3. **Kernel workqueues and kernel threads** — normally scheduled across all CPUs, now restricted to non-isolated ones.

4. **IRQ routing** — interrupts can be steered away from isolated CPUs via `/proc/irq/*/smp_affinity`.

5. **Load balancing** — the scheduler will not migrate any task onto the isolated CPUs even if they are idle.

**What isolation does NOT eliminate:**

1. **SMI (System Management Interrupt)** — BIOS-level interrupts that run in SMM. Untouchable from Linux. A hardware-level problem, mitigated only by server BIOS tuning.

2. **TLB shootdowns** — any kernel operation that modifies a page table shared with the isolated task still triggers a shootdown.

3. **NMIs** — non-maskable interrupts for things like RAS, watchdog.

4. **Machine check events** — by definition urgent and unavoidable.

**Typical results:** A well-isolated CPU running a tuned real-time workload on RT_PREEMPT Linux can achieve worst-case wake-up latencies of 10–30 µs. A non-isolated CPU on a busy system can easily show 1–10 ms worst case.

**Use cases:**

1. **Financial trading** — latency-critical market-data processing and order placement. Sub-microsecond variance is worth real money.

2. **Telecommunications** — 5G RAN processing, DPDK-based packet processing.

3. **Industrial control** — motor control, robotics, high-precision timing.

4. **Game servers and real-time audio** — predictable latency over raw throughput.

**Cost:** Isolated CPUs are underutilised by design — they sit idle when the critical task does not need them. This is the price of predictability. On a 16-core box, isolating 2 cores for a trading path sacrifices ~12% of general-purpose capacity.

**Interview insight:** A candidate who can name specific mechanisms (`isolcpus`, `nohz_full`, `taskset`) and trade-offs demonstrates real exposure to production low-latency Linux. Vague answers like "use real-time mode" signal someone who has read about this but not done it.

### Q9. What is the EEVDF scheduler and why is it replacing CFS?

**Answer:**

**EEVDF** (Earliest Eligible Virtual Deadline First) is a scheduler design proposed by Stoica and Abdel-Wahab in 1995 and now replacing CFS in Linux, landing in 6.6 (October 2023) with progressive rollout through subsequent kernels.

**Why replace CFS?**

CFS is fair but has weak latency guarantees. Its weighted-virtual-time model ensures every task gets its fair share over a window but does not bound the wake-up-to-run latency for any specific task. Interactive or latency-sensitive tasks can be delayed by the full `sched_latency_ns / 2` or more, even when higher-priority structurally. CFS's only knob for "please run soon" is nice level, which is coarse-grained.

**EEVDF's additions:**

1. **Eligible time:** Each task becomes "eligible" to run when its virtual time is at or below the current system virtual time. A task gets "credit" for sleeping that it can spend on earlier eligibility after waking.

2. **Virtual deadline:** Each eligible task has a virtual deadline = eligible time + (slice / weight). This is the latest time the task *should* get its slice by.

3. **Scheduling rule:** Among eligible tasks, run the one with the earliest deadline. If multiple, tie-break by virtual runtime.

**Why this gives better latency:**

- A task waking up with a short deadline gets scheduled immediately, because its deadline is ahead of the running task's.
- A task that has been running long enough pushes its deadline out, losing priority to newer arrivals.
- The fairness property is preserved: over a long window, each task gets its weighted share.
- But individual-task latency is now bounded: a task's wait is at most its slice, not the full fair-sharing period.

**User-visible benefits:**

- **Better interactive response.** GUI tasks waking up in response to input get scheduled faster.
- **Configurable per-task slice** via `sched_setattr()` — a task can request a smaller slice for lower latency at the cost of more preemption overhead.
- **No more "latency vs throughput" global tuning.** CFS had a sysctl `sched_latency_ns` that traded one for the other system-wide; EEVDF makes this per-task.

**Trade-offs:**

- Slightly more CPU time spent in the scheduler itself (deadline computation and tree maintenance).
- Some fairness metrics that CFS optimised (long-window weighted fairness) may show small regressions in synthetic benchmarks.
- The rollout is incremental; some workloads will need re-tuning.

**Status (2024–2026):** EEVDF is the default scheduler from Linux 6.6 onwards. CFS code is being removed across subsequent kernels. Production deployments are still cautious — major cloud vendors have been slow to move, but this is the direction of travel.

**Interview signal:** Familiarity with EEVDF is a fresh-knowledge indicator. A candidate who knows this is a recent change and can articulate why CFS was replaced shows they track Linux kernel development.

### Q10. What is the "thundering herd" problem and how do schedulers mitigate it?

**Answer:**

**Thundering herd:** When a single resource becomes available, many waiting threads are woken simultaneously, but only one can actually make progress. The rest see that the resource is already taken, go back to sleep, and the wake-up work was wasted.

**Classic example — condition variable broadcast:**

```
pthread_cond_broadcast(&cv);  // wake all waiters
```

Ten threads wake up. Each tries to acquire the associated mutex. Only one succeeds; the others see the mutex held and immediately go back to sleep. Nine context switches wasted, plus the wake-up overhead on each thread, plus the mutex-contention bouncing of the cache line.

**Thundering herd in other contexts:**

1. **`accept()` on a listening socket** pre-2.6 Linux: multiple processes waiting on the same socket all woke on a new connection, only one got the connection.

2. **epoll on the same fd** from multiple threads/processes: same problem if level-triggered.

3. **Signal delivery** to a process group: in some designs, every process in the group gets signalled for one event.

4. **Futex wake-all** on a broadly-used synchronisation primitive.

**Scheduler mitigations:**

1. **`EPOLLEXCLUSIVE`** (Linux 4.5+): Wake only one waiter per event, not all. Solves the multi-process accept problem.

2. **`FUTEX_CMP_REQUEUE`**: For condition variables, wake only one waiter and move the rest to the mutex's wait queue. The woken thread acquires the mutex and releases it normally, handing off to the next requeued waiter one at a time.

3. **`SO_REUSEPORT`** on sockets: Load-balance incoming connections across multiple independent listeners without thundering herd.

4. **Exclusive wake-ups** in the kernel: Wait-queue entries can be marked exclusive, so only the first N are woken.

**Pattern — wake-one instead of wake-all:**

- Condition variables: signal wakes exactly one; broadcast wakes all. Most uses should use signal, not broadcast. Broadcast is only correct when the wake condition applies to multiple waiters (e.g. a batch just arrived).

- Semaphores: post increments the count; waiters wake one at a time as the count allows.

**Pattern — avoid unnecessary wake-ups entirely:**

Sometimes the better fix is to not wake anyone. For example, a work queue where items are consumed by one worker at a time can use a single-consumer pattern with batching: the producer signals only if no worker is currently processing.

**Modern example — io_uring:**

io_uring avoids thundering herd by having a single completion queue per ring, consumed by one thread at a time. If multiple threads want to consume, they use separate rings with explicit work partitioning, not a shared queue.

**Interview insight:** The thundering herd is subtle enough that many developers don't think about it until they see a profiler trace showing suspicious wake-up counts. A candidate who mentions it by name and cites specific mitigations (EPOLLEXCLUSIVE, SO_REUSEPORT, FUTEX_CMP_REQUEUE) demonstrates production-grade experience with concurrent systems.
