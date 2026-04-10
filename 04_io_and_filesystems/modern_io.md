# Modern I/O — Interview Questions

**Subject:** Operating Systems
**Topic:** io_uring, SPDK, Zero-Copy, Direct I/O, fsync Semantics
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. Why is traditional blocking I/O a poor fit for high-concurrency servers?

**Answer:**

A traditional **thread-per-connection** server spawns one OS thread per client. Each thread calls `read()`, which blocks until data arrives. When 10,000 connections are active:

1. **Memory cost.** Each thread has its own kernel stack (~8 KB) and userspace stack (~2 MB default). 10,000 threads = ~20 GB of stack space, before any application data.

2. **Context switch cost.** Switching between thousands of threads overwhelms the scheduler. Cache and TLB are cold on each wake-up. A single connection's work can span many switches, each costing microseconds.

3. **Wake-up latency.** When data arrives on a socket, the kernel must wake a specific thread. With thousands of threads in various sleep states, wake-up becomes a nontrivial operation.

4. **Synchronisation cost.** Shared state between threads needs locks, which contend under load.

**The scaling limit (the "C10K problem"):** On pre-2000 servers, passing 10,000 concurrent connections was a major achievement and required abandoning thread-per-connection for event-driven models.

**The modern approach — event loop + non-blocking I/O:**

One thread (or a small pool) handles many connections. Sockets are set non-blocking. The thread loops:

1. Call `epoll_wait()` to learn which sockets are ready.
2. For each ready socket, read/write what it can without blocking.
3. Dispatch to the appropriate handler.
4. Return to step 1.

With this model, one thread can handle 100,000+ connections. Memory and scheduling costs scale with *active* connections, not with total.

**Modern evolutions:**

- **epoll:** O(ready events), not O(registered fds). Key to the C10K solution.
- **io_uring:** Completion-based async I/O. Handles files as well as sockets.
- **Userspace kernel-bypass:** DPDK for networking, SPDK for storage. Removes the kernel from the hot path entirely.

**Languages supporting this naturally:**

- **Go goroutines:** M:N threading lets you write "blocking" code but the runtime scheduler multiplexes millions of goroutines onto a small pool of OS threads.
- **JavaScript / Node.js:** Single-threaded event loop with async I/O built into the language.
- **Rust async / Tokio:** Similar multiplexing with zero-cost abstraction.
- **Erlang / Elixir:** Actor-based with lightweight processes.

**Interview insight:** A candidate who can articulate the transition from thread-per-connection to event-driven, and name specific frameworks and their concurrency models, shows production server engineering experience.

### Q2. What is the difference between blocking, non-blocking, and asynchronous I/O?

**Answer:**

These three terms are frequently confused but mean distinct things:

**Blocking I/O:**

- `read()` waits until data is available, then returns it.
- The calling thread is suspended during the wait.
- Simple to program, poor scalability.

**Non-blocking I/O (`O_NONBLOCK`):**

- `read()` returns immediately. If no data is available, returns `-1` with `errno = EAGAIN` (or `EWOULDBLOCK`).
- Application is expected to try again later.
- Combined with `epoll` or `kqueue` for readiness notification: wait for "this fd will not block", then do the non-blocking read.
- The thread is not suspended in the read itself — but may be suspended in the `epoll_wait()`.

**Asynchronous I/O:**

- Application submits a read request and continues immediately.
- Kernel performs the read in the background.
- When complete, kernel notifies the application (callback, completion queue, signal, or explicit poll).
- The application is never suspended waiting for a specific read — only (optionally) waiting for any completion.

**The subtle distinction — non-blocking vs asynchronous:**

Non-blocking I/O still makes the application do the copy. The syscall `read(fd, buf, n)` copies from kernel buffer to user buffer, *synchronously*. If the data is ready, the read is fast; if not, it returns EAGAIN without copying.

Asynchronous I/O completes independently. The kernel does all the work including the copy; the application only consumes the result at its convenience.

**Linux's historical weak async support:**

