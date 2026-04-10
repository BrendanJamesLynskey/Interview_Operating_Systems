# OOM and Memory Reclaim — Interview Questions

**Subject:** Operating Systems
**Topic:** Page Reclaim, LRU, Swap, OOM Killer, cgroup Memory
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What happens when Linux runs low on memory? Describe the sequence of reclaim actions.

**Answer:**

Linux has a multi-stage response to memory pressure:

**Stage 1: Background reclaim (`kswapd`).**

- When free memory drops below a watermark (`low`), kswapd wakes up.
- It scans the LRU lists looking for pages to reclaim.
- It writes dirty file-backed pages back to storage, evicts clean file-backed pages from the page cache, and swaps out anonymous pages.
- Runs in the background without blocking any process.
- Goal: get free memory back above the `high` watermark.

**Stage 2: Direct reclaim (triggered by allocation pressure).**

- If a process tries to allocate memory and the free pool is too low, the allocator calls `try_to_free_pages()` inline.
- The calling process itself reclaims pages before its allocation can proceed.
- Blocks the process until enough memory is freed.
- This is visible as the process spending time in the kernel, with its allocation request taking a long time.

**Stage 3: Memory compaction.**

- When a high-order allocation (e.g., huge page, physically contiguous region) is needed, the buddy free lists for that order may be empty even if smaller orders have memory.
- Compaction moves pages to consolidate free regions into larger contiguous blocks.
- Can be proactive (khugepaged) or reactive (on allocation failure).

**Stage 4: OOM killer.**

- If reclaim cannot free enough memory (working set exceeds physical RAM + swap), the OOM killer fires.
- Scans processes, scores them by "badness", kills the highest.
- Freed pages come from the killed process's exit.

**Watermarks:**

Each memory zone has three watermarks:

- **high:** Above this, kswapd stops.
- **low:** kswapd wakes up at this level.
- **min:** Only kernel-critical allocations allowed below this.

Tunable via `/proc/sys/vm/min_free_kbytes`.

**Observable:**

- `vmstat 1`: columns `si` (swap in) and `so` (swap out) show swap activity. `free` column shows free memory. High `so` with normal `si` means reclaim is actively swapping. High `si` means something is paging back in.
- `/proc/vmstat`: detailed counters for `pgscan_kswapd`, `pgsteal_kswapd`, `pgscan_direct`, `pgsteal_direct`. Direct reclaim counters rising indicate processes are paying the cost themselves.
- `grep -i throttled /sys/fs/cgroup/*/memory.events`: per-cgroup memory pressure events.

### Q2. How does the kernel decide which pages to evict?

**Answer:**

Linux uses a **two-list LRU** approximation: `active` and `inactive` lists, one pair per memory zone and split between anon and file pages. Pages move between the lists based on access patterns.

**The lists:**

- **Inactive LRU:** Pages that haven't been touched recently. Candidates for eviction.
- **Active LRU:** Pages that have been touched recently. Promoted from inactive on repeated access. Protected from immediate eviction.

**Eviction candidate selection:**

1. Reclaim scans the tail of the inactive list.
2. For each page, check the accessed bit in its PTE.
3. If the accessed bit is set, the page was touched recently. Clear the bit and move the page back to the head of the inactive list (giving it another chance).
4. If the accessed bit is clear, the page is truly idle. Evict it.

**Promotion to active:**

- Pages on the inactive list that are referenced again get promoted to active.
- The split ensures a working-set approximation: active pages are "hot", inactive are "cold".

**File vs anon split:**

- The kernel maintains separate LRUs for file-backed and anonymous pages.
- The ratio of reclaim between them is controlled by `/proc/sys/vm/swappiness`:
  - 0 = prefer to reclaim file pages, never swap unless necessary.
  - 100 = treat file and anon equally.
  - Default 60, meaning slight preference for file pages.

**Why not true LRU?** True LRU requires maintaining a total order over pages, which is O(N) per access — unacceptable. The inactive/active approximation gives most of the benefit at O(1) per access.

**What cannot be evicted:**

