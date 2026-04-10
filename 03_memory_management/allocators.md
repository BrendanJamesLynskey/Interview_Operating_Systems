# Memory Allocators — Interview Questions

**Subject:** Operating Systems
**Topic:** Buddy, Slab, SLUB, Malloc, Fragmentation
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. Why does the kernel have a separate page allocator from userspace malloc?

**Answer:**

The kernel's page allocator and userspace malloc operate at different levels and solve different problems:

**Kernel page allocator (buddy allocator):**
- Allocates at **page granularity** (4 KB on x86) or multiples of pages (2 KB, 8 KB, 16 KB, ..., up to MAX_ORDER, typically 4 MB or 16 MB).
- Deals with physical memory.
- Must handle NUMA (allocate on the node where the caller wants it), zones (DMA, normal, high), and physical contiguity requirements (some allocations need contiguous physical memory for DMA).
- Allocations and frees are infrequent but large. The allocator is relatively slow but deals with big chunks.

**Userspace malloc:**
- Allocates at **byte granularity**, from a few bytes up to many megabytes.
- Operates within virtual address space handed out by `mmap` or `brk`.
- Must minimise fragmentation across millions of small allocations.
- Optimised for tight inner loops — must be fast on the common case.

**Kernel slab/slub allocators** bridge the gap — they allocate frequently-used kernel objects (inodes, task_structs, skbs) from caches built on top of the page allocator. They give the kernel efficient fine-grained allocation without exposing malloc's general-purpose complexity.

**Why not use one allocator for everything?** Different layers have incompatible constraints: the page allocator can't be fast enough for million-ops-per-second malloc workloads; malloc can't handle physical memory or DMA constraints. Separation of concerns wins.

### Q2. Describe the buddy allocator and its main advantages.

**Answer:**

The **buddy allocator** (used by Linux for physical page allocation) splits memory into blocks of sizes that are powers of two. An allocation request is rounded up to the nearest power of two, and a block of that size is found or created by splitting a larger block.

**Data structure:** For each order (power of two from 0 = 1 page to MAX_ORDER), a free-list of blocks of that size. In Linux: `free_area[MAX_ORDER]`, one per order, with optional splits by migratetype.

**Allocation:**

1. Requested size → smallest power of two that fits (`order`).
2. If the free list for that order has a block, take it. Done.
3. Otherwise, look at the next larger order.
4. Split the larger block into two halves of the requested order. One half goes into the free list for that order; the other is returned.
5. Recursive: if the larger order is empty, split from even larger, etc.

**Free:**

1. When a block is freed, check if its "buddy" (the block it was split from — identified by XORing the block's starting PFN with the order's size) is also free.
2. If the buddy is free, merge them into a block of the next higher order.
3. Continue merging recursively until a buddy is not free or MAX_ORDER is reached.

**Why "buddy"?** Each block has a unique buddy — the other half of the larger block it was split from. Merging two buddies gives the larger block back.

**Advantages:**

1. **Fast.** Allocation is O(log MAX_ORDER) in the worst case, typically O(1). Merging is O(log MAX_ORDER).

2. **Low external fragmentation.** Splitting and merging are orderly; "holes" are always power-of-two sized and aligned, so they can combine.

3. **Simple metadata.** A single bit per block (or per pair) is enough to track buddy status.

4. **Supports large contiguous allocations.** Because blocks can grow by merging, the allocator can provide very large contiguous regions when needed (for huge pages, DMA).

**Disadvantages:**

1. **Internal fragmentation.** A request for 5 KB is rounded up to 8 KB — 3 KB wasted. For wildly-varying sizes this is acceptable; for billions of tiny allocations it would be a disaster, which is why malloc uses different algorithms.

2. **Merging is serial.** Freeing a small block next to already-free neighbours can trigger a chain of merges, taking longer than an O(1) allocation.

3. **Anti-fragmentation with migratetypes.** Modern Linux classifies pages as movable/unmovable/reclaimable and keeps them in separate buddy lists. Mixing would spray unmovable pages throughout the memory, making large contiguous allocations impossible.

### Q3. What is the slab allocator (and SLUB), and why is it layered on top of the buddy allocator?

**Answer:**