The POSIX AIO interface (`aio_read` etc.) was implemented on Linux as a userspace library that wraps threads doing blocking reads. Not true async. Linux's kernel AIO (`io_submit`) worked only for `O_DIRECT` and had many caveats.

**io_uring changed this:** for the first time, Linux has a genuinely async I/O interface that works for all file descriptor types.

**Which to use:**

- **Low concurrency, simple code:** Blocking I/O with threads. Still the right choice for many things.
- **Medium concurrency, network-focused:** Non-blocking + epoll. Classic event loop.
- **High concurrency, mixed I/O types, modern Linux:** io_uring.
- **Extreme performance, willing to do userspace work:** DPDK (network) or SPDK (storage).

### Q3. What is zero-copy networking and how does kTLS contribute to it?

**Answer:**

**Zero-copy networking** is the pattern of sending data from disk to network without CPU-mediated memory copies. Covered briefly in `block_io_and_schedulers.md` Q6; the key insight is that for pure data forwarding, the CPU shouldn't need to touch the data.

**The traditional cost:**

`read()` + `send()` involves two copies:
1. Disk → kernel page cache (DMA, fine).
2. Kernel → user buffer (CPU copy).
3. User → kernel socket buffer (CPU copy).
4. Kernel → NIC (DMA, fine).

At 100 Gbps, the CPU copies are the bottleneck — a single memcpy of gigabytes per second is expensive.

**`sendfile` eliminates the user-space copies.** Data flows from the page cache directly to the socket buffer via the kernel. For plaintext HTTP and static file serving, this is a major win.

**TLS breaks zero-copy... until kTLS.**

With HTTPS, the data must be encrypted before transmission. Encryption reads every byte, transforms it, and writes it. No zero-copy possible — the CPU must see the plaintext.

**kernel TLS (kTLS):** Linux 4.13+ introduced TLS processing in the kernel. The application establishes the TLS session normally (handshake), then hands the session keys to the kernel via a socket option. Subsequent `sendfile` calls:

1. Kernel reads from the page cache.
2. Kernel encrypts in-place using the session keys.
3. Kernel passes encrypted data to the NIC driver.

With NICs that support **TLS offload**, encryption happens in the NIC hardware, and the kernel only sees plaintext handoff. Full zero-copy TLS from disk to wire.

**Performance impact:**

- **sendfile alone (plaintext):** 10 Gbps saturation with minimal CPU.
- **Traditional TLS:** ~20 Gbps before CPU saturation on a single core.
- **kTLS + NIC offload:** 100 Gbps+ with near-zero CPU.

**Real-world use:**

- **Netflix Open Connect:** Uses kTLS + FreeBSD's similar features to saturate 100 Gbps per box on video streaming.
- **nginx:** Supports kTLS from 1.21.4.
- **Cloudflare:** Major kTLS contributor and user.

**Limitation:** Applications that inspect the data (dynamic content, filtering, compression) cannot use zero-copy because they need to touch the bytes. Zero-copy is only for pure forwarding.

**Interview insight:** kTLS is the answer to "how do you maintain zero-copy when TLS is mandatory?" A candidate who cites it shows awareness of modern high-performance networking.

---

## Intermediate

### Q4. Describe the io_uring ring architecture and why it minimises syscall overhead.

**Answer:**

io_uring is built on two ring buffers shared between kernel and user space:

**Submission Queue (SQ):**

- A circular buffer of submission queue entries (SQEs).
- Producer: the application, writing SQE entries describing operations.
- Consumer: the kernel, processing submitted operations.
- Mapped into the application's address space at io_uring setup.

**Completion Queue (CQ):**

- A circular buffer of completion queue entries (CQEs).
- Producer: the kernel, writing results of completed operations.
- Consumer: the application, reading the results.
- Also mapped into the application's address space.

**The flow:**

1. **Application writes SQEs** into the SQ ring. Each SQE specifies: op type (read/write/etc.), file descriptor, buffer address, size, offset, user-data tag.

2. **Application updates the SQ tail** to indicate new submissions are ready. This is just a memory write — no syscall.

3. **Kernel processes SQEs.** The kernel watches the SQ head and tail pointers (either reactively on `io_uring_enter` or proactively with SQPOLL mode). It pops submitted operations and starts them.