- **Kernel pages** (slab, kernel text) are typically not swappable.
- **mlock'd pages:** explicitly pinned by the user with `mlock()`.
- **Dirty pages with writeback pending:** can't evict until write completes.
- **Pages shared with many processes** (high refcount): evicting costs more than the benefit.

**Workload observation:** On a steady-state server, you'll see `active_file` and `active_anon` relatively stable, while the inactive lists cycle as pages are scanned and evicted. A surge of direct reclaim usually means the working set is growing faster than kswapd can reclaim.

### Q3. What is the OOM killer, and how does it choose a victim?

**Answer:**

The **OOM (Out-Of-Memory) killer** is the Linux kernel's last-resort mechanism for freeing memory when reclaim has failed. It selects a running process to kill, recovers its memory, and lets the rest of the system continue.

**When it fires:**

1. All reclaim attempts have failed.
2. No swap available (or swap is also full).
3. A memory allocation is blocked and cannot proceed.

**How it chooses a victim — the badness score:**

Each process gets a score based on:

1. **Resident memory size (`oom_score`)**. Larger = more killable. The core idea: killing the biggest process frees the most memory per unit death.

2. **`oom_score_adj`**: Administrator override in range -1000 (immune) to +1000 (kill first). Added directly to the computed score. `-1000` marks critical processes (sshd, init) that must never be killed. `+1000` marks sacrificial processes (low-priority batch jobs).

3. **Root processes**: Slight discount, making them less likely victims than ordinary user processes.

4. **`oom_dump_tasks`**: When enabled, the kernel logs all processes and their scores before killing — useful for postmortem debugging.

**Observable:**
- `cat /proc/$PID/oom_score` — current score.
- `cat /proc/$PID/oom_score_adj` — adjustment.
- `dmesg | grep -i "Out of memory"` — kernel's OOM logs show the kill event, the chosen victim, and the memory state.

**OOM log example:**

```
[12345.678] Out of memory: Killed process 4321 (java) total-vm:2048000kB, anon-rss:1500000kB, file-rss:0kB, shmem-rss:0kB, UID:1000 pgtables:3000kB oom_score_adj:0
```

**Killing and recovery:**

- The victim receives `SIGKILL` — no cleanup, no chance to handle. It dies immediately.
- The kernel reclaims its memory (page tables, anonymous pages, cached file content that was exclusive to it).
- Allocations that were blocked unblock and proceed.
- Other processes continue unaffected.

**Interaction with overcommit:**

- If `overcommit_memory = 2` (strict), allocations can be denied up front instead of overcommitting. `malloc` returns NULL. OOM kills are rare.
- If `overcommit_memory = 0 or 1` (default), allocations succeed optimistically and the OOM killer fires when reality bites.

**Interaction with cgroups:**

- cgroup v2 has per-cgroup memory limits and a per-cgroup OOM killer.
- When a cgroup hits `memory.max`, the cgroup's OOM killer fires, killing a process *within that cgroup* — not arbitrarily across the system.
- `memory.oom.group = 1` kills the entire cgroup as a unit (useful for Kubernetes pods with many processes).

**Why the OOM killer is controversial:**

- It kills processes without warning. Critical processes can die if `oom_score_adj` isn't set.
- Choosing "biggest" isn't always right — a big long-running database is more valuable than a small transient worker.
- On NUMA systems, the accounting may not match user expectations.

**Alternatives:**

- **earlyoom** userspace daemon: kills processes before the kernel OOM fires, based on free memory thresholds. Allows more nuanced policies.
- **systemd-oomd**: systemd's OOM monitor, uses pressure-stall information (PSI) to act on impending pressure rather than actual exhaustion.
- **cgroup limits**: Set strict per-workload limits to confine OOM to bounded scopes.

---

## Intermediate

### Q4. What is Pressure Stall Information (PSI), and why is it useful?

**Answer:**

**PSI** (Pressure Stall Information, introduced in Linux 4.20) is a kernel mechanism that reports "how much time has been lost to resource contention" as a real-time metric. It works for CPU, memory, and I/O pressure.

**The problem PSI solves:**

