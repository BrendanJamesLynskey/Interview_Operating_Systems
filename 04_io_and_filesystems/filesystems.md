# Filesystems — Interview Questions

**Subject:** Operating Systems
**Topic:** VFS, Inodes, Journaling, ext4, XFS, Btrfs, ZFS
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is VFS and what abstractions does it provide?

**Answer:**

**VFS (Virtual Filesystem)** is the Linux kernel layer that provides a uniform interface to all filesystems. Applications call POSIX syscalls (`open`, `read`, `write`, `stat`); VFS dispatches them to the appropriate filesystem driver (ext4, XFS, Btrfs, NFS, FUSE, etc.).

**Core VFS abstractions:**

1. **`struct super_block`:** Represents a mounted filesystem. Holds mount flags, the filesystem type's operations, and a reference to the root inode.

2. **`struct inode`:** Represents a file (or directory, or device, or symlink) at the filesystem level. Stores metadata (size, permissions, timestamps, owner) and operations (`inode_operations` for metadata, `file_operations` for file data). Filesystem-independent.

3. **`struct dentry`:** A directory entry caching the mapping from a name to an inode. Directory lookups go through the dentry cache first, avoiding filesystem reads for hot paths. The dentry cache is the "path translation" cache.

4. **`struct file`:** A process-level open-file handle. Tracks current read/write offset, open mode, and pointer to the inode. Each `open()` creates a new `file`.

5. **`struct file_operations`:** Per-filesystem vtable: `read`, `write`, `open`, `release`, `fsync`, `mmap`, `poll`, etc. VFS calls into these to delegate actual work.

6. **`struct address_space`:** Maps a range of a file to pages in the page cache. Handles page-level I/O for a file: dirty tracking, writeback, read-ahead. One address_space per inode (roughly).

**How a read flows:**