4. **Kernel writes CQEs** to the CQ ring as operations complete. Each CQE contains: the user-data tag from the SQE (for correlation), the result code, and any flags.

5. **Application reads CQEs.** It consumes them directly from shared memory — no syscall.

**Modes:**

**Default mode:**
- After writing SQEs, the application calls `io_uring_enter(fd, submit_count, wait_count, ...)`. This syscall tells the kernel about new submissions and optionally waits for completions.
- Far fewer syscalls than per-operation: one `io_uring_enter` submits N operations.

**SQPOLL mode (`IORING_SETUP_SQPOLL`):**
- A kernel thread polls the SQ ring, picking up new submissions as they appear.
- **Zero syscalls for submission.** The application just writes SQEs and the kernel thread processes them.
- Cost: a dedicated kernel thread burns some CPU.

**IOPOLL mode (`IORING_SETUP_IOPOLL`):**
- For fast NVMe devices, the kernel polls for completions rather than using interrupts.
- Lower latency, higher CPU cost.

**Why the ring model is fast:**

1. **Amortised syscalls.** Multiple operations per entry into the kernel.

2. **Zero syscalls in SQPOLL mode.** The extreme case — kernel thread handles everything.

3. **Batching.** Kernel processes SQEs in batches, amortising per-op overhead.

4. **Cache-friendly.** Submissions and completions are linearly arranged in memory; the kernel reads them sequentially, and the CPU prefetchers can anticipate.

5. **User-space polling of completions.** An application tight on latency can spin on the CQ ring's tail without ever entering the kernel, detecting completions in ~100 ns.

**Performance:**

- Individual operation overhead: ~100 ns per op (vs ~1 μs for a typical syscall).
- Submission + completion round-trip: ~300 ns at steady state.
- IOPS ceiling: 10M+ per core on capable hardware.

**Compared to libaio (pre-io_uring AIO):**

- libaio: max ~1M IOPS per thread on a great NVMe. Requires `O_DIRECT`. Many bugs.
- io_uring: 10x+ IOPS, works with buffered I/O, no `O_DIRECT` requirement, supports networking too.

### Q5. What is SPDK, and when would you use it over the kernel I/O stack?

**Answer:**

**SPDK (Storage Performance Development Kit)** is a set of userspace libraries and drivers for high-performance storage. It bypasses the kernel entirely: instead of going through syscalls, block layer, and kernel drivers, SPDK maps NVMe queue pairs directly into the application's memory and issues commands from userspace.

**Architecture:**

1. **Unbind the NVMe device from the kernel.** At startup, SPDK detaches the kernel NVMe driver from the target device. The device is now invisible to the OS but available for userspace access.

2. **Map device BAR registers and queue memory into userspace.** The application can read and write NVMe command/completion queues directly.

3. **Application submits NVMe commands** by writing to the submission queue ring buffer, updating the doorbell register.

4. **NVMe processes commands** asynchronously and writes completions to the completion queue.

5. **Application polls the completion queue** directly — no interrupts, no kernel dispatch.

**Performance:**

- Latency: 3–5 μs per I/O (vs 10–20 μs through the kernel).
- Throughput: matches NVMe's hardware limit (2M+ IOPS per device).
- CPU efficiency: one dedicated core can drive a full NVMe device with minimal slack.

**When to use SPDK:**

1. **Storage gateways.** A server whose job is to expose NVMe drives to remote clients via NVMe-over-Fabrics. SPDK's target stack is essentially state-of-the-art.

2. **Databases with extreme latency requirements.** Sub-microsecond tail latency matters for certain financial or real-time workloads.

3. **Custom storage engines.** Scylla, FoundationDB, and similar have explored SPDK for maximum throughput.

4. **NVMe testing and benchmarking.** `spdk_perf` is the gold-standard tool for characterising NVMe devices.

**When NOT to use SPDK:**

1. **General-purpose workloads.** The kernel's I/O stack is "good enough" for most applications, and the complexity of SPDK is significant.