Traditional metrics (memory usage, CPU utilisation, queue depth) tell you the state of the system but don't quantify the impact on progress. A system with 90% memory used might be fine or thrashing — the number alone doesn't say. A system with low CPU but stuck in memory reclaim looks idle but is actually stalled.

**What PSI reports:**

For each resource (`cpu`, `memory`, `io`), PSI reports two stall metrics:

- **Some:** At least one task is stalled waiting for the resource.
- **Full:** All runnable tasks are stalled, so no forward progress at all.

Each metric is exposed as averages over 10 s, 1 min, and 5 min windows (similar to load averages).

**Example output (`/proc/pressure/memory`):**

```
some avg10=0.00 avg60=0.00 avg300=0.00 total=1234
full avg10=0.00 avg60=0.00 avg300=0.00 total=567
```

All numbers near zero: no memory pressure.

Under pressure you might see:

```
some avg10=45.20 avg60=30.00 avg300=15.00 total=9000000
full avg10=10.00 avg60=5.00 avg300=1.00 total=2000000
```

- "some avg10=45.20" means 45.2% of wall-clock time in the last 10 seconds, at least one task was stalled on memory.
- "full avg10=10.00" means 10% of wall-clock time, *all* tasks were stalled — no useful work at all.

**Why this is more useful than "RAM free":**

- **Directly actionable.** "Memory is 95% used" — should I act? Maybe not, if no tasks are stalling. "Memory full stall is 10%" — definitely act.
- **Early warning.** PSI rises before the system goes into thrashing; you can shed load or scale out before OOM.
- **Container-aware.** Each cgroup has its own PSI, so you can see which containers are actually under pressure, not just which are close to their limits.

**Uses:**

1. **systemd-oomd:** Kills processes based on PSI thresholds, before the kernel OOM fires. More graceful than waiting for memory to completely exhaust.

2. **cgroup autoscaling:** Kubernetes and other orchestrators can scale up or out based on sustained PSI above a threshold.

3. **Alerting.** Monitoring systems can alert on "memory full avg60 > 5%" as a direct indicator of degraded user experience.

4. **Scheduler feedback:** EEVDF and future schedulers may use PSI to detect and respond to over-commit.

**Cgroup PSI:**

Each cgroup v2 cgroup has its own `cpu.pressure`, `memory.pressure`, and `io.pressure` files. Particularly useful in Kubernetes, where a pod's own PSI is a better signal than the node's.

**Interview insight:** PSI is a modern (post-2018) kernel feature that's becoming central to production monitoring and autoscaling. A candidate who knows about it shows they track recent Linux developments; citing it as their preferred "is the system under pressure" metric shows sophisticated infrastructure experience.

### Q5. Describe how cgroup v2 memory accounting and limits work.

**Answer:**

**cgroup v2 memory** is Linux's mechanism for grouping processes and enforcing per-group memory limits. It is the foundation of container memory management in Docker, Kubernetes, systemd.

**Hierarchy:**

cgroups form a tree. Each node has its own memory accounting and optional limits. A process is in exactly one cgroup per controller (unified in v2). Limits are inherited — a child cgroup is bounded by its parent's limits.

**Key files (in `/sys/fs/cgroup/<cgroup>/`):**

- **`memory.current`:** Current memory usage.
- **`memory.max`:** Hard limit. Exceeding triggers cgroup OOM.
- **`memory.high`:** Soft limit (throttling threshold). The cgroup is slowed down when above this, via forced reclaim in the allocating processes. Not a hard cap.
- **`memory.low`:** Protection threshold. Below this, memory is protected from reclaim by other cgroups (i.e., this cgroup gets priority).
- **`memory.min`:** Strict protection. Memory below this is never reclaimed, even if other cgroups need it. Use sparingly.
- **`memory.events`:** Counters for `low`, `high`, `max`, `oom`, `oom_kill` events.
- **`memory.stat`:** Detailed breakdown — anon, file, slab, etc.

**What memory counts:**

- Anonymous pages (heap, stack of processes in the cgroup).
- Page cache pages used by the cgroup's processes.
- Slab caches allocated on behalf of cgroup processes.
- Kernel stack memory.
- Socket buffers.
- ... roughly all memory attributable to the cgroup's activity.

