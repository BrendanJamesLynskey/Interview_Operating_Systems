# Block I/O and I/O Schedulers — Interview Questions

**Subject:** Operating Systems
**Topic:** Block Layer, I/O Schedulers, Multi-Queue, NVMe
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. Describe the Linux block I/O stack from syscall to device.

**Answer:**

A `write()` or `read()` to a file on a disk-backed filesystem travels through many layers:

1. **VFS (Virtual Filesystem):** The syscall is dispatched to the filesystem's `file_operations` handler (e.g., `ext4_file_write`).

2. **Filesystem:** ext4 / xfs / btrfs writes into the page cache and queues writeback for later. Reads are served from the page cache if possible.

3. **Page cache:** Reads hit here if the data is cached. Writes dirty pages here; kernel writeback threads flush them later.

4. **Writeback thread (kworker):** For dirty pages past their expiration or memory pressure, the writeback thread constructs bio structures and submits them to the block layer.

5. **Block layer (`blk-mq`):** Converts filesystem-level bios into requests on per-CPU software queues. A multi-queue architecture where each CPU can submit without contention.

6. **I/O scheduler:** Decides the order requests are delivered to the driver. (More in the next questions.) May merge adjacent requests.

7. **Device driver:** SCSI, NVMe, SATA, virtio — translates requests into hardware commands.

8. **Hardware:** The actual disk or SSD performs the operation, possibly with its own internal reordering.

9. **Completion path:** Interrupt or polled completion reports back up the stack, pages are marked clean, any waiter (sync I/O, fsync) is woken.

**Key data structures:**

- **`struct bio`:** A single block I/O request — a contiguous extent of data on the device plus a set of pages in memory to read into or write from.
- **`struct request`:** A scheduled block layer request, which may aggregate multiple bios.
- **`struct request_queue`:** Per-device queue holding pending and in-flight requests.

**Asymmetry between reads and writes:**

- Reads are typically synchronous — an application calls `read()` and waits.
- Writes are typically asynchronous — `write()` returns immediately, the data sits in the page cache until the writeback thread flushes.

The asymmetry affects I/O scheduler design — reads have tight latency requirements, writes can be batched.

### Q2. What was the purpose of the old I/O schedulers (CFQ, deadline, noop) and why were they replaced?

**Answer:**

**CFQ (Completely Fair Queuing):**

- Maintained per-process (or per-cgroup) queues of requests.
- Round-robin across queues with time slices.
- Good fairness across competing workloads — one greedy process couldn't starve another.
- Default for spinning disks for many years.

**Deadline:**

- Two queues: reads (deadline = 500 ms) and writes (deadline = 5 s).
- Schedules the request whose deadline is nearest.
- Starvation-free for reads; writes are batched.
- Better than CFQ for throughput-sensitive workloads.

**Noop:**

- FIFO ordering, no scheduling, just passes requests to the driver.
- Appropriate for devices that do their own scheduling (enterprise SAN, some SSDs).

**Why they were replaced:**

1. **Single-queue bottleneck.** All three schedulers used a single request queue per device with a single lock. On multi-core systems with fast SSDs, this lock became the throughput bottleneck — the hardware could handle millions of IOPS, but the software layer topped out at 500k.

2. **NVMe changed the game.** NVMe devices natively support multiple queues (up to 64k per device), matched to CPU cores. A single-queue scheduler defeated this parallelism.

3. **SSDs don't benefit from the old optimisations.** CFQ and deadline were designed around reducing seek time on spinning disks. On SSDs, there's no seek cost, and their per-request reordering work was pure overhead.

**Replacement: blk-mq (multi-queue block layer, merged Linux 3.13, default 5.0+).**

- Per-CPU software queues for submission.
- Hardware dispatch queues matched to device queues.
- Minimal locking.
- Multi-queue-aware schedulers: `mq-deadline`, `bfq`, `kyber`, `none`.

**Modern default:**