1. Application: `read(fd, buf, n)`.
2. VFS: Look up `struct file` from `fd`, locate its `struct inode`.
3. VFS: Call `file->f_op->read` (e.g., `generic_file_read`).
4. Generic file read: consult the page cache (via the inode's address_space).
5. On miss: call into the filesystem's `readpage` to fetch the page from disk.
6. Filesystem: issue block I/O via `bio` structures.
7. Completion: copy data from the page cache into the user buffer.

**Why VFS matters for interviews:**

1. **Uniform interface.** The same `read()` syscall works on ext4, NFS, tmpfs, procfs, devtmpfs, even FUSE userspace filesystems.

2. **Extensibility.** Adding a new filesystem is "implement the VFS vtable", not "rewrite the syscall layer".

3. **Shared infrastructure.** The page cache, dentry cache, writeback, and readahead are all filesystem-agnostic because they live in VFS, not in individual filesystems.

**Interview insight:** A candidate who can draw the relationship between VFS objects (file → dentry → inode → super_block) and explain where the page cache sits shows real kernel architecture understanding.

### Q2. What is an inode, and what does it contain?

**Answer:**

An **inode** (index node) is the filesystem's record of a file's metadata and the location of its data blocks. It does NOT contain the filename — that lives in directory entries, which point to the inode by number.

**What's in an inode:**

1. **Type:** regular file, directory, symlink, block device, character device, FIFO, socket.
2. **Permissions:** `rwx` for owner/group/other, setuid/setgid/sticky bits.
3. **Owner:** UID and GID.
4. **Timestamps:** atime, mtime, ctime. On modern filesystems also crtime (birth time).
5. **Size:** in bytes.
6. **Link count:** number of directory entries referring to this inode. When it reaches zero and no open file handles remain, the inode is freed.
7. **Reference to data blocks:** block pointers (ext2/3/4 style), extents (ext4, XFS), or b-tree pointers (Btrfs).
8. **Extended attributes (xattrs):** file-specific key-value metadata (ACLs, SELinux contexts, user-defined).
9. **Special-file info:** for device files, the major/minor number.

**What an inode does NOT contain:**

- **Filename.** Names are in directory entries (`dentries` on Linux, stored as directory file contents on disk).
- **Parent directory.** The link count tracks how many entries exist, but not which directories contain them.

**Why filenames aren't in inodes:**

- A file can have multiple hard links — different names in different directories pointing at the same inode. If the name were in the inode, hard links would be impossible.
- Rename becomes a cheap directory-entry update, not an inode update.

**Inode number:**

Each inode has a unique number within its filesystem. A directory entry is a tuple of (filename, inode_number). Looking up a file: read the directory, find the entry with the matching name, read that inode number.

`ls -i` shows inode numbers. Two files with the same inode number on the same filesystem are hard links to the same file.

**Inode exhaustion:**

Filesystems like ext4 allocate a fixed number of inodes at mkfs time. Once exhausted, no new files can be created — even if the disk has free space. `df -i` shows inode usage. A workload creating billions of tiny files can hit this before running out of bytes.

Modern filesystems like XFS and Btrfs allocate inodes dynamically, avoiding this limit.

**Directory entry:**

A directory is a special file whose contents are entries of (name, inode_number). Traditional directories are unsorted linear lists — O(N) lookup. Modern filesystems (ext4 htree, XFS B+tree) use tree structures for O(log N) lookup.

### Q3. What is journaling, and what problem does it solve?

**Answer:**

**Journaling** is a technique where a filesystem writes a log (journal) of intended changes before applying them. On crash recovery, the journal is replayed to bring the filesystem back to a consistent state.

**The problem without journaling:**

A file operation typically involves multiple disk writes:
1. Allocate a new block.
2. Update the inode's block pointer.
3. Update the inode's size.
4. Write the file data.

If the system crashes between writes, the filesystem is inconsistent: the block is allocated but not pointed at, or pointed at but not in the allocator's free list, or size says 0 but data is present.

On reboot, `fsck` must scan the entire filesystem to find and fix inconsistencies. For a large filesystem, this can take hours. Worse, it might not always succeed.

**Journal-based solution:**

1. Filesystem decides to do a multi-step operation.
2. Writes a description of the intended changes to the journal ("I'm about to modify inode X, allocate block Y, write size Z...").
3. When the journal write is safely on disk (via fsync or barrier), the filesystem begins the actual in-place updates.
4. When the in-place updates are complete, mark the journal entry "committed".
5. On crash before step 3: no changes happened. No recovery needed.
6. On crash after step 3 but before step 5: the journal has the complete transaction description. Replay it to complete the updates.
7. On crash after step 5: nothing to do; the filesystem is consistent.

**Journal modes (ext3/4 terminology):**

1. **`journal` (data=journal):** Both data and metadata go through the journal. Safest, slowest — every byte is written twice (once to journal, once to final location).

2. **`ordered` (data=ordered, default):** Only metadata is journaled. Data is written directly to the final location, but the journal commits only after the data is on disk. Guarantees that journal recovery always sees a consistent data/metadata state. Middle ground.

3. **`writeback` (data=writeback):** Only metadata is journaled. Data writes happen independently. Fastest but data can be inconsistent with metadata after a crash — a file might show old or garbage content at the tail.

**What journaling does and does not guarantee:**

- **Guaranteed:** Metadata consistency. After recovery, no orphaned blocks, no dangling inodes, no impossible states.
- **Not guaranteed (in ordered/writeback):** Data integrity. A file's contents might be partial or stale if it was being written when the crash occurred. Only `data=journal` fully prevents this.
- **Not guaranteed:** Application-level consistency. If your application writes file A, then file B, and the crash happens between them, you have a new A and old B — both individually consistent, but not together. Applications need their own consistency discipline (e.g., write to a temp file, fsync, rename).

**Performance cost:**

- `data=ordered`: modest cost (~10–20% write overhead vs writeback).
- `data=journal`: 2× write cost in the worst case.
- `data=writeback`: minimal cost but weaker guarantees.

**Interview insight:** Journaling trades write performance for recovery time and metadata consistency. `fsck` of a journaled filesystem after crash takes seconds (replay the journal) instead of hours (scan the whole disk).

---

## Intermediate

### Q4. What are extents, and why did ext4 adopt them over ext3's indirect blocks?

**Answer:**

**Indirect blocks (ext3):**

A file's inode has 15 block pointers:
- 12 direct pointers (to the first 12 blocks).
- 1 single-indirect pointer (to a block full of pointers to data blocks).
- 1 double-indirect pointer (to a block of single-indirect blocks).
- 1 triple-indirect pointer.

For a 4 KB block size with 4-byte pointers (1024 pointers per block):
- First 48 KB: direct pointers (12 × 4 KB).
- Next 4 MB: single-indirect (1024 × 4 KB).
- Next 4 GB: double-indirect.
- Next 4 TB: triple-indirect.

**Problems with indirect blocks:**

1. **Large files are slow.** Reading a block in a large file may require multiple disk I/Os to traverse the indirect block tree. For a triple-indirect access, 4 reads to get a single data block.

2. **Space overhead.** A 1 GB file requires thousands of indirect blocks (~1 MB of metadata just to track pointers).

3. **Poor for contiguous files.** Even if a file's data is contiguous on disk (the common case), every block needs its own pointer. No efficient "range" representation.

4. **Fragmentation visible as metadata.** A file with 100,000 contiguous blocks still needs 100,000 pointers.

**Extents (ext4):**

An **extent** is a descriptor of a contiguous range: `(logical_start, physical_start, length)`. A file with 1 GB of contiguous data can be described by a single extent.

The inode holds a small number of extents directly (4 in ext4). Large files use an extent tree — a B+tree where leaves are extents.

**Advantages:**

1. **Compact metadata.** A 1 GB contiguous file needs one extent, not 250,000 block pointers.

2. **Fast sequential I/O.** With a single extent descriptor, the filesystem knows the entire file is contiguous and can submit one large I/O.

3. **Better allocator feedback.** Allocating large contiguous extents is explicitly a goal, encouraging allocation policies that reduce fragmentation.

4. **Scalability.** Supports files up to 16 TB in a single ext4 filesystem (with 4 KB blocks), beyond the 2 TB limit of ext3's indirect blocks.

**Disadvantages:**

- **Variable-length metadata.** Extent trees are more complex than the fixed-depth indirect-block tree.
- **Worse for highly-fragmented files.** A file split into thousands of small extents has higher per-extent overhead than per-block pointers. Rare in practice, but possible on aged, fragmented filesystems.

**XFS:**

XFS has used extents from its inception (1993) and was the first mainstream Linux filesystem to do so at scale. Its extent-based design is why XFS has historically outperformed ext3/4 on large-file workloads and is preferred for multi-TB filesystems.

**Btrfs and ZFS:**

Use extents plus B-trees plus copy-on-write, adding snapshot and integrity features beyond ext4/XFS's capabilities. Much more complex but richer semantics.

### Q5. What is a copy-on-write filesystem, and what does it buy you?

**Answer:**

A **copy-on-write filesystem** (Btrfs, ZFS, bcachefs, APFS, WAFL) never overwrites data in place. Modifying a block allocates a new block for the modified version, updates pointers in the file's metadata tree to point at the new block, and eventually frees the old block (when it's no longer referenced).