**Shared accounting:** A page used by two cgroups (shared file cache) is charged to the first cgroup that accessed it. This can surprise users — a file loaded by container A and then read by container B is charged to A only. Evicting A doesn't immediately free the page because B still references it.

**Limit enforcement:**

1. **`memory.max`:** An allocation that would exceed this triggers reclaim. If reclaim cannot free enough, the cgroup OOM killer fires. The victim is chosen from within this cgroup only.

2. **`memory.high`:** When exceeded, the allocating process is throttled via forced direct reclaim — it pays the cost of freeing memory itself. Repeated violations can trigger PSI stalls.

3. **`memory.low` and `memory.min`:** Affect how much of this cgroup's memory can be reclaimed by the global reclaimer when other cgroups need memory.

**`memory.oom.group`:** If set to 1, all processes in the cgroup are killed together when the cgroup OOM fires. Essential for pods where one process dying leaves a useless remainder.

**`memory.swap.max`:** Per-cgroup swap limit. Can be set to 0 to forbid swap in a cgroup (useful for latency-sensitive workloads).

**Kubernetes usage:**

- `resources.requests.memory`: maps to `memory.min` (protection) and affects scheduling (pods don't get placed on nodes that can't honour the request).
- `resources.limits.memory`: maps to `memory.max` (hard cap) and triggers OOM if exceeded.
- The `memory.high` soft limit is not directly exposed; some recent Kubernetes versions use it via `memory.high` annotation or the QoS class.

**Common gotcha:** A container with `requests.memory = 1Gi` and `limits.memory = 2Gi` may be killed at 2Gi even though the request was met at 1Gi. The limit is the hard cap, not a recommendation.

**Interview insight:** A candidate who can explain `memory.min` vs `memory.low` vs `memory.high` vs `memory.max` demonstrates real container-layer experience. Most people learn just "use memory.max" — knowing the full palette is a senior signal.

### Q6. What is swap pressure, and why does it matter more than "am I using swap"?

**Answer:**

**Swap pressure** is the rate at which pages are being swapped in and out, not the total amount of swap in use. The difference matters because swap usage alone doesn't tell you whether the system is functioning or thrashing.

**The misconception:** "Any swap usage is bad." This is wrong. A well-tuned system can have several gigabytes of swap used without any performance impact — those are infrequently-accessed pages that have been swapped out to free RAM for the page cache. They sit on disk, never referenced, harming nothing.

**The real indicator — swap rate:**

```
vmstat 1
procs -----------memory---------- ---swap-- ...
 r  b   swpd   free   buff  cache   si   so
 0  0  2097152 500    100   20000    0    0
```

- `swpd`: 2 GB of swap in use — could be fine or could be a problem.
- `si` and `so`: **swap in** and **swap out** rates, in KB/s. Both 0 means no swap activity right now — the 2 GB in swap is quiescent.

**Problem indicator:** `si` and `so` persistently non-zero. Pages are being paged in and out regularly, meaning the system is struggling to keep the working set in RAM. This is **swap thrashing**.

**Symptoms of swap thrashing:**
- Load average high, but CPUs not busy.
- `iowait` high — processes are blocked on disk reads (paging in).
- `si` consistently > 1 MB/s.
- Individual processes appear to hang for seconds at a time.
- Overall system feels sluggish and unresponsive.

**Why PSI is more useful than swap metrics:**

PSI `memory.full` shows the fraction of time nothing can run due to memory. If it's rising, you have a problem regardless of whether swap exists or how much is in use.

**Remedies for swap thrashing:**

1. **Add physical RAM.** The real fix, when possible.
2. **Reduce memory demand.** Kill/restart big processes, reduce cache sizes.
3. **Lower `vm.swappiness`.** Makes the kernel prefer evicting file-cache pages (which can be re-read) over swapping anonymous pages (which must be read back from disk).
4. **Add more swap.** Perversely, sometimes the fix is more swap — giving the kernel more room to swap out cold pages, keeping the hot working set in RAM.
5. **Disable swap.** If swap thrashing is worse than OOM-kill, disabling swap triggers earlier kills instead of slow degradation.