The **slab allocator** is a Linux kernel allocator specialised for frequently-allocated fixed-size kernel objects. It maintains caches, one per object type (e.g., `inode_cache`, `task_struct_cache`, `skbuff_head_cache`), each providing fast O(1) alloc and free for objects of that size.

**Why layer on top of buddy:** Calling the buddy allocator for every `alloc_task_struct()` would be slow (O(log order) at least, plus locking) and wasteful (a task_struct is ~6 KB, much less than a page, so allocating a full page per task_struct would waste memory).

**Slab structure:**

- Each cache manages a pool of **slabs** — chunks of memory (typically one or a few pages) each holding many objects of the same size.
- A slab is either full (no free objects), partial (some free), or empty (all free).
- Fast path allocation: take from a partial slab, O(1).
- If no partial slab exists, allocate a new page (or pages) from the buddy allocator and carve it into objects.

**SLUB (Unified slab allocator):** The current default Linux slab implementation, simpler than the original SLAB (which had a complex "magazines" design). SLUB's main ideas:

1. **Per-CPU allocation cache.** Each CPU has a currently-active slab. Fast path allocations go there with no locking. When the active slab is full or empty, it's swapped with a new one from the shared partial list.

2. **Per-node partial lists.** NUMA-aware: freed objects return to the slab's NUMA node, keeping locality.

3. **Freelist embedded in free objects.** A free object stores a pointer to the next free object in its own memory. No side table needed. Alloc/free just manipulates this pointer.

4. **Slab merging.** SLUB combines caches with identical size and alignment requirements to reduce waste. Effective in practice.

**Performance:**

- SLUB fast-path allocation: ~10 ns, same order as malloc.
- Much less fragmentation than a general-purpose allocator because each slab holds identically-sized objects.
- Per-CPU design avoids cross-core contention on hot object types.

**Alternative allocators:**

- **SLOB:** Simple list of blocks. Used on very small embedded systems where footprint matters more than speed.
- **SLAB (legacy):** The original. Removed in Linux 6.8+ after SLUB proved superior.

**User-visible effect:** `/proc/slabinfo` shows per-cache statistics. A growing, unbounded cache is a sign of a kernel memory leak (often a refcounting bug).

---

## Intermediate

### Q4. How does glibc malloc work at a high level?

**Answer:**

**glibc malloc (ptmalloc2)** is the default Linux C library allocator, descended from Doug Lea's dlmalloc. It is designed for general-purpose, multi-threaded allocation.

**Key concepts:**

**1. Chunks:** Every allocation is a chunk with a header. The header holds the size and flags (including a "previous chunk is free" bit for coalescing). User data starts after the header.

**2. Arenas:** Separate allocation pools. Thread-safe. The main arena uses `brk()` to extend the heap; auxiliary arenas use `mmap()`. Threads are assigned to arenas dynamically to reduce contention.

**3. Bins:** Free chunks are organised into bins by size:
   - **Fast bins:** Small chunks (16–64 bytes), singly-linked, no coalescing. LIFO for cache locality.
   - **Small bins:** Chunks 16–512 bytes, doubly-linked, exact size match.
   - **Large bins:** Bigger than 512 bytes, doubly-linked, sorted by size.
   - **Unsorted bin:** Temporary holding area for recently-freed large chunks.

**4. tcache (thread cache, glibc 2.26+):** Per-thread LIFO cache for small chunks. No locking, very fast. Holds up to 7 chunks of each of ~64 size classes.

**Allocation flow:**

1. Check tcache for the requested size. If hit, return.
2. Check fast bin. If hit, return.
3. Check small bin (exact match).
4. Scan unsorted bin, moving chunks to correct bins and taking the first fit.
5. Large bin scan for best fit.
6. If all else fails, extend the heap via `brk()` (main arena) or allocate a new mmap region (large allocations).

**Free flow:**

1. If small enough, add to tcache.
2. If in fast range, add to fast bin.
3. Otherwise, coalesce with neighbours if free, then add to unsorted bin.
4. Very large chunks (mmap-allocated) are `munmap`'d immediately back to the kernel.

**Strengths:**
- Fast common case with tcache.
- Reasonable fragmentation on typical workloads.
- Thread-safe with low contention.

**Weaknesses:**
- Fragmentation can grow on long-running processes with mixed allocation patterns.
- The `brk()`-based heap can only shrink if the top of the heap is free — small "orphan" chunks at the top prevent release.
- Security: malloc metadata is in-band (in the heap), making heap overflow attacks possible (though many mitigations have been added over the years).

