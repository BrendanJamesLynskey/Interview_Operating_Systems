# Processes and Threads — Interview Questions

**Subject:** Operating Systems
**Topic:** Process Model, Thread Model, fork/exec, Kernel vs User Threads
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is a process, and what does "address space" mean?

**Answer:**

A **process** is a unit of isolation and resource ownership maintained by the OS. It consists of:

1. **Address space** — a private virtual memory map, distinct from every other process's. A pointer in process A names a different byte than the same pointer in process B.
2. **Open file descriptors** — the process-local table mapping integers to kernel file objects.
3. **Credentials** — user ID, group ID, capabilities, namespaces.
4. **Signal handlers, signal masks, current working directory, resource limits, scheduling parameters** — a long list of per-process state.
5. **One or more threads of execution** — at least one, more if the process is multithreaded.

**Address space specifically:** A virtual memory mapping from 64-bit (or 48-bit canonical) addresses to physical pages, represented by the page table. Each region (text, data, heap, stack, mmap'd files, shared libraries) is an individual mapping. The kernel enforces isolation by loading a different page table on CR3 (x86) / TTBR (ARM) on context switch.

**Why processes exist:** Isolation. Process A cannot name, read, or modify process B's memory without explicit kernel cooperation (shared memory, file mapping, IPC). A bug in one process cannot corrupt another. A compromised process cannot attack another without further privilege escalation.

**Unix heritage:** The process abstraction as we know it (fork + exec + isolated address space + file descriptors) comes from early Unix. Linux extends it with namespaces and cgroups, which further subdivide what a process can see and use — the foundation of containers.

### Q2. What is a thread, and how does it differ from a process?

**Answer:**

A **thread** is an independently-scheduled flow of execution. Multiple threads can share a single address space — they see the same memory, the same file descriptors, the same credentials. What distinguishes them:

- **Per-thread state:** Program counter, general-purpose registers, SIMD registers, stack pointer, thread-local storage (TLS).
- **Shared state:** Everything else — heap, globals, file descriptors, signal handlers (mostly), working directory.

**Process vs thread:**

| Property | Process | Thread |
|---|---|---|
| Address space | Private | Shared within process |
| File descriptors | Private | Shared |
| Creation cost | High (fork + page-table setup) | Low (just a new stack + small kernel object) |
| Context switch cost | High (TLB flush, cache effects) | Lower (no address-space change) |
| Isolation | Strong | None — any thread can read any other's memory |
| Communication | IPC (pipes, sockets, shared mem) | Shared variables + synchronisation |

**Linux's uniform view:** Linux implements threads as processes that share a subset of state via `clone()` flags. A thread and a process differ only in which flags (`CLONE_VM`, `CLONE_FILES`, `CLONE_FS`, `CLONE_SIGHAND`) are set. From the scheduler's perspective, they are identical — both are tasks, both appear in `/proc/$PID/task/$TID`.

**When to use which:** Threads for parallelism within a single application where low-overhead communication matters. Processes for isolation, fault containment, and security boundaries. Modern practice often uses *both*: multi-process for isolation (e.g. Chromium's site-isolated processes) and multi-threaded within each process for parallelism.

### Q3. Describe how `fork()` works and what copy-on-write gives you.

**Answer:**

`fork()` creates a new process that is an almost-exact copy of the calling process. The child gets its own process ID, its own address space (a conceptual copy of the parent's), its own file descriptor table (sharing the underlying file objects), and continues execution at the return from `fork()`.

**The parent sees** the child's PID; **the child sees** 0. This is how they distinguish themselves.

**Naïve implementation:** Physically copy every page of the parent's memory into a new set of pages for the child. For a process with 2 GB of memory, this would take hundreds of milliseconds and allocate 2 GB of new RAM — unacceptable for a syscall that the shell does thousands of times per minute.

**Copy-on-write (COW) optimisation:**

1. `fork()` creates a new page table for the child, pointing at the *same* physical pages as the parent.
2. All pages are marked **read-only** in both tables.
3. Both processes continue running against the shared physical memory, reading normally.
4. When either process writes to a page, the MMU raises a page fault (the page is read-only).
5. The kernel catches the fault, allocates a fresh physical page, copies the original contents, updates the *faulting* process's page table to point at the new page (with write permission restored), and resumes the write.

**Benefits:**

- `fork()` is O(size of page tables), not O(size of memory). For a 2 GB process with 4 KB pages, the page tables are ~4 MB — still not tiny, but 500× smaller than the memory.
- Pages that neither process writes after fork (typically most of them for `fork`+`exec` usage) are never duplicated.
- Read-only data (code, constants) never triggers the fault and is shared forever.

**The common `fork`+`exec` sequence:** fork copies the page tables, exec throws them all away and replaces them with the new program's address space. With COW, almost no physical copying happens — the page tables are set up and immediately torn down. This is why Unix shells spawning thousands of processes per minute is feasible.

**Caveats:**

- **Multithreaded fork:** Only the calling thread survives the fork. The child has exactly one thread. Held mutexes in other threads become permanently locked in the child — a well-known source of hangs. POSIX provides `pthread_atfork()` to handle this, but it is notoriously hard to use correctly.
- **File descriptor sharing:** The child inherits open file descriptors, and they refer to the same kernel file objects as the parent (including file position). This is usually desired for pipes and sockets, but surprising for ordinary files.
- **No fork on some modern systems:** Windows and some RTOS do not support fork; they require `CreateProcess` or equivalent, which is effectively fused fork+exec.

---

## Intermediate

### Q4. What is the difference between kernel threads and user-level threads?

**Answer:**

- **Kernel threads (1:1 model):** Each user-visible thread is backed by a kernel scheduling entity. The kernel knows about each thread, schedules them individually, and can preempt one without affecting the others. This is what Linux `pthread_create` produces via the `clone()` syscall.

- **User-level threads (N:1 model):** A single kernel thread hosts many user-space threads. The runtime maintains a user-space scheduler that switches between them. The kernel sees only one task. Classical example: early green threads, GHC Haskell lightweight threads, Go goroutines (at the low level — goroutines are M:N, see below).

- **Hybrid (M:N model):** N user-level threads multiplexed onto M kernel threads. Runtime scheduler handles user-level switching; kernel scheduler handles kernel-thread switching. Go and Erlang use this.

**Trade-offs:**

| Property | 1:1 | N:1 | M:N |
|---|---|---|---|
| Creation cost | High (syscall, kernel allocation) | Very low (user-space only) | Low for goroutines |
| Context switch | Syscall, kernel involvement | User-space, very fast | User-space when possible |
| Scalability | Limited by kernel task size | Can create millions | Best of both |
| Preemption | Kernel timer | Cooperative or timer-based | Runtime-managed |
| Blocking syscall | Other threads unaffected | Blocks the whole process | Runtime schedules around it |
| Runtime complexity | Simple | Simple | Complex |

**Why Linux pthreads are 1:1:** Historically, Linux had an M:N implementation (`LinuxThreads`), but it had problems with signal handling and scheduler fairness. The NPTL (Native POSIX Threading Library) moved to 1:1 around 2003, and Linux has stayed there ever since. Modern kernels handle tens of thousands of threads efficiently enough that 1:1 is acceptable for most workloads.

**Why Go uses M:N (goroutines):** To enable massive concurrency — millions of goroutines in a single process is routine. Each goroutine starts with a tiny stack (2 KB, growable) and lives entirely in user space. A Go runtime scheduler multiplexes them onto a pool of kernel threads, blocking a kernel thread only when necessary (I/O, system calls). The result is orders of magnitude more concurrent tasks than 1:1 allows.

### Q5. How does a context switch work, and what is its cost?

**Answer:**

A **context switch** replaces the currently-running task on a CPU with a different task. It happens on:

- A voluntary yield (`sched_yield()`, `futex_wait`).
- A blocking syscall (read from a socket with no data, etc.).
- A time-slice expiration (periodic scheduler tick).
- A higher-priority task becoming runnable (preemption).

**What happens mechanically:**

1. **Save caller's state:** Push general-purpose registers to the stack (or into the task struct). Save SIMD registers if they are dirty. Save the PC.

2. **Enter the kernel:** If not already in kernel mode (trap or interrupt), transition. This itself saves some state.

3. **Choose the next task:** The scheduler runs its policy — CFS on Linux, something else on other OSes — to pick the next runnable task.

4. **Restore next task's state:**
   - Load its page table into CR3/TTBR.
   - On x86, this causes a TLB flush unless PCID (ASID) is used.
   - Restore general-purpose registers from its kernel stack / task struct.
   - Restore SIMD if needed (often deferred until the first SIMD use after switch).

5. **Return to user mode:** Resume the next task at its saved PC.

**Cost breakdown:**

- **Direct cost (the above mechanical work):** ~1–2 microseconds on modern hardware, dominated by page-table loading and register save/restore.
- **TLB pollution:** Without ASIDs, the TLB is effectively empty after switch — the first several hundred memory accesses incur TLB misses. With ASIDs/PCID, this is avoided.
- **Cache pollution:** The new task's working set is cold in the caches. The first several thousand memory accesses miss L1, then L2, then L3. The effective cost of a context switch for a cache-dense workload is often in the tens to hundreds of microseconds of "slow startup".
- **Branch predictor pollution:** The BPT and BTB are trained on the previous task's code. The new task starts with worse branch prediction.

**Total real cost:** For a fully memory-resident task switched for a few milliseconds, the direct switch plus cold-cache resumption can cost 10–50 microseconds of lost work.

**Implications:**

- **Context switching too often is expensive.** A scheduler running at 10 kHz does ~10 k switches/sec/core, spending ~1% of CPU on switch overhead — tolerable. At 100 kHz, 10% — not tolerable.
- **Pinning tasks to cores** (CPU affinity) avoids cross-core cache pollution and is common in performance-sensitive code.
- **Avoiding unnecessary wake-ups** (e.g., batching I/O events) directly reduces context switches and improves throughput.

### Q6. What is a futex, and why is it the modern foundation of user-space synchronisation on Linux?

**Answer:**

**futex** = **F**ast **U**ser-space mute**X**. It is a kernel primitive that provides a "sleep until this 32-bit memory location changes" operation, enabling efficient blocking synchronisation without a syscall in the uncontended case.

**The core idea:** Most lock acquisitions are uncontended — the lock is free, one CAS later the thread owns it, and no kernel involvement is needed. Kernel-involved blocking is necessary only when a thread actually has to wait. Futex splits the fast path (user-space only) from the slow path (kernel blocking) cleanly.

**futex syscalls:**

- `FUTEX_WAIT(addr, expected)`: If `*addr == expected`, block the calling thread on a kernel wait queue keyed by `addr`. If not, return immediately. The comparison is atomic with the queueing.
- `FUTEX_WAKE(addr, n)`: Wake up to `n` threads waiting on `addr`.

**A spin-then-block mutex:**

```c
void mutex_lock(atomic_int *m) {
    if (atomic_compare_exchange_strong(m, &(int){0}, 1)) return;  // fast path
    do {
        int old = atomic_exchange(m, 2);  // mark as contended
        if (old == 0) return;             // won the race
        syscall(SYS_futex, m, FUTEX_WAIT, 2, NULL);  // sleep
    } while (atomic_exchange(m, 2) != 0);
}

void mutex_unlock(atomic_int *m) {
    if (atomic_exchange(m, 0) == 2) {
        syscall(SYS_futex, m, FUTEX_WAKE, 1);  // wake one waiter
    }
}
```

**Three states:** 0 = unlocked, 1 = locked-uncontended, 2 = locked-with-waiters. The third state lets `unlock` skip the wake syscall when there are no waiters, which is the common case.

**Why this is important:**

1. **Zero syscalls in the uncontended case.** A tight lock/unlock loop that is never contended runs entirely in user space — a few atomic ops per acquisition.

2. **The kernel never has to track waiters until they exist.** A locked futex with no contention has no kernel state at all. Contrast with a System V semaphore, which has kernel state from creation.

3. **Flexibility.** Any user-space synchronisation primitive (mutex, read-write lock, semaphore, condition variable, barrier) can be built on futex. glibc's pthread implementation is futex-based, as is std::mutex in C++ and java.util.concurrent.

4. **Scalability.** Kernel wait queues can be sharded by address hash, avoiding a single contended kernel data structure.

**Variations:**
- `FUTEX_WAIT_BITSET` / `FUTEX_WAKE_BITSET`: Wake only threads whose bitset matches.
- `FUTEX_CMP_REQUEUE`: Move waiters from one futex to another (used for condition variables to avoid thundering herd).
- `FUTEX_LOCK_PI` / `FUTEX_UNLOCK_PI`: Priority-inheriting locks for real-time use cases.
- **Private futex** (`FUTEX_PRIVATE_FLAG`): Skips the cross-process hash lookup, cheaper for single-process synchronisation.

**What Linux did before futex:** System V IPC semaphores — kernel objects from creation, syscall per operation, expensive. The transition to futex (2003) was a major performance improvement for multithreaded user-space code and is one of the reasons Linux pthreads are fast.

---

## Advanced

### Q7. Describe how Completely Fair Scheduler (CFS) works in Linux.

**Answer:**

**CFS** (the default Linux scheduler as of 2.6.23, still current as of 2024 though being replaced by EEVDF in 6.6+) is a **virtual time** scheduler that aims to give every runnable task its fair share of CPU proportional to its weight (priority).

**Core idea:** Each task has a **vruntime** field measuring "virtual time run". The scheduler always picks the task with the smallest vruntime from the runqueue. As a task runs, its vruntime advances — scaled by its weight, so lower-priority tasks see vruntime advance faster (making them less attractive).

**Data structure:** A red-black tree keyed by vruntime per-CPU. The leftmost node is the task with the smallest vruntime, which is always the next one to run.

**Fairness mechanism:**

1. Every runnable task is inserted into the tree.
2. At each scheduler tick, the current task's vruntime is updated: `vruntime += delta_time * NICE_0_LOAD / task->weight`.
3. If the current task's vruntime exceeds the leftmost task's vruntime by more than a small threshold, a preemption is triggered.
4. On preemption or yield, the current task is re-inserted into the tree with its updated vruntime, and the new leftmost is selected.

**What "fair" means:** Over a long window, each task gets `(its weight / sum of all weights) * total CPU time`. A task with twice the weight gets twice the CPU.

**Weighting from nice:** Linux nice values (-20 to +19) map to weights via a table. Nice 0 = weight 1024. Nice -1 = ~1277. Nice -20 = 88761 (about 87× more CPU). Each nice step is about 10% CPU change.

**Minimum granularity (`sched_min_granularity_ns`):** The minimum amount of CPU time a task runs before it can be preempted — prevents excessive switching when many tasks are runnable. Default ~0.75 ms.

**Target latency (`sched_latency_ns`):** The period over which CFS tries to give every runnable task at least one slice. Default ~6 ms. If there are N runnable tasks, each runs for approximately `sched_latency_ns / N`, clamped to at least `sched_min_granularity_ns`.

**Sleep credit:** A task that has been sleeping is treated as if its vruntime advanced to (close to) the current minimum, giving it priority to run immediately on wake-up. Without this, a sleeper would have an "old" vruntime and monopolise the CPU to catch up, starving others.

**Load balancing:** CFS keeps a per-CPU runqueue. A separate load-balancer periodically migrates tasks between CPUs to balance load, taking NUMA topology into account.

**Strengths:** Fair by construction, works well for a mix of CPU-bound and interactive tasks, no explicit "interactivity detection" heuristics (which earlier schedulers needed).

**Weaknesses:**
- Latency guarantees are loose; not suitable for hard real-time.
- Fairness over long windows can hurt bursty workloads that need immediate response.
- The minimum granularity creates quantisation; in pathological cases, a task can wait several ms for its slice.
- Load balancing on large NUMA systems can be slow to react.

**EEVDF (Earliest Eligible Virtual Deadline First):** Replacing CFS in Linux 6.6+. Adds a notion of "eligible time" and "deadline" per task, providing tighter latency bounds while retaining CFS-like fairness. The transition is gradual but represents the first major Linux scheduler change in ~15 years.

### Q8. What is priority inversion, and how does priority inheritance fix it?

**Answer:**

**Priority inversion** is a scheduling pathology where a low-priority task indirectly blocks a high-priority task via a shared lock, even though a medium-priority task (that does not touch the lock) is runnable between them.

**Classic scenario (Mars Pathfinder, 1997):**

- **High-priority task (H):** Needs to run often; blocks briefly on mutex M.
- **Medium-priority task (M):** Runs for long periods, does not touch the mutex.
- **Low-priority task (L):** Currently holds the mutex.

Sequence of events:

1. L acquires M.
2. H wakes up, pre-empts L.
3. H tries to acquire M, blocks (L still holds it).
4. The scheduler looks for the next runnable task. L is runnable, M is runnable. M is higher priority than L, so M runs.
5. M runs for an extended period. L is starved. L cannot release M.
6. H is stuck waiting indefinitely on a lock held by L, because M keeps preventing L from running.

**The inversion:** H is effectively blocked by M (lower priority than H, which should never preempt H). The mutex is the indirect mechanism.

**Priority inheritance (PI):** When H blocks on a lock held by L, the kernel temporarily elevates L's priority to H's. Now L runs in place of M, finishes its critical section, releases the lock, and its priority drops back. H then acquires the lock and runs.

**Implementation:**

- The kernel maintains a list of waiters per lock, ordered by priority.
- On lock acquisition, if the holder's priority is lower than the top waiter's, boost the holder.
- On release, recalculate the holder's effective priority: the max of its base priority and the highest waiter on any other lock it still holds.
- Propagate: if the boosted task is itself blocked on another lock, the holder of *that* lock must also be boosted (chain).

**Where priority inheritance is implemented:**

- **POSIX pthreads:** `pthread_mutexattr_setprotocol(&attr, PTHREAD_PRIO_INHERIT)`.
- **Linux futex:** `FUTEX_LOCK_PI` / `FUTEX_UNLOCK_PI`. The kernel integrates with the PI scheduler class.
- **RT_PREEMPT Linux:** All kernel mutexes become PI-enabled.
- **VxWorks, QNX, and most RTOS:** PI is standard.

**Cost:** PI has measurable overhead — priority calculation on every acquire, chain propagation in rare cases. In non-real-time systems, the cost may exceed the benefit. Linux PI futexes exist but are not the default.

**Alternative: priority ceiling.** Each lock is given a priority ceiling — the maximum priority of any task that might acquire it. When any task acquires the lock, it is immediately boosted to the ceiling. Simpler than PI, avoids chain propagation, but requires static knowledge of which tasks use which locks.

**Why Mars Pathfinder is famous:** The 1997 Pathfinder mission kept resetting in orbit due to this exact bug. Engineers diagnosed it remotely, confirmed the priority inversion, and pushed a software update (enabling PI on the affected VxWorks mutex). It is the canonical case study for why priority inheritance matters.

### Q9. Describe how Linux namespaces enable container isolation, and what namespaces are NOT.

**Answer:**

**Linux namespaces** partition kernel resources so that processes in different namespaces see different sets. They are the foundation of containers (Docker, Podman, LXC, Kubernetes).

**Types of namespaces (as of Linux 6.x):**

1. **PID namespace:** Process IDs are local to the namespace. A PID 1 in a container sees itself as the init process; the host sees it as some other PID. Nested PID namespaces are supported.

2. **Mount (mnt) namespace:** Each namespace has its own filesystem mount tree. A container can mount its own root filesystem, unmount host filesystems, and see a completely different /etc, /bin, /home than the host.

3. **Network (net) namespace:** Separate network devices, routing tables, iptables rules, sockets. A container has its own `lo`, its own virtual Ethernet, its own routes.

4. **UTS namespace:** Hostname and NIS domain name.

5. **IPC namespace:** System V IPC objects (message queues, semaphores, shared memory) and POSIX message queues are per-namespace.

6. **User namespace:** UIDs and GIDs are mapped. Root (UID 0) in a user namespace can be mapped to an unprivileged UID on the host, giving "rootless" containers.

7. **Cgroup namespace:** The process sees a namespace-local view of its cgroup hierarchy.

8. **Time namespace (Linux 5.6+):** Boot time and monotonic clock offsets.

**How containers use these:** A container runtime (containerd, CRI-O) creates a new process via `clone()` with all the desired namespace-creation flags (`CLONE_NEWPID | CLONE_NEWNS | CLONE_NEWNET | ...`), sets up the filesystem root (`pivot_root`), configures the network (veth pair, bridge), drops capabilities, and `exec`s the container's entrypoint. The result is an isolated process tree that shares only the kernel with the host.

**What namespaces are NOT:**

1. **Not a security boundary against the kernel.** A kernel bug exploited from inside a container affects the host. Namespaces isolate resources visible via the kernel; they don't protect the kernel itself.

2. **Not a resource limit.** Namespaces control *visibility*, not *amount*. A container can see only its own /proc, but by default can consume all CPU, memory, and I/O. Resource limits come from **cgroups**, a separate mechanism.

3. **Not a complete virtualisation.** Processes share one kernel. Syscalls go to the same kernel code. A container running kernel-dependent software (like some database backends) is still running on the host kernel's version — a 5.15 host cannot support a container that needs 6.0 features.

4. **Not portable across OSes.** Docker Desktop on macOS and Windows runs a hidden Linux VM with real Linux namespaces. "Docker for Windows" native container mode uses Windows's separate container primitives, which are broadly similar but not Linux namespaces.

**Combined with cgroups:** Cgroups limit CPU time, memory, I/O bandwidth, etc. A container is thus "a process in a set of namespaces, subject to a set of cgroup limits, with selected capabilities, possibly with a seccomp filter." Modern Kubernetes pods are orchestrated collections of these.

**Interview insight:** A candidate who can distinguish namespaces (isolation), cgroups (limits), capabilities (privilege), and seccomp (syscall filtering) understands how containers actually work. "Docker = namespaces" is a common oversimplification that misses most of the picture.

### Q10. Why is `select()` slow for many file descriptors, and what modern alternatives solve the problem?

**Answer:**

`select()` is the classic POSIX way to wait on multiple file descriptors for readiness. Its problems:

1. **Linear scan.** `select()` takes a fixed-size bitmap (typically 1024 fds on Linux) and the kernel walks all of them on every call, checking each for readiness. Complexity is O(N) where N is the number of fds you are interested in — not the number that are ready.

2. **Bitmap copying.** The bitmap is passed in from user space on every call and the result copied back. For 1024 fds, that's 128 bytes each way per call. With thousands of calls per second, the copy cost is measurable.

3. **Stateless.** The kernel does not remember what you are interested in between calls. Every call re-registers all fds.

4. **Fixed limit.** `FD_SETSIZE` is 1024 on most systems. Handling more than 1024 fds requires painful workarounds.

**`poll()` improvements:** Similar API with an array of `struct pollfd` instead of a bitmap. Removes the 1024 limit, allows arbitrary sizes, but still O(N) per call.

**The fundamental problem:** For a server with N connections where only M are active in any given interval (N >> M), scanning all N on every wait is wasted work proportional to the idle fd count.

**epoll (Linux, 2002):**

- `epoll_create()` creates a kernel epoll object.
- `epoll_ctl()` registers, modifies, or removes fds from the epoll set — the kernel remembers the set across calls.
- `epoll_wait()` returns only the ready events, not all registered fds.
- Complexity is O(M) per call — proportional to active events, not total fds.

**Why this scales:** A server with 10,000 idle connections and 10 active pays O(10) per poll, not O(10000). This enabled the "C10K" era of event-driven servers (nginx, haproxy, node.js).

**kqueue (BSD, macOS):** Similar concept, different API. Richer event model (timers, signals, fs watches all via one interface). Preceded epoll by a few years.

**io_uring (Linux, 2019):**

- Truly asynchronous I/O interface, not just readiness. You submit an operation (read, write, connect, accept) and the kernel performs it, posting a completion when done.
- Uses two shared ring buffers between user and kernel — submission queue (SQ) and completion queue (CQ) — mapped into user space.
- Zero syscalls for submission and completion in the fastest mode (`IORING_SETUP_SQPOLL`): a kernel thread polls the SQ and submits operations as they appear.
- Supports hundreds of operation types including network I/O, file I/O, fsync, and even complex primitives like `linked ops`.
- Cuts syscall overhead to near zero for I/O-heavy workloads.

**Modern design choice:**

- **Low concurrency (<1000 fds):** epoll or poll is fine.
- **High concurrency (>10000 fds):** epoll is essential.
- **Ultra-high I/O rate (database, proxy, storage engine):** io_uring, often with kernel-bypass options like XDP for networking or SPDK for NVMe.

**Interview signal:** A candidate who knows the progression from select → poll → epoll → io_uring understands why the Linux I/O story has evolved and can reason about which tool matches which workload. "I just use select" is a red flag for senior systems work.