**Interview insight:** A candidate who says "we had a swap problem" should be pushed for details — "how did you diagnose it?" A good answer cites `vmstat`, `si`/`so` rates, or PSI. A weak answer just says "swap was used".

---

## Advanced

### Q7. Explain how `MADV_DONTNEED` and `MADV_FREE` differ, and when each is preferred.

**Answer:**

Both hint to the kernel that pages in a range are no longer needed, but their semantics differ significantly.

**`MADV_DONTNEED`:**

- **Immediate:** The kernel frees the pages right now. The physical pages are returned to the free list.
- **Re-access:** The next read returns zeros for anonymous pages (private) or re-reads from the file for file-backed pages.
- **Memory reduction is immediate:** RSS drops by the size of the range.
- **Cost:** Page faults on subsequent access. Each re-touch allocates a new page and zeros it.

**`MADV_FREE` (Linux 4.5+):**

- **Lazy:** The kernel marks the pages as "may be freed". They stay in RAM until memory pressure or scan pressure justifies freeing.
- **Re-access:**
  - If the page has not been freed yet, you get back the *original* data (undefined but preserved).
  - If the page has been freed, subsequent read returns zeros.
  - You cannot tell which case you're in from userspace — the semantics are "either the old data or zeros, nondeterministically".
- **Memory reduction is deferred:** RSS drops only when the kernel actually reclaims. Until then, RSS is unchanged.
- **Cost:** Zero upfront. Very fast.

**Differences summarised:**

| Property | `MADV_DONTNEED` | `MADV_FREE` |
|---|---|---|
| Immediate effect | Free pages now | Mark for lazy free |
| RSS drop | Immediate | Deferred |
| Next-read content | Zero | Old data or zero |
| Cost upfront | Higher (TLB flushes, page free) | Very low (just a flag) |
| Kernel work | Synchronous | Async |

**When to use which:**

**`MADV_DONTNEED`:**

1. **Memory must be reclaimed now.** Aggressively shrinking a long-running process, returning memory under pressure.
2. **Security: wipe sensitive data.** Cryptographic keys or secrets should not linger. `MADV_DONTNEED` zeros them out immediately.
3. **Region will be re-used differently.** If the next use is "write entirely new data", starting from zeros is fine.

**`MADV_FREE`:**

1. **Allocator free.** jemalloc and modern allocators use `MADV_FREE` to mark freed regions as available for kernel reclaim without paying the upfront cost. If the allocator re-uses the region soon, the old data is still there (fast). If not, the kernel reclaims lazily.
2. **Long-running server with bursty memory use.** The allocator can release memory cheaply, and the kernel only actually reclaims under pressure — amortising the cost.
3. **Latency-sensitive code that frees memory in hot paths.** `MADV_FREE` is nearly free; `MADV_DONTNEED` can cost microseconds per call.

**Gotcha — accounting surprises:**

A process that `MADV_FREE`s 1 GB doesn't see its RSS drop. To the OS, the memory is still "used". Only under memory pressure does the kernel reclaim it, and only then does RSS go down.

This has caused confusion when developers expected "freeing memory" to lower their process's RSS — it doesn't with `MADV_FREE` until the system needs the memory. For container memory limit monitoring, this can look like a memory leak even though the allocator is correctly releasing.

**glibc behaviour:**

glibc's malloc uses `MADV_DONTNEED` to release freed regions back to the OS. jemalloc uses `MADV_FREE` (preferring lazy). You can see the difference by comparing RSS behaviour of a freeing-heavy workload under the two allocators.

### Q8. What is the kernel's "memory reclaim cliff" and why does it happen?

**Answer:**

**The memory reclaim cliff** is the phenomenon where a system performs well up to a certain memory-pressure threshold, and then suddenly collapses to near-unresponsive. The transition is sharp — not a gradual degradation.

**Why it happens:**

**1. Reclaim cost increases as reclaim yield decreases.**

As memory pressure grows, the kernel must scan more pages to find each page worth reclaiming. Pages get repeatedly scanned, promoted back to active, and rescanned. Eventually, most of the reclaim scanner's time is spent scanning pages that can't actually be freed — very low yield.