- NVMe SSDs: `none` (no scheduling, let the device sort it out).
- SATA SSDs: `mq-deadline` or `none`.
- Spinning disks: `bfq` (Budget Fair Queuing — successor to CFQ with multi-queue support).

### Q3. What is a `bio`, and why is it split into multiple layers?

**Answer:**

A **`bio`** (block I/O) is the Linux kernel's fundamental unit of block I/O. It represents:

1. **What device** (`bi_bdev`).
2. **Where on the device** (`bi_iter.bi_sector`, `bi_iter.bi_size`).
3. **Read or write** (`bi_opf`).
4. **Which pages in memory** are the source or destination (`bi_io_vec` — an array of `(page, offset, length)` entries).
5. **Completion callback** (`bi_end_io`).

**Why split into layers:**

The block layer separates the **filesystem's view** (logical blocks of a file, arbitrary sizes) from the **device's view** (contiguous sectors, hardware-specific sizes and alignments). A single fs-level write might require splitting into multiple bios:

- **Crossing boundaries:** If the extent spans a stripe boundary in an MD RAID, it must be split per-stripe.
- **Size limits:** Devices have a maximum transfer size. A 4 MB write may need to be split into four 1 MB bios.
- **Scatter-gather limits:** The hardware has a maximum number of scatter-gather entries per request.
- **Alignment:** Some devices need aligned transfers; the block layer aligns and pads.

Conversely, multiple bios may be **merged** when they're adjacent on the device — the block layer combines them into a single request to the driver, reducing per-request overhead.

**bio chaining:** A bio can "chain" to another, forming a linked list of operations that complete together. Used for split transfers where the filesystem wants a single completion for the whole logical operation.

**Interaction with cgroups:** Each bio carries its originating cgroup's information, enabling per-cgroup I/O accounting and throttling (`blkio` / `io` cgroup controllers).

**User-visible effect:** A filesystem `write()` of 8 MB can become dozens of bios, each scheduled and dispatched independently. `iostat -x` shows requests per second and the merge rate — high merge rates indicate sequential I/O patterns that the block layer successfully combines.

---

## Intermediate

### Q4. Explain `blk-mq` — the multi-queue block layer.

**Answer:**

**blk-mq** (multi-queue block layer) replaces the original single-queue block layer (called "legacy" or "rq" layer). It solves the scaling problem where a single queue lock limited IOPS on fast storage.

**Architecture:**

1. **Software queues (one per CPU):** When a request is submitted (from a process or writeback thread), it goes into the current CPU's software queue. No cross-CPU contention.

2. **Hardware queues (one per device queue):** Maps software queues to the device's hardware queues. For NVMe, typically one hardware queue per CPU.

3. **Dispatch:** Requests move from software queues to hardware queues for actual submission to the device. This is where I/O scheduling happens (if any).

**Benefits:**

1. **No global lock on submission.** Each CPU submits to its own software queue without contending with others.

2. **Throughput scales linearly** with CPU count up to the device's IOPS limit. A typical modern NVMe can sustain 1–2 million IOPS; blk-mq can actually deliver this, whereas the old single-queue layer topped out at ~500k.

3. **Native NVMe support.** NVMe was the driving force behind blk-mq. Each NVMe hardware queue pairs with one CPU, and dispatch is essentially zero-overhead.

4. **Lower latency.** Without lock contention and cache line bouncing, the per-request overhead drops from microseconds to hundreds of nanoseconds.

**Multi-queue-aware schedulers:**

- **`none`:** FIFO, no reordering. Used for fast SSDs that don't benefit from scheduling.
- **`mq-deadline`:** Successor to the single-queue deadline scheduler. Deadlines for reads and writes, with merging. Per-queue operation.
- **`kyber`:** Latency-focused. Limits the depth of in-flight requests to maintain tail latency.
- **`bfq`:** Budget Fair Queueing — the spiritual successor to CFQ. Per-cgroup fairness with multi-queue support. Higher overhead but better latency for interactive workloads.