2. **Multiple applications sharing a device.** SPDK takes exclusive ownership of a device. Only one process at a time; sharing requires additional abstraction (e.g., NVMe-oF).

3. **No filesystem.** SPDK provides raw block access. If you need a filesystem, you need to write or use one (blobstore, blobfs in SPDK, or expose the device as virtio to a guest).

4. **Operational complexity.** Debugging SPDK is harder than debugging normal Linux I/O. Tooling is less mature.

**Trade-off summary:**

| Axis | Kernel I/O | SPDK |
|---|---|---|
| Latency | 10–100 μs | 3–10 μs |
| Throughput | Depends on I/O scheduler + hardware | Hardware limit |
| Flexibility | Everything | Only what you write |
| Filesystem | Any | Limited or none |
| Debugging | Familiar | Specialised |
| Setup complexity | None | Substantial |

**Kernel-side alternative:** io_uring with IOPOLL mode achieves latencies close to SPDK (around 10 μs) while keeping the kernel's programming model. For most applications, io_uring is a better trade-off.

**Interview insight:** SPDK is the correct answer to "how do I get the absolute maximum out of this NVMe?" Knowing when it's overkill (almost always, for general-purpose workloads) is equally important.

### Q6. What is DPDK, and how does it compare to kernel network sockets?

**Answer:**

**DPDK (Data Plane Development Kit)** is the networking equivalent of SPDK: a userspace library and driver framework that bypasses the Linux kernel for ultra-high-performance network I/O.

**Mechanism:**

1. **PMD (Poll Mode Drivers):** Userspace drivers for supported NICs (Intel, Mellanox, Broadcom, etc.). They map the NIC's DMA descriptor rings directly into application memory.

2. **No interrupts.** The application polls the RX descriptor ring in a busy loop. When new packets arrive, they're there. Latency: ~200 ns per packet (vs 10+ μs through the kernel network stack).

3. **No syscalls.** The RX/TX path is entirely in userspace.

4. **Huge pages:** DPDK uses 2 MB or 1 GB pages for its memory pools to eliminate TLB misses on the hot path.

5. **CPU pinning:** Each DPDK thread is pinned to a specific core, running a tight poll loop. Other cores handle other queues.

**Performance:**

- Packet rate: ~100 million packets per second per core on capable hardware.
- Latency: ~1 μs per packet round trip.
- Throughput: saturates 100 Gbps+ NICs.

**Kernel network stack comparison:**

- Kernel stack max: ~10M pps per core, sharply lower with complex features (connection tracking, iptables, TC).
- Kernel latency: ~10–50 μs per packet for TCP sockets.
- Kernel throughput: saturates 10–40 Gbps comfortably; 100 Gbps is hard.

**When to use DPDK:**

1. **Networking appliances.** Software routers, firewalls, load balancers, SDN dataplane.

2. **Telecom infrastructure.** 5G user-plane functions, virtual network functions.

3. **High-frequency trading.** Sub-microsecond latency matters for every microsecond.

4. **Custom protocol dataplanes.** Anything that needs to touch every packet at wire speed.

**When NOT to use DPDK:**

1. **General applications.** Kernel sockets are simpler and fast enough for most code.

2. **Diverse socket needs.** DPDK provides raw packet I/O. You must reimplement TCP, UDP, socket semantics, routing, ARP, etc. Libraries like mTCP, F-Stack help but add complexity.

3. **Coexistence with kernel networking.** DPDK typically takes a whole NIC, excluding the kernel. Some cards support sharing (SR-IOV) but it's more complex.

4. **Limited CPU budgets.** DPDK's poll loops burn 100% CPU continuously. On a shared server, that's wasteful.

**Alternatives in the kernel:**

- **XDP (eXpress Data Path):** Runs eBPF programs at the earliest possible point in the kernel's packet receive path. Can drop or forward packets at ~50M pps per core while keeping the kernel stack available.
- **AF_XDP:** A userspace socket type that maps XDP's fast path into userspace, giving 80% of DPDK's performance while coexisting with the kernel.