**Why this is powerful:**

**1. Snapshots become free (almost).**

A snapshot is just a saved pointer to the current root of the filesystem's tree. No data is copied when you take a snapshot — the old blocks are simply preserved because the snapshot still references them. You can have thousands of snapshots with negligible extra storage.

Example:
- Take snapshot S1 at time T0.
- Modify file F at time T1. CoW allocates new blocks for F's modified parts. Old blocks are still referenced by S1.
- S1 still shows F's T0 state; current filesystem shows F's T1 state.
- Both views cost nothing extra except the newly-modified blocks.

**2. Checksumming and detection of corruption.**

CoW filesystems store checksums of every block. On read, the checksum is verified. Corruption (bit rot, power failures, silent disk errors) is detected immediately instead of silently returning bad data.

**3. Atomic multi-step updates.**

Because nothing is overwritten in place, a partially-completed update is invisible until the root pointer is updated. A crash mid-update leaves the filesystem at the previous state — no fsck, no journal replay. The root pointer update is the commit point.

**4. Subvolumes, clones, and dedup.**

Sharing blocks between files or directories is easy — multiple pointers to the same block. Clones of files share the unmodified parts until one side writes. Deduplication detects identical blocks and merges them.

**5. Integrated volume management.**

ZFS (and to a lesser extent Btrfs) combines RAID, volume management, and filesystem into one layer. Avoids the layering problems of "LVM + mdadm + ext4" where each layer is unaware of the others.