**Choosing a scheduler:**

```bash
cat /sys/block/nvme0n1/queue/scheduler
# [none] mq-deadline kyber bfq

# Switch to bfq (for spinning disk or desktop interactivity):
echo bfq > /sys/block/nvme0n1/queue/scheduler
```

**When to switch away from `none`:**

- You need per-cgroup fairness (`bfq` or `mq-deadline`).
- You want to prioritise reads during heavy write loads.
- Spinning disk (almost always `bfq` or `mq-deadline`).
- Mixed interactive / batch workloads on shared storage.

**When `none` is right:**

- Modern NVMe with its own internal scheduling.
- Database workloads where the DB has its own scheduling logic and wants to own request ordering.
- Pure sequential write workloads (backup, logging) that don't need reordering.

### Q5. How does NVMe differ from SATA, and why does it matter for the I/O stack?

**Answer:**

**SATA (Serial ATA):**

- Command set: ATA (read/write sectors, etc.).
- Single command queue per device, up to 32 entries deep.
- Typical throughput: 550 MB/s (SATA III).
- Typical latency: 50–100 μs for a random read on a good SSD.
- Protocol overhead: AHCI host controller + ATA command set.

**NVMe (Non-Volatile Memory Express):**

- Command set: NVMe, designed specifically for solid-state storage.
- Multiple command queues — up to 64k pairs (submission + completion), each up to 64k deep.
- Typical throughput: 3–7 GB/s (PCIe Gen3/4) or 14 GB/s (Gen5).
- Typical latency: 10–20 μs for a random read.
- Protocol overhead: Minimal. Commands are written to memory-mapped queues, the device processes them.

**Why NVMe is architecturally better:**

1. **Parallelism matches CPU topology.** One queue pair per CPU core means zero cross-CPU contention on submission. SATA's 32-deep single queue is a bottleneck for any multi-core workload.

2. **Lower per-command overhead.** NVMe commands are simpler (no ATA legacy), dispatched via memory-mapped I/O rather than legacy register writes.

3. **Rich feature set.** Atomic writes, namespaces, zones (for ZNS), flexible data protection — features that SATA could not natively express.

4. **PCIe-native.** Directly attached to the CPU's PCIe lanes, avoiding the SATA controller as an intermediary.

**I/O stack implications:**

- **blk-mq is essential.** With one queue pair per CPU, the block layer must be multi-queue to exploit NVMe. Pre-blk-mq kernels couldn't saturate modern NVMe devices.

- **I/O scheduler overhead matters.** At 1M+ IOPS, every microsecond of scheduler logic costs hundreds of operations per second of throughput. This is why `none` is the default for NVMe.

- **Interrupt handling is a bottleneck.** At high IOPS, the interrupt rate from the device can overwhelm the CPU handling them. Solutions: polling instead of interrupts (kernel `IORING_SETUP_IOPOLL`), multi-queue interrupt steering (MSIX with one IRQ per CPU), or kernel-bypass (SPDK).

**SPDK (Storage Performance Development Kit):** A userspace library that maps NVMe queues directly into a process's memory and does all I/O from userspace, bypassing the kernel entirely. Achieves latency around 3–5 μs and IOPS matching the hardware limit. Used in hyperscale storage applications where even the kernel overhead is too high.

**Interview insight:** A candidate who can articulate why NVMe exists (parallelism), what blk-mq was built for (matching that parallelism), and when to consider kernel-bypass (highest-performance use cases) shows they understand the modern storage stack beyond "just use SSDs".

### Q6. What is a "zero-copy" I/O operation, and how does `sendfile` achieve it?

**Answer:**

**Zero-copy** refers to I/O operations that avoid copying data through the CPU when moving between storage, memory, and network. The data transfers via DMA directly between the source device buffer and the destination device buffer, never touching the user-space address space.

**Classic (non-zero-copy) file-to-socket transfer:**