**When to consider alternatives:**
- **jemalloc** (Facebook, FreeBSD default): better arena design, lower fragmentation under heavy multi-threaded load.
- **tcmalloc** (Google): very fast per-thread cache, used in Google's C++ code and chromium.
- **mimalloc** (Microsoft): small, fast, uses free-list sharding and thread-free-lists.

For server workloads, `LD_PRELOAD`ing jemalloc or tcmalloc often yields 10–30% throughput improvement with no code changes.

### Q5. What is memory fragmentation, and how do external and internal fragmentation differ?

**Answer:**

**Internal fragmentation:** Unused space *inside* an allocated block. Caused by rounding allocation sizes up to the allocator's granularity (power-of-two chunks, fixed slab sizes, etc.). Can't be reused by anything else.

**External fragmentation:** Unused space *between* allocated blocks. The total free space is enough to satisfy a request, but no single contiguous region is large enough.

**Example:**

Suppose the heap looks like:

```
[used 100][free 50][used 200][free 50][used 100]
```

Total free: 100 bytes. A request for 75 bytes cannot be satisfied even though there's enough total free space — neither 50-byte gap is big enough. This is external fragmentation.

A request for 30 bytes rounded up to a 64-byte chunk has 34 bytes of internal fragmentation — allocated but unused.

**Fragmentation causes:**

1. **Mixed allocation sizes.** Alternating large and small allocations leave awkward gaps.
2. **Long-lived allocations among short-lived ones.** A long-lived allocation pins its region, preventing the heap from shrinking or coalescing around it.
3. **Pathological free order.** Freeing in reverse allocation order allows clean coalescing; random free order doesn't.
4. **Lack of compaction.** C/C++ allocators don't move allocations (pointers would become invalid). Java and Go garbage collectors can compact.

**Mitigations:**

1. **Size-segregated allocators.** Each size class has its own pool — no mixing. Slab allocator, jemalloc arenas.
2. **Buddy allocator coalescing.** Keeps free regions as large as possible by merging buddies on free.
3. **Mmap for large allocations.** Large chunks are in their own mapping and can be fully returned to the OS on free.
4. **Compacting garbage collectors.** Java and Go can move objects, eliminating fragmentation entirely at the cost of stop-the-world pauses (or concurrent copy algorithms).
5. **Bounded lifetimes.** Arena allocators free an entire region at once; fragmentation within the arena doesn't matter if the whole thing is dumped.

**Measuring fragmentation:** A gap between "memory in use by the program" and "memory the allocator is holding" indicates fragmentation. `glibc malloc_stats()` prints internal state. `jemalloc stats.active vs stats.mapped` shows it directly.

**Long-running server problem:** A server that runs for months gradually accumulates fragmentation, and its RSS grows even as its logical memory use stays constant. This is often "solved" by periodic restarts, or by switching to jemalloc which handles this better than default glibc.

### Q6. What is an arena allocator, and when is it preferred?

**Answer:**

An **arena allocator** (also called a region allocator or pool allocator) is a very simple allocator that allocates by incrementing a pointer, and frees by resetting the entire region at once.

**Implementation:**

```c
struct arena { char *base; char *next; size_t size; };

void* arena_alloc(arena *a, size_t sz) {
    if (a->next + sz > a->base + a->size) return NULL;
    void *p = a->next;
    a->next += (sz + 7) & ~7;  // align
    return p;
}

void arena_reset(arena *a) { a->next = a->base; }
```

That's the whole allocator — a few instructions per alloc, a single store per reset.

**When it shines:**

1. **Short-lived task with many allocations.** A compilation unit, a request-response cycle in a server, a single parse of a data structure — all allocate many small things but free them at a single moment.

2. **No fragmentation concerns.** Because the arena is reset all at once, allocation order and patterns don't matter. No need for coalescing or size classes.

3. **Extreme speed.** Allocation is ~2 instructions. Reset is ~1 instruction. No malloc or free calls in the inner loop.

4. **Bounded peak memory.** The arena has a fixed (or slowly growing) size; there's no unbounded fragmentation to worry about.

**Real-world examples:**