**XDP is the modern middle ground** — much faster than traditional sockets, much easier than DPDK, integrates with the kernel. For many "I need fast packet processing" use cases, XDP is the right answer.

**Interview insight:** Naming DPDK, XDP, and AF_XDP and knowing which matches which workload shows networking systems experience. DPDK is the extreme option; XDP is the modern default for kernel-friendly fast packet processing.

---

## Advanced

### Q7. How does fsync interact with storage cache hierarchies, and why is it hard to verify durability?

**Answer:**

A write travelling from `write()` to physical media passes through at least four cache layers, each of which can lose data on power failure:

1. **Application buffer** (stdio, custom buffering).
2. **Kernel page cache.**
3. **Storage device DRAM cache** (drive's internal write cache).
4. **Storage device write-back buffer** (for flash, including SLC cache).

Only after all of these have persisted is the data truly durable.

**What fsync does:**

1. **Flushes the kernel page cache** to the device. This is the main job.
2. **Sends a cache-flush command** to the device (`FLUSH CACHE EXT` on SATA, `FLUSH` on NVMe). This instructs the device to persist its own write cache to physical media.
3. **Returns after the device acknowledges.** At this point, the kernel believes the data is durable.

**Why it might not be:**

1. **Lying drives.** Consumer SATA SSDs have been known to ignore FLUSH CACHE commands or return success without actually flushing. The data sits in DRAM and is lost on power loss.

2. **Host Managed Power-Loss Protection (PLP).** Enterprise drives use capacitors to ensure the cache can be flushed even on sudden power loss. Consumer drives often don't.

3. **Cloud / virtual storage.** A VM's disk is typically a file on the host — the guest's `fsync` only reaches the host's page cache. The host must also fsync to real disk. In most cloud VMs, this is handled correctly, but it's an extra layer to trust.

4. **Write barriers in RAID arrays.** A RAID controller with battery-backed cache can honour fsync at controller level without flushing to disks. Fine if the battery works; disastrous if it's dead.

5. **Filesystem bugs.** Several CVEs have involved filesystems returning from fsync before data was safe — ext4 has had such bugs historically.

**Verification:**

The only reliable verification is **power loss testing**. Mark Callaghan's `diskchecker.pl`:

1. Machine A writes records continuously, fsync after each, with sequence numbers.
2. Machine B watches and ensures it sees each sequence number.
3. At a known point, power-cycle machine A (remove the plug — not a clean shutdown).
4. After reboot, verify all acknowledged records are present.

If any committed record is missing, the storage or filesystem stack is lying somewhere. Countless data-loss bugs have been found this way.

**What production does:**

1. **Trust enterprise hardware** (PLP-equipped drives with battery-backed cache).
2. **Trust tested filesystems on tested kernels** (avoid exotic combinations).
3. **Use cloud providers with verified durability guarantees** (AWS EBS provides "durable to AZ" semantics, documented and tested).
4. **For anything mission-critical: multi-replica durability** (Postgres sync replicas, distributed consensus). Trust no single machine.

**Interview insight:** A candidate who knows that fsync is not a silver bullet — that durability requires trusting the entire stack including the drive firmware — shows real storage engineering experience. This is exactly the kind of subtle correctness issue that trips up everyone building databases or storage systems for the first time.

### Q8. What is "direct I/O" and why is it used by databases?

**Answer:**

`O_DIRECT` is a flag on `open()` that bypasses the kernel's page cache entirely. Reads and writes go directly between the user buffer and the device via DMA.

**How it works:**

1. Application reads/writes via normal syscalls (`read`, `write`, `pread`, `pwrite`).
2. Kernel detects `O_DIRECT` and skips the page cache.
3. Kernel sets up DMA from the user buffer to the device (for reads) or vice versa (for writes).
4. Kernel returns after the DMA completes.

**Alignment requirements:**

- User buffers must be aligned to the device's block size (typically 4 KB on modern SSDs).
- File offsets and sizes must also be aligned.
- On Linux, `posix_memalign()` or `aligned_alloc()` provides the right alignment.

**Why databases want it:**

1. **They manage their own buffer pool.** A database like PostgreSQL, MySQL (InnoDB), Oracle, or Cassandra has its own LRU cache tuned for its access patterns. The kernel's cache is redundant — double buffering wastes memory and adds complexity.

2. **Predictable latency.** The kernel's writeback is opaque to the application. A write that "completed" might actually be sitting in the page cache, to be flushed at an unpredictable time later. Direct I/O means the write has reached the device when the syscall returns (with O_SYNC or fsync).

3. **No interference with other workloads.** On a shared system, a database that uses the page cache competes with other applications for memory. Direct I/O keeps the database's footprint bounded.

4. **Exact control over data placement.** A database knows which pages are hot and should stay in its buffer pool. The kernel doesn't and may evict hot data under pressure.

5. **Avoiding redundant checksums.** Database pages have their own checksums. The kernel's page cache would cache the verified data, but the database rechecks on its own reads anyway.

**Disadvantages:**

1. **No OS-level caching of database files.** If the database's buffer pool is smaller than the working set, performance suffers badly — every read hits the disk.

2. **Alignment discipline required.** Non-aligned reads or writes fail with `EINVAL`. Easy to get wrong, tricky to debug.

3. **No benefit on re-reads.** The page cache would naturally cache recently-read data for free; O_DIRECT throws that away.

4. **No zero-copy.** The DMA is efficient, but `read()` still copies data between the kernel and user buffer. True zero-copy requires mmap.

**When O_DIRECT is wrong:**

- Sequential reads of a large file: buffered I/O with page cache is better (read-ahead, caching of recent reads).
- General applications that don't need the control.
- On filesystems that don't support it well (some FUSE filesystems, older Btrfs).

**Database-specific variants:**

- **PostgreSQL:** Uses buffered I/O by default. Has a `wal_sync_method = open_datasync` option that uses `O_DIRECT | O_DSYNC` for WAL writes.
- **MySQL InnoDB:** `innodb_flush_method = O_DIRECT` is common in production for the data files (not the logs).
- **MongoDB:** Uses mmap (historically) and buffered I/O for data.
- **Cassandra, Kafka:** Use the kernel's page cache. Philosophy: "the OS knows better than we do".

Different databases take different positions on this. There's no universal right answer — it depends on the database's buffer management and the workload characteristics.

### Q9. Describe how "async" networking with epoll scales compared to threads.

**Answer:**

Let's compare the two models for a 100,000-connection server.

**Thread-per-connection (synchronous blocking):**

- 100,000 threads × ~2 MB stack = ~200 GB of stack. Impossible on most machines.
- Or, with reduced stack (e.g., 256 KB): ~25 GB. Still huge.
- Scheduler overhead with 100,000 runnable tasks is severe.
- Context switches dominate CPU.
- Memory and cache thrashing from so many contexts.

Realistic ceiling: ~10,000 connections before scaling collapses.

**Thread pool (fixed pool, tasks queued):**

- Say, 100 worker threads handling 100,000 connections.
- Each thread blocks when a connection has no data.
- If 1,000 connections are "active" at any moment, only 100 can be processed — the rest queue.
- Additional queuing and coordination logic.

Better than thread-per-connection but still fundamentally limited by the synchronous read/write.

**Single-threaded event loop (async non-blocking):**

- One thread runs an epoll loop.
- `epoll_wait()` returns a batch of ready file descriptors.
- For each, the thread does whatever I/O is now possible without blocking.
- Thread is only busy when there's work; idle connections cost nothing.
- No locks (single-threaded — no contention).

**Performance:**
- Memory: ~100 bytes per connection (just the fd + application state).
- Concurrency: limited only by memory and the event loop's processing rate.
- Realistic ceiling: 1,000,000+ concurrent connections on modern hardware.

**Multi-threaded event loop:**

- N event loops, one per CPU core.
- Connections are sharded across loops (typically by hashing the fd or IP).
- Each loop is single-threaded, so no locks within it.
- Shared state (if any) uses careful message-passing or lock-free data structures between loops.

**Performance:**
- Scales nearly linearly with cores.
- Achievable: 10M+ simple request/responses per second on a 16-core server.

**Examples of each model:**

- **Apache HTTP Server** (prefork / worker mode): Thread-per-connection or thread pool. Traditional, simple, slower at scale.
- **nginx:** Multi-process event-driven. One process per core, each running its own event loop. Famous for handling the C10K problem.
- **Node.js:** Single-threaded event loop (with a worker pool for CPU-bound tasks). Scales by running multiple Node processes.
- **Envoy, HAProxy:** Multi-threaded event loops, heavily optimised.
- **Nginx unit, Caddy:** Event-loop-based.

**Why the thread approach persists in some languages:**

Go's goroutines give the programmer the illusion of thread-per-connection with blocking reads, while the runtime schedules thousands of goroutines onto a small pool of OS threads. This gets you event-loop performance with much simpler code. Similar for Java's virtual threads (Project Loom, 2023+) and Rust's async.

**Interview insight:** A candidate who can compare epoll-based and thread-based models, and name examples of each, shows they understand why modern servers are structured the way they are. The follow-up question — "when would you choose a threaded model anyway?" — tests nuance. Answers: simpler code, CPU-bound workloads, thread-friendly language ecosystems.

### Q10. Explain how cache coherence between a CPU and a DMA-capable device is maintained.

**Answer:**

When a device (network card, storage controller, GPU) uses DMA to transfer data to or from memory, the CPU's caches may hold copies of the affected memory. Without proper coherence, the CPU sees stale data (if the device wrote) or the device sees stale data (if the CPU wrote but didn't flush).