**2. Direct reclaim in allocators.**

Under pressure, every allocation triggers direct reclaim. Processes spend their CPU time scanning for pages to evict rather than doing user work. A process that was using 50% of a core is now using 50% for application work and 40% for reclaim — throughput collapses.

**3. Writeback amplification.**

Dirty pages must be written before eviction. Under memory pressure, the writeback path becomes a bottleneck — I/O is serialised and slow. Processes block waiting for writeback.

**4. Lock contention in reclaim paths.**

The LRU list locks and zone locks become hot. Under heavy reclaim, multiple CPUs contend on these locks, turning what should be parallel reclaim into serial work.

**5. OOM killer delay.**

The OOM killer only fires when reclaim has completely failed. In the meantime, the system is stuck trying and failing to reclaim. This can last minutes before the OOM killer decides "no, we truly cannot proceed". During this time, the system appears hung.

**The cliff shape:**

```
Throughput
   ^
100%|--------.
    |         \
    |          \
    |           \
    |            \
 50%|             \
    |              \\
    |               \\________
  0%|_________________|________________
    0%              ~95%    100%     Memory utilisation
```

Up to around 90–95% memory utilisation, the system performs near-normally. Between 95% and 100%, performance falls off a cliff. Beyond that, the OOM killer intervenes.

**Mitigations:**

1. **Pressure-based autoscaling.** Don't let the system reach the cliff. Use PSI to scale out at ~20% `memory.some` pressure — well before the cliff.

2. **Reclaim-aware allocators.** Memory allocators that detect reclaim pressure and back off (reducing their own memory target) can help.

3. **earlyoom / systemd-oomd.** Kill large processes *before* the cliff. Better to lose one process gracefully than thrash the whole system.

4. **Lower `memory.high` below the limit.** The `memory.high` soft limit throttles before the hard limit fires, giving graceful degradation instead of a cliff.

5. **Swap tuning.** Having some swap prevents sudden OOM, but too much extends the cliff into the thrashing region.

**Interview insight:** Production systems live in terror of the memory reclaim cliff. A candidate who knows it exists and can name techniques to avoid it (especially PSI-based autoscaling) shows real SRE experience.

### Q9. Describe how Linux handles "kswapd aggressiveness" tuning and the role of `vm.watermark_scale_factor`.

**Answer:**

kswapd's behaviour is controlled by watermarks — thresholds that trigger scanning and determine how aggressively to reclaim. The key knobs:

**Watermarks (per memory zone):**

- **`min`:** Below this level, even kernel allocations fail. The system is in severe trouble.
- **`low`:** Below this, kswapd wakes up and starts reclaiming.
- **`high`:** kswapd stops when memory rises above this level.

**Default values:**

These are computed based on zone size, approximately:
- `min` ≈ 0.1% of zone size
- `low` ≈ 0.15% of zone size  
- `high` ≈ 0.2% of zone size

For a 128 GB zone, that's roughly `min = 128 MB`, `low = 192 MB`, `high = 256 MB`. Very small margins.

**`vm.watermark_scale_factor`:** A tunable that controls the gap between `min`, `low`, and `high`. Default is 10 (meaning 0.1% of zone). Raising it widens the margins, making kswapd reclaim more aggressively and earlier.

**Why you'd raise it:**

On large-memory systems (hundreds of GB), the default watermarks are very small in absolute terms. With fast I/O (NVMe), allocation rates, and NUMA effects, the free pool can be drained faster than kswapd can refill. A burst of allocation can breach `min` before kswapd catches up, triggering direct reclaim or OOM.

Raising `watermark_scale_factor` to 100 or 200 gives kswapd more runway. The cost is slightly higher steady-state CPU for reclaim and slightly less memory available for caching.

**Observable:**

- `cat /proc/zoneinfo` shows each zone's current `min`, `low`, `high`, `free`, and reclaim counters.
- `grep pg.*reclaim /proc/vmstat` shows direct reclaim counts. If direct reclaim is rising while kswapd is idle, your watermarks are too low.

**Example production tuning:**