```c
read(file_fd, buf, size);    // disk → kernel buffer → user buf (copy)
send(socket_fd, buf, size);  // user buf → kernel buffer → NIC (copy)
```

Each step crosses the kernel/user boundary and copies the data. For a 1 GB transfer:
- Disk → kernel page cache: DMA.
- Kernel → user buffer: 1 GB copy.
- User → kernel socket buffer: 1 GB copy.
- Kernel → NIC: DMA.

Two full memory copies per byte, totally unnecessary — the data is just being forwarded.

**`sendfile(out_fd, in_fd, offset, count)`:**

The kernel transfers data from `in_fd` to `out_fd` without touching userspace. Typical flow:

1. Look up pages from `in_fd`'s page cache (or fault them in if cold).
2. Pipe them directly to `out_fd`'s send path.
3. No user buffer involved.

With modern kernels, `sendfile` can eliminate both memory copies — the data is DMA'd from disk to page cache, then DMA'd from page cache to NIC. Zero CPU copies. The CPU only manages pointers and metadata.

**`splice()` and `vmsplice()`:**

More general primitives that move data between pipes and file descriptors without copying. `splice` can connect any two file descriptors via an intermediate pipe buffer.

**`mmap` + `write`:**

Another zero-copy-ish pattern: mmap the file, then write the mmap region to the socket. The mmap mapping is directly backed by the page cache, so writing from it uses those pages directly. Not zero-copy if the write path itself copies, but avoids the first copy.

**Benefits:**

- **CPU reduction:** For 10 Gbps network streaming, a single CPU saves billions of cycles per second on copies.
- **Cache efficiency:** Data that's streamed but not processed doesn't pollute the L1/L2 caches.
- **Bandwidth:** Approaches wire speed on modern networks because memory bandwidth is not the bottleneck.

**Limitations:**

1. **Data must pass through unchanged.** If you need to inspect or transform the data (compression, encryption), zero-copy doesn't help — you must touch the data.

2. **TLS and HTTPS break zero-copy.** Encrypting a payload requires reading and transforming it. Modern TLS acceleration via kernel TLS (kTLS) reclaims some of the benefit by offloading encryption to hardware.

3. **Not all syscalls are zero-copy-friendly.** Some server stacks require copies for bookkeeping.

**Real-world use:**

- **nginx `sendfile on`:** Default for static file serving. Contributes to nginx's throughput advantage over Apache.
- **Kafka:** Uses `sendfile` for delivering log segments to consumers. One of the tricks that lets Kafka hit millions of messages per second per broker.
- **Netflix OpenConnect:** Tunes FreeBSD for zero-copy-heavy video streaming, saturating 100 Gbps per box.

**Interview insight:** A candidate who knows `sendfile` exists and can name nginx or Kafka as canonical users shows they've thought about I/O performance at the production layer.

---

## Advanced

### Q7. Describe io_uring and what problems it solves that epoll cannot.

**Answer:**

**io_uring** is a Linux asynchronous I/O interface (merged Linux 5.1, 2019) based on two shared memory ring buffers between the application and the kernel.

**Motivation — limits of existing async I/O:**

1. **`aio_*` (POSIX AIO):** On Linux, `aio_read` / `aio_write` for files is essentially broken. The kernel `aio` interface only works with `O_DIRECT` and has many limitations. Network aio is even worse.