**Two approaches:**

**1. Coherent DMA (the modern default):**

The DMA transactions go through the CPU's cache coherence protocol. When the device writes memory, its writes invalidate any cached copies in the CPU. When the CPU writes memory, the device sees the updated value (the CPU's write, if dirty in cache, is written out before the device's read can complete).

On modern x86, all DMA is coherent. The memory controller and the cache hierarchy cooperate to maintain MESI or MOESI invariants across CPU and device accesses.

On ARM, DMA may or may not be coherent depending on the SoC. The IOMMU and bus fabric either participate in the coherence protocol (coherent DMA) or don't (non-coherent).

**2. Non-coherent DMA:**

The device reads or writes memory directly, bypassing the CPU's caches. The software (driver) is responsible for ensuring consistency:

- **Before the device reads:** CPU must **clean** (flush) any dirty cache lines to memory. Otherwise the device reads stale memory.
- **After the device writes:** CPU must **invalidate** its cached copies so subsequent reads fetch the device's data. Otherwise the CPU reads stale cache.

**APIs for non-coherent DMA:**

- **Linux:** `dma_map_single()` allocates a DMA-capable buffer and handles cache ops. `dma_sync_single_for_device()` and `dma_sync_single_for_cpu()` are the cache maintenance calls.
- **Bare-metal ARM:** `dsb` barriers combined with cache-line flush instructions (`dc civac`, `dc ivac`).

**Why non-coherent exists:**

- **Power and area.** Coherent fabric is expensive. Embedded chips may skip coherent DMA to save silicon.
- **Performance.** Coherent DMA has to check the cache on every transfer, adding some latency. Non-coherent is slightly faster for streaming workloads where the data is not re-read.

**On modern x86 servers:**

All DMA is coherent. The PCIe fabric participates in cache coherence through the integrated memory controller. Drivers don't need to issue explicit cache maintenance — the hardware handles it.

**On embedded ARM:**

Non-coherent DMA is common on low-end SoCs. Drivers must be careful to call the right sync functions. Bugs are a notorious source of spurious data corruption that only manifests under load.

**Impact on zero-copy:**

Zero-copy I/O depends on the page cache being shared between the CPU and the device via coherent DMA. On non-coherent platforms, the driver must explicitly flush before the device reads and invalidate before the CPU reads — essentially reintroducing a software copy's worth of work, though usually less.

**Interview insight:** A candidate who understands the CPU/device coherence model and can reason about when explicit cache maintenance is required shows real embedded or driver experience. Most x86-only candidates never think about this; it's a distinguisher for people who have worked at the hardware boundary.