On a 512 GB NVMe-backed server hosting a Java application with large heap:
- Default: ~500 MB margin between `low` and `high`. Fills up in milliseconds under bursty allocation.
- Tuned: `vm.watermark_scale_factor = 200`. Gives ~10 GB margin. Avoids direct reclaim even under bursty load.

**`vm.swappiness`:**

Controls the preference between evicting file-cache pages and swapping anonymous pages.
- 0: reclaim file pages first, swap only if absolutely necessary.
- 60 (default): moderate preference for file pages.
- 100: treat file and anon equally.
- 200: prefer swapping over evicting file pages (rare).

For databases and caching workloads where the file cache is the "product" (e.g., Redis, Memcached, Cassandra), lowering swappiness (or disabling swap entirely) is common.

**`vm.vfs_cache_pressure`:**

Controls how aggressively the kernel reclaims slab caches (dentry cache, inode cache) vs file-backed page cache. Default 100. Raising it prioritises reclaiming slab caches; lowering it protects them.

On filesystems with millions of files (builds, source trees), protecting the dentry cache by lowering `vfs_cache_pressure` can yield significant speedups.

### Q10. What is `zswap` and how does it change the memory pressure behaviour?

**Answer:**

**zswap** is a Linux kernel feature that compresses pages on their way to swap, keeping the compressed versions in RAM as a cache. Before a page is actually written to disk swap, zswap compresses it and stores the compressed version in a RAM-backed pool. If the page is needed again soon, it's decompressed in-place — no disk I/O at all.

**Why it's useful:**

1. **Memory pressure smoothing:** Under pressure, the kernel would normally swap pages to disk. With zswap, it compresses first. For many workloads, compression reduces RAM use by 2–3×, pushing back the point at which actual disk swap becomes necessary.

2. **Disk-swap latency avoidance:** Disk swap is ~100 μs (NVMe) to ~10 ms (HDD). zswap decompress is ~1 μs. For working sets that are compressible and thrashy, zswap dramatically reduces latency.

3. **Graceful degradation:** Instead of cliff behaviour, the system degrades more smoothly — first using RAM normally, then using compressed RAM, then finally using disk.

**Mechanism:**

- `/sys/module/zswap/parameters/enabled` — turn on.
- `/sys/module/zswap/parameters/max_pool_percent` — fraction of RAM to devote to compressed cache (default 20%).
- `/sys/module/zswap/parameters/compressor` — which compression algorithm (lzo, zstd, lz4, etc.).
- `/sys/module/zswap/parameters/zpool` — which allocator for the compressed pool (zsmalloc is default).

**When a page is "swapped out" with zswap enabled:**

1. The kernel compresses the page.
2. Compressed data is placed in the zswap pool (still in RAM).
3. The PTE is updated as if swapped.
4. If the page is accessed later, zswap decompresses in-place.
5. If the zswap pool fills up, the oldest compressed pages are written to actual disk swap (the backing store).

**Compression ratios:**

- Typical text / heap data: 2–4× compression.
- JSON, logs, structured data: 3–5×.
- Machine learning weights (already compressed): 1.0–1.5×. Little benefit.
- Binary executables and compiled libraries: 1.5–2×.

**When zswap doesn't help:**

1. **Incompressible data** (encrypted, already-compressed). Wastes CPU with no memory benefit.
2. **No memory pressure.** zswap only kicks in when something would otherwise be swapped.
3. **Very large working sets.** If the compressed working set still doesn't fit in `max_pool_percent` of RAM, pages are written to disk anyway.

**`zram` alternative:** A related but different feature — `zram` creates a block device backed by compressed RAM. You can use this as a swap device. Simpler than zswap and doesn't require an on-disk backing store. Common on memory-constrained devices (laptops, embedded) and some cloud instances without physical swap.

**Production usage:**

- Chromium and Android use zram extensively to stretch limited RAM.
- Enterprise Linux distros ship with zswap configurable but not enabled by default.
- Hyperscalers (Google, Facebook) have reported significant wins from zswap on memory-bound workloads.

**Interview insight:** zswap/zram are modern responses to the memory-vs-storage gap. Knowing they exist and when they help shows awareness of the memory-hierarchy-wide optimisation space beyond just RAM and swap.