2. **`epoll`:** Readiness-based, not completion-based. You ask "is this fd readable?" and when epoll says yes, you call `read()`. This is a good fit for sockets but poor for files, which are always "ready" (they don't block in the same way sockets do). epoll for files mostly degenerates to synchronous reads.

3. **Syscall overhead:** Each epoll wait + read is two syscalls. For high-rate workloads (millions of ops/sec), this overhead dominates.

**io_uring's model:**

- Two ring buffers mapped into user space:
  - **SQ (Submission Queue):** Application writes operations here.
  - **CQ (Completion Queue):** Kernel writes completions here.
- Operations are full async requests: "read N bytes from fd X at offset O into buffer B". The kernel completes them independently of any syscall.

**Main modes:**

1. **Default:** Application writes to SQ, calls `io_uring_enter()` to signal the kernel. Kernel processes the batch, writes completions, returns. Fewer syscalls than the alternative — one per batch of ops.

2. **`IORING_SETUP_SQPOLL`:** A kernel thread polls the SQ. Application adds operations to SQ without any syscall. Zero syscalls for submission. Kernel thread consumes CPU but the application pays nothing.

3. **`IORING_SETUP_IOPOLL`:** For NVMe devices, the kernel polls for completions rather than using interrupts. Reduces interrupt overhead at the cost of CPU cycles spent polling.

**Operations supported:**

io_uring supports an enormous and growing set of operations:
- File I/O: read, write, readv, writev, fsync, openat, close.
- Network: accept, connect, send, recv, sendmsg, recvmsg.
- Timers: timeout, timeout_remove.
- Meta: splice, linkat, unlinkat, statx.
- Advanced: linked operations (one op's completion triggers the next), buffer selection, fixed files (pre-registered for lower overhead), and more.

**Performance:**

- Small random reads: ~5–10× the IOPS of the best epoll/aio code.
- Syscalls per second: near-zero in polling mode.
- Latency: consistent 3–5 μs per op even at high load, whereas epoll/aio can spike much higher under contention.

**Problems solved vs epoll:**

1. **Files.** epoll doesn't meaningfully support files; io_uring does. A server that reads files can now be fully async.

2. **Batching.** io_uring submits many operations in a single entry into the kernel. epoll's "many syscalls per event" approach has much more overhead.

3. **Completion-based.** io_uring returns results; you don't have to re-call `read()` after being notified. Lower overhead and less code.

4. **Asymmetric performance between networking and disk.** epoll is great for networking, bad for disk. io_uring is uniformly fast.

**Security concerns:**

io_uring's attack surface has been significant. Multiple CVEs in its first years (use-after-frees, race conditions in linked operations). Some distros (Google's GKE, for example) have policies disabling it for untrusted workloads. The code has matured substantially since then.

**Real-world use:**

- **Scylla / Seastar:** DB backends using io_uring for lock-free async I/O.
- **QEMU:** Guest disk I/O via io_uring for better performance.
- **nginx / envoy / proxy servers:** experimental support; broader adoption expected.
- **libaio compatibility layer:** Many codebases get io_uring for free via libaio's io_uring backend.

**Interview insight:** A candidate who understands that io_uring is completion-based async I/O, can explain why epoll doesn't work for files, and knows about the security history shows they track Linux kernel developments beyond textbook material.

### Q8. How does the elevator algorithm work on a spinning disk, and why is it unnecessary on SSDs?

**Answer:**

**The elevator algorithm (SCAN):** Orders disk requests by sector number, sweeping the head across the disk in one direction and then the other, like an elevator servicing floors. Minimises seek time by avoiding random head movements.

**Original Linux implementation:**

- Incoming requests were inserted into a single sorted queue by sector.
- The scheduler swept through sectors in order, dispatching requests.
- When the end was reached, it reversed direction (or wrapped around — "C-SCAN" variant).
- Reads had priority over writes because reads block the application.

**Why seeking matters on HDDs:**

A 7200 RPM HDD has about 8.3 ms average rotational latency plus 4–10 ms average seek time. Total random-read latency: ~15 ms. If the disk head is already near the target sector, the access can be nearly instantaneous. The elevator algorithm exploits this by sorting requests so the head doesn't bounce around.

**Workload impact:**

- **Before elevator:** Random access = 60 IOPS.
- **After elevator on sequential workload:** 10,000+ IOPS (near sequential throughput).
- **After elevator on random workload:** Still random, ~60 IOPS, but at least requests don't backtrack.

**Why it's unnecessary on SSDs:**

1. **No mechanical head.** SSDs have no moving parts. Access to sector A takes the same time as access to sector B regardless of distance. Sorting by sector has no benefit.

2. **Internal parallelism.** Modern SSDs have many parallel NAND channels. Accessing different sectors in parallel is *faster* than ordered sequential access (which might serialise to one channel).

3. **Write amplification and wear levelling.** SSDs internally remap logical sectors to physical locations. The "sector number" the host sees has no relationship to the physical placement. The elevator's sort order is essentially meaningless.

4. **Per-request overhead is the bottleneck.** On a fast SSD, scheduler logic cost (insertion, lookup, sorting) exceeds the physical access cost. A scheduler that tries to do more work actually slows things down.

**Modern schedulers for SSDs:**

- **`none`:** Best for NVMe. Submit in order of arrival.
- **`mq-deadline`:** Still provides read/write deadline semantics (prevents writer starvation) but doesn't try to sort.
- **`kyber`:** Limits queue depth to maintain latency under contention.
- **`bfq`:** Per-cgroup fairness, useful even on SSDs for shared multi-tenant workloads.

**The tuning rule:**

- HDD: use `bfq` or `mq-deadline`. Elevator-like behaviour is built in.
- SATA SSD: `mq-deadline` or `none`.
- NVMe SSD: `none`.

**Interview insight:** A candidate who can explain *why* elevator scheduling became obsolete on SSDs shows they understand the underlying physical model, not just the API. It's a good example of software optimisations losing relevance as hardware changes.

### Q9. Describe the difference between buffered, direct (O_DIRECT), and memory-mapped (mmap) I/O.

**Answer:**

Three fundamental paths for reading/writing files:

**1. Buffered I/O (default `read`/`write`):**

- Data passes through the **page cache**.
- Reads: look up in cache, DMA from disk if needed, copy to user buffer.
- Writes: copy to cache, mark dirty, background writeback to disk.
- Kernel manages all buffering, caching, and writeback.

**Pros:**
- Transparent to the user.
- Benefits from caching — re-reading hot data is free.
- Writeback batches and merges.
- No alignment constraints on user buffers or sizes.

**Cons:**
- Extra copy between kernel cache and user buffer.
- Memory consumed by cached data competes with application memory.
- Double buffering if the application maintains its own cache.

**2. Direct I/O (`open(O_DIRECT)`):**

- Data bypasses the page cache entirely.
- Reads: DMA straight from disk into the user buffer.
- Writes: DMA straight from the user buffer to disk.
- Kernel does almost nothing.

**Pros:**
- Zero copy through the page cache (direct DMA).
- No cache pollution — the application's working set isn't evicted by file I/O.
- Full control over what's cached and what isn't.
- Better for databases that manage their own buffer pool.

**Cons:**
- Strict alignment requirements: user buffer must be aligned to the device's block size (typically 512 or 4096 bytes), and the offset/length must also be aligned.
- No caching — every read goes to disk.
- Harder to program correctly.
- Some filesystems don't support it well (or at all).

**3. Memory-mapped (mmap):**

- File is mapped into the process's virtual address space.
- Access to the mapped memory transparently reads from (or writes to) the file via the page cache.
- No explicit read/write syscalls — just pointer dereferences.

**Pros:**
- Zero-copy access (the page is in the page cache; the process just reads it directly).
- Implicit lazy loading via page faults.
- Simple API for random-access read-heavy workloads.
- Multiple processes mapping the same file share the same physical pages.

**Cons:**
- Page faults on first access — latency can be surprising.
- Cannot detect I/O errors easily (a failing read manifests as a SIGBUS, not a return value).
- Memory pressure can evict pages, causing subsequent accesses to re-fault.
- File growth is awkward — must remap.
- `mmap` overhead (TLB pressure, VMA management) for huge files.

**Choosing between them:**

| Workload | Best choice |
|---|---|
| Small random reads, hot data | Buffered (benefits from cache) |
| Database with its own cache | Direct I/O |
| Read-only data, random access | mmap |
| Append-only log writes | Buffered (writeback handles batching) |
| Bulk sequential reads | Buffered or sendfile |
| High-throughput direct disk access | Direct I/O or io_uring |
| Shared data between processes | mmap MAP_SHARED |

**Database example — Postgres vs Oracle:**

- **Postgres** uses buffered I/O. Its shared buffer pool is a cache *on top of* the OS page cache. Double buffering is accepted as a simplicity trade.
- **Oracle / MySQL InnoDB in direct mode:** Direct I/O. The database's buffer pool is the only cache; no OS caching. Better control, strict alignment discipline required.

**Interview insight:** Knowing *when* to use each is more important than knowing all the flags. "We use O_DIRECT for our database because we have our own LRU" is a better answer than "O_DIRECT is faster".

### Q10. What is a "write barrier" at the storage level, and why does fsync not guarantee durability by itself?

**Answer:**

A **write barrier** is a constraint on write ordering. Storage devices don't execute writes in the order they arrive — they reorder for throughput (merging, sorting by flash block, etc.). A barrier tells the device "do not reorder writes across this point".

**The problem fsync solves:**

`fsync(fd)` is the POSIX promise that all data written to `fd` is safely on disk. But what does "safely on disk" actually mean?

Layers of buffering between the application and physical media:

1. **Application buffer** (stdio, custom). Flushed by `fflush`.
2. **OS page cache.** Flushed to disk by writeback or `fsync`.
3. **Device cache (DRAM in the drive).** Flushed to flash/platter by... what?
4. **Physical medium.** The actual bits on flash cells or magnetic domains.

`fsync` tells the kernel to flush the OS page cache to the device. But the device may have the data sitting in its own DRAM cache — if power fails before the device flushes its DRAM to the physical medium, the data is lost, even though `fsync` returned success.

**The fix: flush commands to the device.**

Modern storage stacks send a "flush cache" command (SATA `FLUSH CACHE`, NVMe `FLUSH`, SCSI `SYNCHRONIZE CACHE`) as part of `fsync`. The device must persist all buffered writes before acknowledging the flush. On success, the application can trust durability.

**Write barriers:**

For ordering-sensitive workloads (journaling filesystems, databases), the stack sends **barrier** commands that enforce "write A must reach the medium before write B". The device may still reorder A and B as long as A physically persists before B does.

- **Pre-barrier writes:** Must complete before the barrier.
- **Post-barrier writes:** Cannot start until the barrier is complete.

**Why this matters:**

A database WAL (write-ahead log) must ensure that a commit record is not written until the changes it commits are already on stable storage. Without barriers, the device could reorder and write the commit first — a subsequent power failure would leave the commit visible but the data missing.

**FUA (Force Unit Access):**

A write flag (`REQ_FUA` in Linux) that marks the write as "must reach the medium immediately, bypassing any cache". Used for critical writes like journal commits. Slower per-op but guarantees durability without a full cache flush.

**`fsync` vs `fdatasync`:**

- **`fsync`:** Flushes data + metadata (inode timestamps, size). Ensures everything about the file is durable.
- **`fdatasync`:** Flushes data + "necessary" metadata (size if changed). Skips mtime updates that aren't needed for crash recovery. Cheaper by a significant margin for workloads that append a lot but don't need timestamp accuracy.

**Benchmarking durability:**

To verify `fsync` correctness, tools like `diskchecker.pl` (Mark Callaghan) power-cycle a machine mid-write and verify that all acknowledged data survives. This has historically revealed broken `fsync` implementations in cloud VMs and ZFS configurations.

**Interview insight:** A candidate who distinguishes OS `fsync` from device cache flush shows awareness of the full stack. The "what does fsync actually guarantee?" question is a classic systems puzzle — the answer is "less than you think, unless the kernel sends flush commands to the device, which it does by default on modern Linux with correctly-behaved drivers".
