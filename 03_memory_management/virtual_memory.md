# Virtual Memory — Interview Questions

**Subject:** Operating Systems
**Topic:** Paging, Demand Paging, Copy-on-Write, Shared Mappings
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is demand paging, and why is it used?

**Answer:**

**Demand paging** is the technique of bringing a page into physical memory only when the program first touches it, rather than loading the entire program at start-up.

**Flow:**

1. Program starts; only the page tables are set up. Most pages are marked "not present" — the page-table entry has the present bit clear but records the backing store (disk, swap, anonymous).
2. The program executes and eventually accesses a not-present page.
3. The MMU raises a **page fault** (exception).
4. The OS handler inspects the fault:
   - **Valid page (backed by a file or anonymous):** allocate a physical frame, read from disk if needed, update the PTE to point at the frame with valid bits, return to user code. The faulting instruction retries and succeeds.
   - **Invalid address:** signal SIGSEGV to the process.
   - **Permission violation:** signal SIGSEGV (or handle if it's a COW fault — see Q3).

**Why it is used:**

1. **Fast startup.** `exec()` can return to the program immediately after setting up page tables, not after loading gigabytes of text and data. Only pages actually used are loaded.

2. **Oversubscription.** The total address space of all processes can exceed physical memory. Pages only "exist" physically when demanded.

3. **Page sharing.** Multiple processes can map the same file or shared library. Only one physical copy of each page is needed until someone writes to it (then COW).

4. **Lazy allocation.** `malloc(1 GB)` returns almost instantly. Only pages actually touched consume RAM.

**Cost:**

- Each page fault is ~1 μs of overhead even for the "cheap" case where the page is already in RAM (minor fault). A disk-backed fault (major fault) is milliseconds.
- First access to mmap'd file regions is slower than subsequent accesses.
- Programs that touch all their memory shortly after start-up (e.g., game engines pre-loading assets) can explicitly "prefault" via `madvise(MADV_WILLNEED)` or `mlock`.

**Observable tuning:** `/proc/$PID/stat` field 10 (minflt) and 12 (majflt) show the count of minor and major faults. A sudden spike in major faults indicates swap thrashing.

### Q2. What is the difference between a "minor" and "major" page fault?

**Answer:**

- **Minor fault:** The page is already in physical RAM but the process's page table entry doesn't reference it (or references it with incorrect permissions). Handling the fault requires only updating the PTE — no disk I/O.

- **Major fault:** The page is not in RAM. Handling requires reading from disk (swap or a file-backed page). Orders of magnitude slower.

**Examples of minor faults:**

1. **First access to an anonymous page.** The kernel has promised the address is valid, but hasn't yet allocated a physical frame. On fault, allocate a zeroed frame, update PTE, return.

2. **Copy-on-write fault.** The page is shared read-only between two processes (or parent and child after fork). On write, duplicate the page and update the PTE of the writer to point at the new private copy.

3. **Shared library page.** The page is already in RAM from another process that loaded the library first. The faulting process's PTE was "not present" but after fault, it's updated to reference the shared frame.

4. **mmap'd file page already in the page cache.** The file is cached because another process read it; the current process's PTE didn't reference the cached frame.

**Examples of major faults:**

1. **First access to a mmap'd file** that is not in the page cache. The kernel must read from disk.

2. **Swap-in.** A page that was swapped out to disk due to memory pressure is faulted back in.

**Latency difference:**

- Minor fault: ~1 μs (single-threaded handler, a few kernel function calls, PTE update, TLB invalidate). On modern hardware with LTE-free page tables and the frame already in the free list, as low as 300 ns.
- Major fault: ~10 ms for a spinning disk read, ~100 μs for an NVMe SSD, ~1 ms for a typical SSD. Four to six orders of magnitude worse.

**Observable:** A process thrashing its swap shows a tiny working set but huge wall time and near-100% iowait CPU. `vmstat 1` with high `si`/`so` columns (swap in/out) confirms it. A process with many minor faults but few major faults is doing lazy allocation, which is usually normal.

### Q3. Explain copy-on-write (COW) and its typical use cases.

**Answer:**

**Copy-on-write (COW)** is an optimisation where, instead of physically copying memory at the time of a logical copy, the original is shared and marked read-only. A physical copy is made only if either party writes — the write triggers a page fault, the kernel allocates a fresh page, copies the original, updates the writer's PTE, and resumes.

**Mechanics:**

1. At logical-copy time: set both the original and the copy to point at the same physical frame, both marked read-only in the page tables.
2. When either side reads: no fault, data returned from the shared frame.
3. When either side writes: page fault (permission violation).
4. The kernel: allocate a new frame, copy the original's contents, update the writer's PTE to point at the new frame with write permission restored.
5. The writer re-executes the write instruction; it succeeds.

**Typical use cases:**

1. **`fork()`:** As discussed in `processes_and_threads.md`, fork shares all pages COW. Only pages the child or parent writes are duplicated. This is why `fork` + `exec` is cheap despite fork's conceptual "copy everything" semantics.

2. **Read-only shared libraries:** Libraries like libc are mapped into every process read-only. Because they're read-only by declaration, no COW is triggered — the same physical pages are shared across all users. COW enters only if a relocation or self-modifying code pattern writes.

3. **Snapshots and fork-based parallelism:** `fork()` is sometimes used to create a consistent snapshot of memory for backup or asynchronous checkpointing. Redis uses this for RDB persistence — fork, let the child write the snapshot while the parent keeps serving requests. COW ensures the child sees a consistent view without stopping the parent.

4. **KSM (Kernel Samepage Merging):** Linux's daemon that identifies identical pages across processes and merges them into one COW-shared page. Saves memory in VM hosts where many VMs have identical OS pages. Any write triggers unsharing.

5. **zswap and compressed memory:** Pages are compressed and shared via COW when a process requests a page that's in the compressed cache.

**Costs of COW:**

1. **Page fault on write.** Not free — each first write to a formerly-shared page is a minor fault. Code with many random writes to a freshly-forked heap suffers.

2. **Memory fragmentation.** Many small COW operations can fragment physical memory with scattered single-page allocations.

3. **Security implications.** COW pages are shared across trust boundaries (e.g., parent and child processes). A bug in COW enforcement (Dirty COW, CVE-2016-5195) allowed an unprivileged user to modify kernel-owned read-only pages — a race between fault handling and madvise() let the write take effect on the shared page before COW ran.

**Observable:** `smem` or `/proc/$PID/smaps` shows PSS (Proportional Set Size) — each process's "fair share" of shared pages. A process forked from a parent may report 100 MB private + lots of shared, but its actual memory footprint is much smaller than RSS suggests.

---

## Intermediate

### Q4. What is `mmap`, and what distinguishes shared vs private mappings?

**Answer:**

`mmap()` creates a memory mapping — a region of virtual address space backed by either a file or anonymous (zero-filled) memory.

**Key variants:**

- **File-backed shared (`MAP_SHARED`):** Changes to the mapped region are visible to other processes mapping the same file and are written back to disk (eventually).

- **File-backed private (`MAP_PRIVATE`):** The mapping starts with the file contents. Reads see the file. Writes create COW copies local to the mapping — other processes and the file itself don't see them. Useful for loading a binary as a starting point that then modifies in-memory.

- **Anonymous shared (`MAP_SHARED | MAP_ANONYMOUS`):** Zero-filled at first access, shared across `fork()`'d children (via the inheritance of shared mappings). Used for shared memory IPC.

- **Anonymous private (`MAP_PRIVATE | MAP_ANONYMOUS`):** Zero-filled pages, private to the process. This is what `malloc` and `calloc` use for large allocations under the hood (via the glibc allocator).

**Important properties:**

1. **`MAP_SHARED` on a file means your writes go to disk.** The kernel writes back dirty pages periodically and on `msync()`. This is the standard way to do "write to a file as if it were memory".

2. **`MAP_PRIVATE` on a file is COW from the file's current content.** It's how executables are typically mapped: text is PROT_READ (no COW possible; a bug tries to write and faults), data is PROT_READ|PROT_WRITE with MAP_PRIVATE so writes to global variables don't corrupt the file on disk.

3. **Shared mappings across fork:** A shared mapping is shared across the parent/child boundary. An anonymous shared mapping is a simple way to set up shared memory between parent and child without any IPC setup.

4. **Large allocations go through mmap.** Glibc's malloc uses `brk()` for small allocations and `mmap()` for large ones (typically > 128 KB). Mmap'd regions can be freed to the OS via `munmap`, while brk-allocated regions only grow.

5. **File-backed mappings use the page cache.** Reading a file through mmap is the same as reading it through `read()` in terms of cache — both go through the page cache. The difference is that mmap provides a pointer without copying, while read copies into a user buffer.

**Common patterns:**

1. **Memory-mapped databases** (LMDB, BoltDB, MDBM): the database file is mmap'd and accessed as a C struct. The OS handles paging; the database avoids buffer management.

2. **Zero-copy I/O:** mmap a file and hand the pointer to a network-send primitive. The data is DMA'd from disk to network without CPU copy.

3. **Large shared read-only data:** A cache of immutable data (machine-learning weights, lookup tables) mmap'd MAP_SHARED is visible to every process that maps it, one copy in RAM.

### Q5. What is the page cache, and how does it interact with file I/O?

**Answer:**

The **page cache** is the kernel's buffer of disk data, held in RAM at page granularity (4 KB pages by default). When an application reads a file, the kernel looks up the file offset in the page cache; if present, returns the data from the cached pages; if not, reads from disk into the cache, then returns.

**Why it exists:**

1. **Disk is slow.** A cached read is ~100 ns; a disk read is ~10 ms (spinning) or ~100 μs (NVMe). Cache hits are thousands of times faster.

2. **Temporal locality.** Files are re-read shortly after first access — executable startup, configuration files, log files.

3. **Write buffering.** Writes go to the page cache first and are flushed to disk by kernel writeback threads in the background, amortising disk latency.

**Page cache participants:**

- All `read()` / `write()` syscalls go through the page cache (unless O_DIRECT is used).
- All `mmap(MAP_SHARED)` pages come from the page cache.
- The page cache uses whatever RAM is not otherwise in use. Linux aggressively fills free RAM with page cache — it's why "free" memory appears low on a long-running system. This is working as intended.

**How writes reach disk:**

1. `write()` copies user data into the page cache and marks pages dirty. Returns immediately.
2. **Writeback:** Kernel threads (`kworker/flush-*`) periodically scan dirty pages and write them to disk. Defaults: every 30 seconds, or when dirty pages exceed a threshold.
3. **`fsync(fd)`:** Forces all dirty pages of a file to disk and blocks until storage confirms. This is the only way to guarantee data is on disk.
4. **`fdatasync(fd)`:** Like fsync but skips metadata (mtime, ctime) if they're not required for crash recovery.

**`O_DIRECT`:** Bypasses the page cache. Reads and writes go directly between the user buffer and the disk. Used by databases that manage their own buffer pool (Postgres, MySQL with direct_io, Oracle). The data never enters the page cache. Requires aligned buffers and sector-multiple sizes.

**`fadvise()` and `madvise()`:** Hints to the kernel about expected access patterns — `MADV_SEQUENTIAL` (read-ahead aggressively), `MADV_RANDOM` (disable read-ahead), `MADV_DONTNEED` (evict these pages from cache), `MADV_WILLNEED` (prefetch).

**Memory pressure interaction:** When physical memory is low, the kernel evicts page-cache pages to free RAM (clean pages can be dropped immediately; dirty pages must be written first). Processes see this as slower file reads — their data is being re-read from disk.

**Observable:** `free -h` shows "buff/cache" column. `vmstat 1` column `cache` same thing. A drop in cache size usually means eviction under memory pressure. `iotop` and `pidstat -d` show I/O rates. `cachestat` (from BCC) shows page cache hit rates per process.

### Q6. What are transparent huge pages (THP), and what are the pros and cons?

**Answer:**

**Transparent huge pages** is a Linux kernel feature that automatically uses 2 MB pages (instead of the default 4 KB) when the kernel thinks it's beneficial, without requiring the application to explicitly request them.

**Mechanism:**

1. On anonymous page allocation, the kernel tries to allocate 2 MB-aligned contiguous physical memory and install a 2 MB PTE.
2. If fragmentation prevents this, it falls back to 4 KB pages.
3. A background kernel thread (`khugepaged`) scans processes periodically, looking for ranges that could be coalesced into 2 MB pages.
4. When a process calls `munmap` or unmaps part of a 2 MB page, the kernel splits the 2 MB page back into 4 KB pages.

**Pros:**

1. **Massive TLB reach improvement.** A 64-entry TLB reaches 128 MB with 2 MB pages vs 256 KB with 4 KB pages. Programs with large working sets suddenly become TLB-hit dominated.

2. **Fewer page walks.** A 2 MB page finishes the walk one level earlier on x86-64, saving one memory access per miss.

3. **Application transparency.** No code changes, no API calls. Just works.

**Cons — the reasons you might disable THP:**

1. **Fragmentation.** Allocating a 2 MB contiguous region on a system with fragmented memory requires compaction, which triggers a kernel scan that blocks the calling thread for milliseconds. This is the infamous "THP compaction stall".

2. **Latency spikes.** Compaction stalls are notoriously inconsistent. A workload with tight latency SLOs can see 10-100 ms pauses as khugepaged kicks in.

3. **Wasted memory for sparse access.** A program that touches only a few 4 KB of a larger region still allocates the full 2 MB. On memory-constrained systems this matters.

4. **Copy-on-write splitting:** When a 2 MB page is COW'd (on fork), the kernel may split it into 4 KB pages, undoing the benefit.

5. **mprotect fragmentation:** Changing permissions on a sub-range of a 2 MB page forces splitting.

**Production recommendations:**

- **MongoDB, Redis, databases generally:** Recommend disabling or using `madvise` mode. Latency spikes are worse than the TLB benefit.
- **HPC / scientific compute:** Enable. The TLB benefit dominates.
- **Generic web servers:** `madvise` mode — use THP only when the application explicitly asks via `madvise(MADV_HUGEPAGE)`.

**Configuration:**

```bash
# Always, never, or madvise
echo madvise > /sys/kernel/mm/transparent_hugepage/enabled

# Defrag aggressiveness
echo defer > /sys/kernel/mm/transparent_hugepage/defrag
```

**Explicit alternative — `mmap(MAP_HUGETLB)`:** Requests huge pages explicitly from a pre-reserved pool (configured at boot). No fragmentation surprises because the pool is set aside at boot. Used by Redis, Postgres, JVMs tuning large heaps. Requires root or capabilities.

**Interview insight:** Knowing why THP is often disabled in latency-sensitive production is a signal of real deployment experience. "Huge pages are always good" is a naive view; the compaction stall is the real-world gotcha.

---

## Advanced

### Q7. Explain how demand paging interacts with the page table walker and the TLB.

**Answer:**

Demand paging layers on top of the page tables and TLB, creating a multi-stage path for each access:

**Access flow:**

1. **CPU issues a load/store** at virtual address V.

2. **TLB lookup:** Check if V's translation is cached.
   - **Hit:** translation returned, access proceeds to cache/memory. Done.
   - **Miss:** initiate page walk.

3. **Page walk:** The hardware walker (on x86, ARM) reads the page tables from memory, level by level. At each level:
   - If the PTE is **present and valid**, continue to the next level.
   - If the PTE is **not present**, the walker raises a **page fault exception**.

4. **Page fault handler (kernel):** Inspect the faulting address (`CR2` on x86, `FAR` on ARM) and the fault flags.
   - **Anonymous lazy page:** allocate physical frame, zero it, update PTE, TLB entry, return.
   - **File-backed not in cache:** initiate disk read, block the process until complete, update PTE, return.
   - **COW:** allocate new frame, copy original, update PTE with write permission, return.
   - **Stack growth:** extend the stack VMA, allocate page, update PTE.
   - **Invalid address or permission violation:** signal SIGSEGV.

5. **Return to user code.** The faulting instruction retries. The TLB now has the translation (or the walker will cache it on the next walk). The access succeeds.

**Interaction with the walker and TLB:**

- **Hardware walkers are transparent** to the OS in the success case. The OS is only involved when the walker finds a not-present PTE (page fault).

- **Page fault clears nothing by default.** After the fault is handled, the PTE is updated in memory but the TLB may not have the new translation yet. The faulting instruction retries, triggers another walk, and the walker picks up the new translation.

- **Speculative walks.** Modern CPUs prefetch page walks for likely-next-accesses. A speculative walk that hits an invalid PTE must not raise a fault — it is squashed silently.

- **TLB shootdowns on PTE update.** If the kernel changes a PTE (e.g., unmap or permission change), any CPU with the old translation in its TLB must invalidate it. This is a cross-CPU IPI and is expensive on large systems.

**A subtle issue — the "not-present" handling:**

Not all "not present" PTEs are the same. Linux encodes different information in the non-present PTE to distinguish:

- **Page was never mapped** → the VMA handler allocates on fault.
- **Page was swapped out** → the PTE encodes a swap slot; the fault handler reads from swap.
- **Page is file-backed and not in cache** → the PTE has bits indicating this, and the handler initiates file I/O.
- **Page was evicted but is pending writeback** → special state during the transition.

The page-fault handler must look at VMA metadata and PTE bits together to determine the right action. This is the reason the fault handler is large and complex.

### Q8. What is swap, and why do modern systems sometimes disable it entirely?

**Answer:**

**Swap** is the mechanism by which the kernel evicts pages from physical RAM to disk under memory pressure, freeing RAM for other uses. Swapped pages are tagged in their PTEs with a swap slot identifier; a subsequent access faults and reads the page back from disk.

**What gets swapped:**

- **Anonymous pages** (heap, stack, malloc'd memory) — the only writable, non-file-backed memory. To evict, the kernel must write to a swap area.
- **File-backed clean pages** don't need swap — they can be dropped and re-read from the file.
- **Dirty file-backed pages** are written back to the file first, then dropped.

**Swap areas:**

- **Swap partition** — a raw block device. Historically preferred for performance.
- **Swap file** — a regular file on a filesystem. Modern filesystems (ext4, XFS) handle this well enough that the performance difference is negligible.
- **zram / zswap** — compressed swap in RAM or a compressed cache in front of disk swap.

**Why systems disable swap:**

1. **Latency spikes.** A major page fault reading from swap costs milliseconds. On a latency-sensitive system, any swap activity destroys SLOs.

2. **Swap thrashing.** If the working set exceeds RAM, the system swaps pages out and back in rapidly, spending all CPU on page faults and disk I/O with near-zero useful work. The process feels totally unresponsive but the kernel is busy.

3. **OOM behaviour is better without swap.** With swap, the kernel tries hard to avoid OOM by swapping. The system may become unusable for minutes before OOM kills something. Without swap, the OOM killer fires quickly, killing one process and restoring the rest of the system.

4. **Containers / cloud:** The container or VM is sized with a specific RAM budget. If it needs more, it should fail fast and be rescheduled, not silently degrade via swap.

5. **SSD wear.** Swap writes erase cycles on SSDs. Heavy swap on SSD-only systems can shorten drive life.

**Modern alternatives:**

- **zswap / zram:** Compress infrequently-used pages in RAM. Avoids disk latency while giving some of the space benefits of swap. Works well for workloads with highly compressible data (mostly text, idle state).

- **cgroup v2 memory.high + memory.max:** Instead of global OOM, per-cgroup memory pressure triggers proportional reclaim and eventual OOM within the cgroup.

- **`earlyoom`** userspace daemon: watches pressure and kills processes early, before swap-thrashing kicks in.

**Kubernetes position:** Kubelet historically refused to run with swap enabled — the reasoning being that swap makes resource accounting unpredictable. Kubernetes 1.22+ adds optional swap support with caveats.

**Database position:** Oracle, Postgres, MySQL, Cassandra — all recommend disabling or minimising swap. Their own buffer pools are carefully sized to RAM; anything being pushed out to swap is a configuration bug.

**When swap is still useful:**

1. **Workstations with intermittent high memory usage.** A browser with 200 tabs + a build suddenly needing 8 GB benefits from swap compared to "out of memory, sorry".

2. **Hibernate.** Hibernation writes the entire RAM to swap and powers off. Requires swap at least the size of RAM.

3. **Emergency buffer.** A small amount of swap (1–2 GB) as an emergency brake lets the system degrade gracefully in rare over-commit situations.

### Q9. Describe "memory overcommit" in Linux and its implications.

**Answer:**

**Memory overcommit** is Linux's policy of allowing allocations that cannot be physically satisfied, on the bet that processes rarely use all the memory they request.

**The scenario:** A process calls `malloc(1 GB)`. If the system has 500 MB of RAM + 500 MB of swap, strict accounting would deny the allocation. But Linux by default grants it, betting that the process will probably only touch a few MB of that 1 GB before freeing it or exiting.

**`overcommit_memory` modes:**

1. **0 (default, heuristic):** Accept allocations up to a rough estimate of "reasonable". Large allocations (e.g., more than physical RAM + swap) are denied; smaller ones are granted freely.

2. **1 (always overcommit):** Accept any allocation regardless. Useful for scientific codes that malloc huge buffers and touch a fraction.

3. **2 (strict accounting, never overcommit):** Allocations only succeed if committed memory (including all mappings, swap, etc.) stays under `overcommit_ratio% of RAM + swap`. Safe but breaks many programs.

**Consequences of overcommit:**

1. **`malloc` almost never returns NULL.** This is one of Linux's famous quirks. C programs that carefully check for malloc failure are fooled — malloc succeeds, but using the memory later may trigger OOM.

2. **OOM killer on demand.** When memory runs out because of overcommit, the kernel can't tell the failing process "sorry, no memory". The process has already been promised the memory. Instead, the kernel kills *some* process (not necessarily the one causing the problem) to free memory.

3. **SIGKILL from out-of-nowhere.** A process that has done nothing wrong may be killed because another process filled memory.

**The OOM killer:**

When memory is exhausted, the kernel's OOM killer scans running processes and scores them by "badness" (roughly: memory use, forgiveness for kernel/root tasks, plus an administrator-configurable score). The highest-scoring process is killed via SIGKILL.

**Scoring:**

- Memory use contributes positively to the score.
- `oom_score_adj` (in `/proc/$PID/oom_score_adj`) biases the score. Administrators can protect critical processes with negative values or mark sacrificial ones with positive values.
- Root processes get a slight discount.

**Observable:**

`dmesg | grep -i oom` — kernel messages about OOM kills.
`/proc/$PID/oom_score` — current OOM score.
`/proc/$PID/oom_score_adj` — manual adjustment.

**Why overcommit is tolerable:**

Most processes over-allocate their theoretical needs. A GUI program might malloc 100 MB for a worst-case screen, but use 20 MB in practice. Fork COW is effectively overcommit — the child could write every page (doubling physical memory need), but rarely does. Java heaps, glibc arena padding, and many other patterns over-allocate virtual memory by 2–10× real use.

**Why it's still a problem:**

Production systems with strict SLOs can't tolerate unpredictable SIGKILLs. Kubernetes, Docker, and most container runtimes set `overcommit_memory=1` for simplicity, then rely on cgroup memory limits to enforce per-container budgets.

**Interview insight:** The combination of overcommit + OOM killer is a classic Linux gotcha. A candidate who knows this exists and can reason about when to disable overcommit or when to tune OOM scores shows real kernel-adjacent production experience.

### Q10. Describe how `madvise` can be used to tune memory behaviour, and give three specific examples.

**Answer:**

`madvise(addr, len, advice)` is a syscall that provides hints to the kernel about expected access patterns for a memory region. The kernel can use these hints to optimise prefetching, reclaim, and huge-page decisions.

**Three examples with real-world impact:**

**1. `MADV_SEQUENTIAL`: "I'll read this sequentially"**

Tells the kernel to aggressively read-ahead and release pages after they've been consumed. Used for:
- Log file parsing
- Large file scans (grep, copy)
- Backup software

Effect: higher throughput because prefetch keeps the pipeline full. Lower cache usage because pages are released quickly. The kernel won't bother holding onto them because you've signalled you won't re-read them.

**2. `MADV_DONTNEED`: "Discard these pages"**

Tells the kernel it can free the physical pages backing this range. Subsequent accesses will fault and get zero-filled (anonymous) or re-read from disk (file-backed).

Used for:
- Releasing memory back to the kernel when a program wants to give back memory but doesn't want to unmap the region.
- Sanitising sensitive data (e.g., clearing a cryptographic key region before use in another context). Note: `MADV_DONTNEED` on Linux drops the pages immediately, which is both faster and more secure than just overwriting with zeros.
- Large arenas that are partially used.

Subtlety: `MADV_DONTNEED` behaviour differs between Linux and BSD. On Linux, it immediately frees the pages. On BSD, it's purely advisory — a hint the kernel can ignore. Portable code that needs the free semantics should use Linux-specific code or equivalent.

**3. `MADV_HUGEPAGE`: "Please use huge pages here"**

When transparent huge pages are set to "madvise" mode, this is the opt-in. Tells the kernel that this region is a good candidate for 2 MB pages. Used for:
- Large heaps in databases, JVMs, scientific computing
- Large read-only data structures (ML weight matrices, graph databases)

Combined with `madvise(MADV_HUGEPAGE, ...)` after mmap, you can get huge-page behaviour only for regions where it helps, avoiding the system-wide compaction stalls of `always` mode.

**Other notable advices:**

- **`MADV_WILLNEED`:** Prefetch this range — the opposite of DONTNEED. Useful before touching a range of pages if you know you'll use all of them, amortising disk I/O.
- **`MADV_COLD`:** The pages are less likely to be accessed soon; the reclaimer should prefer these for eviction.
- **`MADV_FREE`:** Similar to DONTNEED but lazier — the kernel may keep the pages around and reuse them if possible. The next read after MADV_FREE may return either the old content or zeros, nondeterministically. Fast but tricky semantics.
- **`MADV_MERGEABLE`:** Mark the range as a candidate for KSM merging.

**Performance impact:**

Well-tuned `madvise` calls can improve throughput by 10–50% on I/O-heavy workloads (sequential scans, large sorted merges). They can also prevent latency spikes (by explicitly managing huge-page behaviour) or reduce memory pressure (by proactive DONTNEED).

**Observable:** Tools like `perf trace -e madvise` show what advises a program is issuing. A program making heavy use of madvise is usually carefully optimised; one that never calls it is relying on defaults (which are fine but not optimal for extreme workloads).

**Interview insight:** A candidate who can name specific `madvise` calls and explain when they apply demonstrates real performance tuning experience. "Use madvise for hints" is vague; "`MADV_DONTNEED` to sanitise key material" is specific.
