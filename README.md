# Operating Systems — Interview Preparation

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Subject: Operating Systems](https://img.shields.io/badge/Subject-Operating%20Systems-blue)](https://en.wikipedia.org/wiki/Operating_system)

## Overview

This repository provides interview preparation material for operating systems, focused on the level of detail expected in systems, kernel, and infrastructure engineering interviews. The content covers classical OS topics (processes, scheduling, memory management, filesystems) with a modern bias toward Linux internals, NUMA-aware design, and high-performance I/O.

The material favours specific mechanisms and measurable behaviours over abstract principles. Worked problems focus on quantitative reasoning: latency budgets, throughput analysis, and cache/TLB interactions.

## Table of Contents

- [01 Processes and Threads](#01-processes-and-threads)
- [02 Synchronisation](#02-synchronisation)
- [03 Memory Management](#03-memory-management)
- [04 I/O and Filesystems](#04-io-and-filesystems)
- [05 Quizzes](#05-quizzes)
- [How to Use](#how-to-use)
- [Related Repositories](#related-repositories)
- [Contributing](#contributing)

### 01 Processes and Threads

Process abstraction, thread models, scheduling, and context switching.

- `processes_and_threads.md` — Process vs thread, address space, fork/exec, kernel vs user threads
- `scheduling.md` — Scheduler classes, CFS, run queues, load balancing, priority inheritance
- `context_switch.md` — Context switch mechanics, cost, TLB flushes, cache effects
- `worked_problems/` — Problems on scheduler fairness and context-switch cost

### 02 Synchronisation

Locking, atomic operations, and lock-free algorithms.

- `locks_and_atomics.md` — Spinlocks, mutexes, futex, compare-and-swap, memory barriers
- `deadlock_and_livelock.md` — Detection, prevention, priority inversion, lock ordering
- `lock_free_patterns.md` — Lock-free queues, RCU, hazard pointers, ABA problem
- `worked_problems/` — Problems on contention scaling and producer-consumer throughput

### 03 Memory Management

Paging, allocators, and memory pressure handling.

- `virtual_memory.md` — Paging, demand paging, copy-on-write, shared mappings
- `allocators.md` — Buddy allocator, slab, SLUB, malloc implementations, fragmentation
- `oom_and_reclaim.md` — Page reclaim, LRU lists, swapping, OOM killer, cgroup memory

### 04 I/O and Filesystems

Block I/O, filesystem design, and modern high-performance I/O.

- `block_io_and_schedulers.md` — Block layer, I/O schedulers, multi-queue, NVMe
- `filesystems.md` — VFS, inode layer, journaling, ext4, XFS, Btrfs, ZFS
- `modern_io.md` — io_uring, SPDK, zero-copy, direct I/O, fsync semantics

### 05 Quizzes

Self-assessment quizzes covering each major topic area.

- `quiz_processes_and_threads.md` — Scheduling, context switch, thread models
- `quiz_synchronisation.md` — Locks, atomics, lock-free
- `quiz_memory_and_io.md` — Memory management, filesystems, modern I/O

## How to Use

This repository is structured as a progressive OS interview course:

1. **Start with processes and threads.** These are the most commonly-asked fundamentals and underpin everything else.

2. **Synchronisation is where many candidates stumble.** Make sure you can reason about locks, atomics, and the memory model before tackling kernel code.

3. **Memory management ties back to computer architecture.** Review `Interview_Computer_Architecture/03_memory_hierarchy/virtual_memory_and_tlbs.md` for the hardware angle.

4. **I/O is where modern performance is won or lost.** io_uring, NVMe, and asynchronous filesystems are increasingly central to systems interviews.

5. **Use the quizzes to identify weak areas** and return to the relevant section.

## Related Repositories

- **[Interview_Computer_Architecture](https://github.com/BrendanJamesLynskey/Interview_Computer_Architecture)** — Hardware foundations (memory hierarchy, coherence) that shape OS design
- **[Interview_Embedded_Systems](https://github.com/BrendanJamesLynskey/Interview_Embedded_Systems)** — RTOS and embedded OS concepts
- **[Interview_C](https://github.com/BrendanJamesLynskey/Interview_C)** — The language of kernels and system programming
- **[Interview_Security_Engineering](https://github.com/BrendanJamesLynskey/Interview_Security_Engineering)** — OS security, capabilities, sandboxing

## Contributing

Contributions are welcome. Please ensure:

1. Content is technically accurate and clearly explained
2. Examples reference real Linux/BSD/Windows behaviour where applicable
3. Code snippets compile and behave as described
4. Quiz questions reflect realistic interview scenarios

For significant additions, please open an issue first to discuss scope and approach.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