- **Nginx request-scoped pool:** Each HTTP request has a pool. All allocations during request processing go into it. At request end, the pool is freed — no individual frees needed.

- **LLVM and Clang:** Heavy use of arena allocators for AST nodes and intermediate representations. Parsing a file allocates thousands of objects; compilation ends, the arena is freed.

- **Database query execution:** Per-query arena holds all intermediate tuples and operators. Query done, arena gone.

- **Apache HTTP Server:** Similar per-request pool pattern.

**When it's a bad fit:**

1. **Long-lived or mixed-lifetime allocations.** If some allocations must outlive the arena, you need a different strategy (move them out, use a different arena, fall back to malloc).

2. **Unknown peak size.** If you can't bound how much memory the arena will consume, you need a growable version (chain arenas, or reserve with mmap and commit on demand).

3. **Shared ownership.** Multiple consumers of an allocation with different lifetimes don't fit the arena model.

**Arena + malloc hybrid:** Use an arena for the "main" case and fall back to malloc for the rare long-lived or out-of-arena allocation. Keeps the fast path fast while handling edge cases.

**Interview insight:** Arena allocators are a great example of how "simpler allocator beats general-purpose allocator for the right workload". A candidate who can identify a request-scoped workload and suggest an arena over per-allocation malloc shows they understand when general tools are the wrong tools.

---

## Advanced

### Q7. Describe how jemalloc reduces lock contention on multi-threaded allocations.

**Answer:**

**jemalloc** uses a combination of techniques to make multi-threaded allocation near-lock-free:

**1. Per-thread arenas:**

jemalloc creates multiple arenas (typically 4× the number of CPUs). Each thread is assigned to one arena using a hash of its thread ID. An arena's data structures (chunk lists, bin heads, etc.) are only touched by one thread at a time under normal conditions, so the locks are uncontested.

**2. Thread-local cache (tcache):**

Each thread holds a small cache of recently-freed objects in each size class. On allocation, first check tcache — a plain array access with no synchronisation. On free, push to tcache. Only when the cache fills up or empties does the thread fall back to the arena (which requires a lock).

This is the same idea as glibc's tcache (which was in fact inspired by jemalloc's design).

**3. Extent-based chunking:**

jemalloc manages memory in large extents (typically 2 MB or 4 MB), each owned by a specific arena. Within an extent, the arena manages small and large allocations. Extents are allocated from the OS on demand and can be returned on reset or long idle.

**4. Size-class segregation:**

jemalloc has 90+ size classes. Allocations are rounded up to the nearest size class and served from a slab dedicated to that class. This eliminates many forms of fragmentation that a general allocator would suffer.

**5. Deferred coalescing:**

Instead of coalescing adjacent free blocks on every free (expensive, creates contention), jemalloc can defer coalescing and do it in batches when needed — trading some fragmentation for throughput.

**Observed performance:**

- Single-threaded: jemalloc is ~1–5% faster than glibc malloc on most workloads. Not a dramatic win.
- Multi-threaded: jemalloc scales much better. On 16–32 core systems with allocation-heavy workloads, 2–10× throughput improvement over glibc is common.
- Memory footprint: jemalloc usually uses 5–20% less memory than glibc in long-running processes because of better fragmentation behaviour.

**Configuration:**

- `MALLOC_CONF` environment variable controls runtime behaviour.
- `stats.print` gives detailed internal statistics.
- `prof_leak` enables leak profiling, similar to gperftools.

**When jemalloc dominates:**

- Long-running servers with many threads (databases, web servers).
- C++ or Rust code with heavy allocation patterns.
- Workloads with periodic "bursty" allocation that glibc handles poorly.

**When it doesn't help:**

