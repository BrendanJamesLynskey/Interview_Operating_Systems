# Quiz — Memory Management and I/O

**Subject:** Operating Systems
**Topics covered:** Virtual memory, allocators, filesystems, I/O
**Format:** Multiple-choice and short-answer questions. Answers at the end.

---

### Q1. What is the difference between a minor and a major page fault?

---

### Q2. In Linux, `malloc(1 GB)` returns a valid pointer even if the system only has 500 MB of physical RAM. Why?

---

### Q3. Which of the following is NOT a reason to disable transparent huge pages (THP) on a production database server?

a) THP causes periodic compaction stalls.
b) Huge pages waste memory on sparse access patterns.
c) Huge pages reduce TLB reach.
d) 2 MB COW operations can cause split-back latency spikes.

---

### Q4. The Linux OOM killer chooses a victim based primarily on:

a) Age of the process.
b) Memory usage and `oom_score_adj`.
c) Whether the process is root.
d) Random selection.

---

### Q5. What is Pressure Stall Information (PSI), and what advantage does it have over "memory usage percent" as a pressure signal?

---

### Q6. A journaling filesystem guarantees which of these after a crash?

a) All data that was being written will be on disk.
b) Metadata consistency — the filesystem structure is intact.
c) Application-level consistency across multiple files.
d) Both a and b.

---

### Q7. What is an extent in a filesystem, and why is it preferred over indirect block pointers?

---

### Q8. Why is `O_DIRECT` preferred by databases but poor for general-purpose applications?

---

### Q9. `sendfile(out, in, offset, count)` eliminates which memory copies in a file-to-socket transfer?

---

### Q10. What does `fsync(dir_fd)` (where `dir_fd` is a directory) accomplish, and why is it sometimes necessary?

---

### Q11. io_uring's "SQPOLL" mode does what, and what is the cost?

---

### Q12. Why is the elevator (SCAN) I/O scheduler unnecessary on SSDs?

---

### Q13. A buddy allocator returns a block of size 2^k. Why does it track "buddies" specifically?

---

### Q14. What is the difference between `MADV_DONTNEED` and `MADV_FREE`?

---

### Q15. In Btrfs (a copy-on-write filesystem), why is taking a snapshot essentially free?

---

## Answers

**A1.** Minor: the page is already in physical RAM (e.g., another process had loaded it); the faulting process just needs its PTE updated. ~1 μs. Major: the page must be read from disk (swap or file); typically milliseconds. A major fault is four to six orders of magnitude slower.

**A2.** Linux uses memory overcommit. The allocation only reserves virtual address space, not physical pages. Physical pages are allocated on first touch (demand paging). If the process never touches most of the 1 GB, only used pages consume real RAM. If memory pressure exceeds available RAM + swap, the OOM killer fires.

**A3.** (c). Huge pages *increase* TLB reach (one entry covers 2 MB instead of 4 KB), not reduce it. The other answers are all valid reasons to disable THP in production.

**A4.** (b). The primary factor is memory usage (larger = more killable). `oom_score_adj` is an administrator override. Root processes get a minor discount. Age and randomness are not factors.

**A5.** PSI reports the fraction of wall-clock time spent stalled waiting for CPU, memory, or I/O — directly measuring lost progress. "Memory usage %" tells you the state of memory but not its impact on work. A system at 90% memory with no stalls is fine; at 90% memory with 20% memory pressure stall is thrashing. PSI gives actionable pressure signal, usable for autoscaling and OOM decisions.

**A6.** (b). Journaling guarantees metadata consistency after a crash. Application data may be lost or corrupted (depending on the journal mode — default `ordered` has stronger data guarantees than `writeback`). Cross-file application consistency is entirely the application's responsibility.

**A7.** An extent is a descriptor of a contiguous range: `(logical_start, physical_start, length)`. A contiguous 1 GB file can be described by a single extent, versus needing 250,000 individual block pointers with the old indirect-block scheme. Extents are faster (less metadata to traverse), more compact (linear in extent count, not block count), and encourage contiguous allocation.

**A8.** Databases have their own buffer pools and want direct control over caching. `O_DIRECT` bypasses the page cache, avoiding double buffering and giving deterministic I/O behaviour. For general applications, buffered I/O benefits from the kernel's caching and read-ahead; `O_DIRECT` loses these benefits and imposes strict alignment requirements, making it painful to use.

**A9.** The two memory copies between kernel and user space: kernel buffer → user buffer on read, user buffer → kernel socket buffer on write. With `sendfile`, data DMAs from disk to page cache, then DMAs from page cache to NIC — no CPU copies. On modern Linux, `sendfile` achieves true zero-copy for plaintext file-to-socket transfers.

**A10.** Flushes the directory's own metadata to disk. This is necessary when you have created, deleted, or renamed a file in the directory and need the directory entry itself to be durable across a crash. `fsync(file_fd)` only flushes the file's contents and inode, not the directory entry that points at it. The standard "atomic update via rename" pattern requires `fsync` of both the file and the directory.

**A11.** SQPOLL mode starts a kernel thread that polls the submission queue. The application can submit operations by writing to the shared memory ring without any syscalls — the kernel thread picks them up automatically. The cost is a dedicated kernel thread burning CPU cycles (it can be tuned to idle after a timeout of inactivity).

**A12.** SSDs have no mechanical head and no seek time. Reordering requests by sector number — the classic elevator optimisation — provides no benefit. Worse, SSDs have internal parallelism across NAND channels, so sequential sorted access can actually be *slower* than the natural arrival order. On NVMe, even the scheduler's per-request overhead exceeds the physical access cost, making `none` (no scheduling) the right default.

**A13.** A block of size 2^k has exactly one "buddy" — the adjacent block that together with it forms a size-2^(k+1) block. When freeing, if the buddy is also free, they merge into the larger block. This is how the buddy allocator maintains large contiguous free regions. The buddy is identified by XOR-ing the block's base address with 2^k.

**A14.** `MADV_DONTNEED` frees pages immediately; the kernel reclaims them right away and RSS drops. Subsequent reads of the range return zeros (for anonymous) or re-read from file. `MADV_FREE` marks pages as candidates for lazy reclamation — they stay in RAM until memory pressure, and RSS does not drop immediately. Subsequent reads may return the old data (if not yet reclaimed) or zeros (if reclaimed) — nondeterministic. `MADV_FREE` is much cheaper to call but doesn't immediately reduce memory.

**A15.** A snapshot in Btrfs is just a new root pointer into the existing CoW B-tree. No data is copied at snapshot creation — the snapshot and the live filesystem share all blocks. As either side modifies data, CoW allocates new blocks for the modifications while the old blocks remain referenced by the other side. The cost of a snapshot is O(metadata) — typically a few milliseconds — regardless of the filesystem size.