**Costs:**

**1. Fragmentation amplifies.**

In-place updates keep files contiguous. CoW scatters file data across the disk as writes occur. For sequential-read performance, this is a problem. Btrfs in particular has notorious fragmentation issues on write-heavy workloads.

**2. Space accounting is complex.**

"How much free space do I have?" becomes ambiguous. Snapshots hold blocks that the current filesystem has freed. A snapshot of a 100 GB filesystem plus overwriting every byte takes 200 GB. Tools must distinguish current usage, snapshot usage, and effective free space.

**3. Performance overhead.**

CoW has a constant-factor overhead from the tree walks and metadata updates. ZFS in particular is significantly slower on small sync writes than ext4 unless tuned heavily.

**4. Free space calculation is hard.**

When the filesystem is near full, CoW needs free space to make updates (since you can't overwrite in place). If you fully fill the filesystem, updates can fail — even to delete files, which requires allocating new metadata blocks. Running CoW filesystems near 100% full is risky.

**Production realities:**

- **ZFS:** Dominant for NAS, Solaris legacy, and enterprise storage. Very mature. Strict licensing (CDDL vs GPL) prevents mainline Linux inclusion.
- **Btrfs:** Google, Facebook, SUSE use it at scale. Has had a long reputation for data-loss bugs that is now (2024+) much improved. The default on Fedora Workstation since 2021.
- **bcachefs:** Newer, in mainline Linux since 6.7. Promising CoW design that learns from ZFS and Btrfs.
- **APFS:** Apple's CoW filesystem since macOS 10.13. Snapshots enable Time Machine's fast backups.

**Interview insight:** Understanding CoW tradeoffs is essential for modern storage engineering. A candidate who can articulate why CoW enables snapshots *and* why it hurts write performance shows the balanced view.

### Q6. What is the difference between hard links and symbolic links?

**Answer:**

**Hard link:** A second directory entry pointing to the same inode. From the filesystem's perspective, the two names are indistinguishable — both point to the same bytes, same permissions, same everything.

```
$ ls -i file1 file2
12345 file1
12345 file2    # same inode number
```

**Symbolic link (symlink):** A special file whose contents are a path string. When you follow the symlink, the OS reads the string and navigates to that path.

```
$ ls -l
lrwxr-xr-x  file2 -> file1    # symlink pointing at "file1"
```

**Key differences:**

| Property | Hard link | Symlink |
|---|---|---|
| Target type | Inode (via number) | Path (string) |
| Filesystem scope | Same filesystem only | Any path, including across filesystems |
| Target for directories | Forbidden (except `.` and `..`) | Allowed |
| Broken links | Impossible (link count prevents deletion) | Common (target can be deleted or renamed) |
| Renaming target | Still works (inode unchanged) | Breaks (symlink still points at old path) |
| Storage | Just a directory entry | Small file holding the path |

**Hard links:**

- **Link count:** Every inode tracks its link count. Deleting one of the links decrements; only when the count reaches zero and no open handles remain is the file actually freed.
- **Cannot cross filesystems.** Because the link is an inode reference, and inode numbers are only unique within their own filesystem.
- **Cannot link directories.** Allowed once, but causes cycles in the directory graph that break `find` and most tools. Forbidden by modern filesystems.

**Symlinks:**

- **Target can be anything** — absolute path, relative path, nonexistent file, another symlink (up to `MAXSYMLINKS` chain).
- **Broken symlinks** are symlinks whose targets don't exist. They look like dangling files in `ls -l` with red text. Many tools treat them as errors.
- **Dereferencing vs not:** Some commands (`ls`, `cp`) follow symlinks by default; some (`rm`) don't. The distinction is important — `rm` of a symlink removes the link, not the target, while `cat` of a symlink reads the target.

**Common use cases:**

- **Hard link:** Deduplication (rsnapshot, cp --link), filesystem internals (`/dev` on some systems).
- **Symlink:** Versioning (`/opt/myapp/current -> /opt/myapp/v2.5`), library versioning (`libfoo.so -> libfoo.so.1.2.3`), configuration aliases.

**Interview gotcha:** If you hard-link a file, then edit the "original", the hard-link shows the new contents too — because both names are the same file. This often surprises people who think of them as "copies".

**Security implication:** Symlinks can be used for TOCTOU attacks (Time Of Check / Time Of Use). A program checks a file's safety, then a malicious process replaces the file with a symlink to somewhere sensitive. Secure code uses `O_NOFOLLOW` to forbid following symlinks during open, or uses `openat` + `O_PATH` for safe relative path resolution.

---

## Advanced

### Q7. How does ext4 use delayed allocation, and what performance vs durability trade-off does it create?

**Answer:**

**Delayed allocation:** The filesystem does not assign physical disk blocks to written data until the data is actually flushed to disk. Instead, it holds the dirty pages in the page cache as "unallocated".

**Why this helps:**

1. **Better extent allocation.** By the time the data is finally written, the filesystem knows the full size of the write (or at least has a better estimate than at the time of the first `write()` call). It can allocate a single large extent instead of many small ones.

2. **Reduced fragmentation.** Small appending writes that would otherwise allocate scattered blocks can be batched into contiguous allocations.

3. **Avoided allocation for transient files.** If a file is written and then deleted before writeback fires (temp files, build artifacts), no allocation happens at all. Filesystem metadata stays untouched.

4. **Performance.** Allocation is expensive (finding free blocks, updating free-space metadata). Delaying it amortises the cost across many writes.

**The trade-off:**

The data exists only in the page cache, not on disk, until writeback. A crash between `write()` and writeback loses the data — the file might exist but be size-0, or size-N with no data blocks, depending on when the crash hits.

**The controversial case — 2009 ext4 "data loss" complaints:**

Applications that did:
```c
fd = open("file", O_CREAT|O_TRUNC|O_WRONLY);
write(fd, data, size);
close(fd);
```
without calling `fsync` would lose data on crash because the data was in delayed-allocation state. On ext3 (which didn't have delayed allocation and flushed on close implicitly), the same pattern worked because ext3's writeback was earlier. Users upgraded to ext4 and saw their configuration files disappear after crashes.

**The fix — "auto_da_alloc":** ext4 was patched so that:
1. If a file is renamed over an existing file (a common "atomic update" pattern), the new data is flushed before the rename.
2. If a file is replaced (truncate + write + close), the data is flushed on close.

These heuristics restored ext3-like behaviour for the common unsafe patterns, at the cost of losing some of delayed allocation's performance benefits.

**Durable update pattern:**

The correct application pattern, which works regardless of filesystem:

```c
fd = open("file.tmp", O_CREAT|O_TRUNC|O_WRONLY);
write(fd, data, size);
fsync(fd);          // data on disk
close(fd);
rename("file.tmp", "file");   // atomic rename
// fsync the parent directory to ensure the rename is durable:
dir_fd = open(".", O_RDONLY);
fsync(dir_fd);
close(dir_fd);
```

Now the file is either fully old or fully new — never partial — even across crashes.

**Interview insight:** This is a classic "POSIX is not enough for durability" problem. A candidate who knows the temp-file + fsync + rename + fsync-directory pattern is in the top tier of systems knowledge.

### Q8. Describe XFS's allocation groups and how they provide scalability.

**Answer:**

**XFS** was designed by SGI in 1993 for IRIX, targeting petabyte-scale filesystems (at a time when terabytes were barely conceivable). Its scalability comes from partitioning the filesystem into **allocation groups (AGs)**.

**Allocation groups:**

An XFS filesystem is divided into a small number of roughly equal-size regions, called allocation groups. Each AG has its own:

- **Free space management** — B+tree of free extents, indexed by size and by start block.
- **Inode allocation** — B+tree of allocated inodes.
- **Inode allocation ranges** — tracks which inode numbers are in use.

Typical XFS filesystems have 4–32 AGs. A 1 TB filesystem might have 4 AGs of 256 GB each; a 1 PB filesystem might have 32 AGs of 32 TB each.

**Parallelism:**

Because each AG has its own locks and its own metadata, allocations to different AGs can proceed in parallel without contention. A thread writing a file that's allocated in AG 3 doesn't block a thread writing a file in AG 7.

This gives XFS excellent scalability on multi-CPU systems — a crucial property for the workstation and server workloads of the 1990s and still important today.

**Inode allocation:**

Inodes are allocated dynamically (unlike ext2/3/4 which reserves a fixed number at mkfs). When an AG needs more inodes, it allocates a chunk of 64 inodes at once and carves them out.

No inode exhaustion in the ext4 sense — you can always create more files as long as there's free space.

**Why AGs matter for interview context:**

1. **XFS is the default on Red Hat / CentOS from 7+.** It handles the large-file, large-filesystem workloads of modern enterprise storage much better than ext4.

2. **Delayed allocation + extents + AGs = very high write throughput on large files.** XFS can saturate the underlying storage with a single large write workload.

3. **Poor at tiny files and many small writes.** XFS's metadata overhead is higher per-file than ext4. Workloads with billions of tiny files do worse on XFS.

4. **Online defragmentation and resize.** XFS supports online filesystem growth (but not shrink — a notable limitation). `xfs_fsr` defragments the filesystem while it's mounted.

**Comparison to ext4:**

- **Small file workloads:** ext4 is faster (lower per-file overhead).
- **Large file, large filesystem:** XFS is faster and scales better.
- **Database workloads:** roughly equivalent; tuning matters more than choice.
- **Fragmentation:** XFS's delayed allocation + extent allocation is very good; ext4 is good; both are fine in practice.

**Interview insight:** Naming the differences between ext4 and XFS and knowing which is better for which workload is a senior-level signal. Many candidates know "XFS exists"; few can argue when to use it.

### Q9. What is a "b-tree filesystem" and how does Btrfs differ from traditional designs?

**Answer:**

Traditional filesystems (ext4, XFS) organise metadata in a mix of structures: inodes as a flat array, directories as hash tables or linear lists, free blocks in bitmaps or B+trees, etc. Each type of metadata has its own layout.

**Btrfs (B-tree filesystem):** Stores *everything* — inodes, directories, extents, free space, data — in a single unified B-tree keyed by a (type, object_id, offset) tuple. The filesystem is a giant sorted key-value store.

**Advantages:**

1. **Uniform metadata access.** Every lookup is a B-tree traversal. No special cases for "find a free block" vs "find an inode" vs "read a directory".

2. **Scalability.** B-trees scale to billions of items with logarithmic lookup cost. Directories with millions of files work well.

3. **Copy-on-write is natural.** A CoW update allocates a new version of the modified path through the B-tree, updating the root pointer at the end. The rest of the tree is untouched.

4. **Snapshots, subvolumes, reflinks.** All derive from the B-tree model — each is just a different root pointer into the same shared data.

5. **Integrated features.** RAID, checksums, compression, send/receive — all implemented within the B-tree model, not bolted on as separate layers.

**Btrfs-specific features:**

- **Subvolumes:** Independent B-trees that can have their own snapshots, quotas, and mount options. A subvolume is cheap to create — just a new root pointer.
- **Snapshots:** A snapshot is a subvolume that initially shares all its blocks with its parent. Diverges as either side writes.
- **Reflinks:** `cp --reflink` creates a copy that shares blocks with the original via CoW. O(metadata) time, regardless of file size.
- **Send/receive:** Efficient incremental backup using snapshot diffs. `btrfs send | btrfs receive` on the destination.
- **Compression:** zstd, lzo, zlib. Per-file or per-filesystem, transparent.
- **Checksumming:** Every block has a checksum; corruption is detected on read.
- **Built-in RAID:** RAID 0, 1, 10, 5, 6 (though RAID 5/6 is historically buggy — avoid in production).

**Disadvantages:**

- **Fragmentation.** CoW writes scatter data. Btrfs provides `autodefrag` and manual defrag tools but the problem is fundamental.
- **Performance variance.** Steady-state is often slower than ext4 on random writes and small metadata operations.
- **Stability history.** Early Btrfs (2009-2015) had a reputation for data loss. Modern Btrfs (2020+) is much more stable but the reputation lingers.
- **RAID 5/6 bugs.** The "write hole" has been partially addressed but RAID 5/6 is not recommended.
- **Free space fragmentation.** Running a Btrfs filesystem near full can cause severe performance problems.

**Real-world use:**

- **Facebook:** Major Btrfs user; invests in kernel development.
- **SUSE / openSUSE:** Default filesystem for Tumbleweed and SLE.
- **Fedora Workstation:** Default from F33 (2020+).
- **Synology NAS:** Uses Btrfs for checksum integrity.

**ZFS comparison:** ZFS is an older CoW filesystem with similar goals but more stable RAID, different licensing (CDDL vs GPL), and different design choices. Both aim for "no more fsck, no more silent corruption".

**Interview insight:** Btrfs vs ext4 is a balanced trade-off — not "one is better". Btrfs wins on features and integrity; ext4 wins on performance and maturity. A candidate who can articulate this rather than picking a side shows good judgement.

### Q10. Describe what "fsync the directory" means and when it's necessary.

**Answer:**

`fsync(directory_fd)` flushes a directory's metadata to disk. You need it when you have created, renamed, or deleted a file in that directory and want the filesystem entry change itself to be durable.

**The common confusion:**

Application writes file, calls `fsync(file_fd)`, assumes everything is durable. But actually:

1. The file's contents are on disk (good, thanks to fsync).
2. The file's inode is updated and on disk.
3. **The directory entry pointing at that inode may still only be in the page cache**.

If the system crashes at this point, the file is there but the directory doesn't know about it — effectively, the file is orphaned (garbage-collected on next mount, or found by fsck).

**Example — "safe write" with rename:**

```c
fd = open("file.tmp", O_CREAT|O_WRONLY);
write(fd, data, size);
fsync(fd);                 // (1) data durable
close(fd);
rename("file.tmp", "file"); // (2) atomically replaces
// ...but what if the system crashes now?
```

After step (2), the directory entry for `file` points at the new inode (containing the new data). But the directory's own metadata is still in the page cache. A crash leaves the old directory state on disk — the rename never happened.

The fix:

```c
// After rename, fsync the directory:
dir_fd = open("/path/to/dir", O_RDONLY);
fsync(dir_fd);
close(dir_fd);
```

Now the rename is durable.

**When is directory fsync needed?**

- **After creating a new file** you want to be durable.
- **After renaming** over an existing file (atomic replace pattern).
- **After deleting** a file (if the deletion itself must be durable).
- **Any time the directory entry itself must survive a crash.**

**When is it NOT needed?**

- Modifying an existing file's contents (no directory change).
- Reading — obviously.
- If the application's durability model doesn't care about the file's existence, only its contents.

**POSIX ambiguity:**

POSIX technically doesn't specify whether `fsync(fd)` flushes the directory entry. Linux historically did not; some BSDs did. Modern Linux does some of this via `ext4_sync_file` inclusion of the directory, but relying on it is fragile.

The safe, portable pattern is: always fsync the directory after changing its contents if the change must survive a crash.

**Databases do this:**

All serious databases (Postgres, MySQL, SQLite, etc.) explicitly fsync directories after creating files. This is one of the many things they do to maintain durability guarantees that application code frequently gets wrong.

**Alternative: `renameat2(..., RENAME_EXCHANGE)`** is an atomic swap primitive that avoids some of these race conditions. Still needs directory fsync to be fully durable.

**Interview insight:** Knowing about directory fsync is the difference between "I've used fsync" and "I've actually built a crash-safe application". It's a common gotcha and a strong signal in interviews.