- Single-threaded programs.
- Programs that already use arena allocators or custom pools.
- Short-lived programs (the startup cost of initialising jemalloc's metadata is non-trivial).

**LD_PRELOAD trick:** You can swap the allocator on an existing binary without recompiling:

```bash
LD_PRELOAD=/usr/lib/libjemalloc.so ./myserver
```

This replaces malloc/free/calloc/realloc with jemalloc's versions. A surprising number of production wins come from this one command.

### Q8. What is the "malloc trim" problem, and why doesn't a long-running process always release memory to the OS?

**Answer:**

**The problem:** A long-running process that allocates and frees memory does not necessarily return the freed memory to the operating system. Its RSS stays high even though most of it is "free" from the program's perspective. The OS thinks the process still needs the memory.

**Why:**

**1. `brk()`-extended heap:**

Traditional malloc uses `brk()` to grow the heap. `brk()` moves the "program break" — the top of the heap — upward. To give memory back to the OS, the program must lower the break. But the break can only be lowered if the very top of the heap is free. If even one small allocation sits at the top of the heap (and it's long-lived), the entire heap below it stays allocated.

```
[lots of freed data][one long-lived block][top of heap]
```

The heap cannot shrink below the long-lived block, even though 99% of it is freed.

**2. Fragmentation:**

Even with no long-lived block at the top, fragmentation within the heap means many small gaps that individually cannot be returned. glibc malloc will only attempt `malloc_trim` (lowering the break) when the top contiguous free region exceeds a threshold.

**3. mmap'd chunks are better:**

Large allocations (> 128 KB by default in glibc) are served via `mmap()` instead of the heap. When freed, they can be immediately `munmap`'d back to the OS. This is why programs with mostly large allocations behave much better than those with many small ones.

**4. Arena allocators hold onto memory:**

jemalloc and tcmalloc retain memory in their per-thread and per-arena caches. They will release to the OS if pressure is detected, but typically they hold onto their current working set.

**The "RSS never drops" observation:** A program's RSS is the max of what its allocator is holding. Even if the program freed half its memory, the allocator may still be holding it. From the OS, it looks like the program is using everything it ever has.

**Workarounds:**

1. **`malloc_trim(0)`:** Explicitly asks glibc malloc to return as much as possible to the OS. Works but only for the top of the brk heap.

2. **`mallopt(M_MMAP_THRESHOLD, size)`:** Lower the mmap threshold so smaller allocations use mmap (immediately returnable on free). Trade-off: more mmap/munmap overhead.

3. **jemalloc's `background_thread` + `muzzy_decay_ms`:** Background thread proactively madvises freed regions as unused, allowing the kernel to reclaim the physical pages even if the virtual mapping remains.

4. **Periodic restarts:** Brute force. Kill and restart the process periodically to reset.

5. **Use a purpose-built arena allocator:** Arena reset is guaranteed to release. If you can structure your code around bounded-lifetime allocations, this sidesteps the problem entirely.

**Observable:** `pmap $PID` or `/proc/$PID/smaps` shows the process's memory segments. A heap segment much larger than the process's actual usage indicates malloc is holding onto memory.

**Docker / Kubernetes implication:** Container memory limits are based on RSS. A container whose malloc is hoarding will hit its memory limit and be OOM-killed even though most of its memory is logically free. This is one of the most common bewildering production issues.

### Q9. What is "slab poisoning" and why is it a debugging / security feature?

**Answer:**

**Slab poisoning** is a technique where freed slab objects are filled with a recognisable pattern (e.g., `0x6B 0x6B 0x6B ...` = `kkk...`) instead of left as-is. Any subsequent use of the freed object is likely to hit the pattern and fail noisily, instead of silently using stale data.

**Debugging value:**

1. **Use-after-free detection.** If code accidentally references an object after freeing it, the bytes read back are the poison pattern. `0x6B6B6B6B` dereferenced as a pointer is an invalid address (not a valid kernel or userspace region), causing an immediate fault. Random junk in released memory might happen to be a valid pointer, causing the bug to manifest much later and far away.

2. **Double-free detection.** If the code frees an already-freed object, the slab allocator notices the pattern is intact (as it would be for a freed object). It can flag the double-free explicitly.

3. **Uninitialised-read detection.** If code reads from a just-allocated object without initialising, the content is the poison. Any pointer dereferenced is invalid. Any integer used as an index is likely to be out-of-range.

**Linux kernel usage:**

- `SLUB_DEBUG=P` (or `slub_debug=P` on the kernel command line) enables poisoning.
- Adds "redzones" — extra bytes around each object marked with a different pattern. Writing off the end of an object corrupts the redzone, detected at next alloc/free.
- `slub_debug=FZPU` enables multiple options: free, zeroing, poison, user tracking.

**Security value:**

1. **Heap spray hardening.** An attacker exploiting a use-after-free often relies on the freed memory containing controlled data. Poisoning overwrites this, making exploitation harder.

2. **Information leak mitigation.** Freed memory might contain secrets (crypto keys, credentials). Poisoning zeros them out even if the explicit "wipe" logic is missed.

3. **CVE mitigation.** Several Linux CVEs involved dangling pointers to freed slab objects; poisoning would have been caught them or blocked the exploit path.

**Costs:**

- Extra work on each alloc (write the pattern) and free (verify the pattern is intact).
- ~5–10% slowdown on allocation-heavy benchmarks.
- Not used in production by default — only for debugging.

**Userspace equivalent:**

- glibc's `MALLOC_CHECK_`, `MALLOC_PERTURB_`, and related environment variables enable similar behaviour.
- Electric Fence (efence) uses guard pages to catch buffer overruns.
- AddressSanitizer (ASan) adds full redzones and shadow memory for fine-grained detection.

**Interview insight:** Poisoning is a simple, elegant example of "make bugs loud". It turns silent data corruption into obvious crashes. A candidate who knows the technique and its costs shows security-minded systems thinking.

### Q10. Explain "compaction" in the context of memory allocators and why most C/C++ allocators do not support it.

**Answer:**

**Compaction** is the process of moving allocated objects to eliminate fragmentation, packing live objects into contiguous memory and freeing the holes between them.

**Example:**

Before:
```
[used A][free][used B][free][used C][free]
```

After compaction:
```
[used A][used B][used C][free free free]
```

All fragmentation is eliminated, and a single large free region is available for future allocations.

**Why C/C++ allocators don't compact:**

**1. Pointer invalidation.** Moving an allocation changes its address. Any code that holds a pointer to the moved object now has a dangling or wrong pointer. In C/C++, pointers are ubiquitous and there's no language-level mechanism to update them all. Compaction would silently corrupt the program.

**2. No object metadata.** The allocator doesn't know which bytes are pointers — it just sees raw memory. Even if it wanted to update pointers, it couldn't find them.

**3. Precise identification of pointers is impossible in C.** An integer might be a pointer, or might not. The conservative garbage collector (Boehm GC) treats any potential pointer as a real pointer — but this means it can't safely move objects because some "pointers" might actually be unrelated integers.

**4. Backward compatibility.** Any existing C/C++ code that stores pointers in data structures would break. The language contract requires that pointers remain valid until the object is freed.

**Languages that do compact:**

**Java (generational GC):**
- Knows what's a pointer (via GC type information).
- Generational copy collection: young-generation objects are copied from "eden" to "survivor" spaces periodically, leaving eden empty.
- Full GC can compact the old generation.
- Updating all references is part of the GC's job — it walks the heap and relocates pointers.

**Go:**
- Tri-colour mark-and-sweep with compaction in some versions (the "copying" collector).
- Modern Go (1.5+) uses concurrent mark-and-sweep without compaction, accepting some fragmentation.

**Erlang:**
- Per-process heaps (small, bounded) that can be GC'd and compacted cheaply.

**.NET CLR:**
- Generational compacting GC similar to Java.

**C# unsafe pointers:** When you use `unsafe` code or `fixed` blocks, the GC is told "don't move these objects while the block is active" — pinning. Heavy pinning degrades GC performance because it creates fragmentation.

**Why compaction matters:**

- **Fragmentation-free long-running programs.** Java servers with compacting GC run for months without fragmentation accumulating.
- **Fast allocation.** After compaction, allocation is just a pointer bump — no free-list search. JVMs commonly achieve allocation speeds faster than glibc malloc.
- **Spatial locality.** Compacted objects are packed together, improving cache behaviour for code that iterates over recently-allocated objects.

**Cost:**

- **Pause time.** Classical stop-the-world compaction can pause the program for seconds on a large heap. Modern GCs (Shenandoah, ZGC) compact concurrently with minimal pauses.
- **Throughput hit.** Compacting GCs can spend 10–30% of total CPU on garbage collection in allocation-heavy workloads.
- **Pointer updating cost.** Every pointer to a moved object must be rewritten. For large live heaps, this is significant work.

**Interview insight:** The inability to compact is a fundamental limitation of C/C++ memory management, and it's the root cause of long-running process memory growth. A candidate who understands why no amount of malloc cleverness can fully solve fragmentation, and links this to why GC'd languages can handle long-running workloads differently, shows deep systems reasoning.
