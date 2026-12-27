# linux-cpp-training

A seven-week, hands-on path from application developer to Linux systems programmer, written in modern C++ and C.
Each exercise is a small real program plus a short write-up that explains, with measured numbers, what the kernel did underneath.

All code here is written from scratch for this repo.

## Schedule

| Week | Dates | Topic |
| --- | --- | --- |
| 0 | Dec 25 – Dec 29, 2026 | Environment: CMake, GoogleTest, gdb, strace |
| 1 | Dec 30 – Jan 3 | Modern C++: RAII, move semantics, smart pointers, STL |
| 2 | Jan 4 – Jan 10 | Linux system programming: processes, file descriptors, pipes, signals |
| 3 | Jan 11 – Jan 17 | Concurrency: threads, locks, atomics, the memory model |
| 4 | Jan 18 – Jan 24 | Networking and tooling: sockets, epoll, perf, sanitizers |
| 5 | Jan 25 – Jan 31 | OS internals: virtual memory, page cache, scheduling, system calls |
| 6 | Feb 1 – Feb 7 | Kernel modules and a character device driver (in QEMU) |
| 7 | Feb 8 – Feb 14 | Platform drivers, device tree, interrupts |

## Repository layout

```
.
├── README.md
├── docs/
│   └── exercise-template.md
├── week0-setup/
├── week1-modern-cpp/
│   └── 01-where-objects-live/
├── week2-linux-sysprog/
│   ├── 02-own-cp/
│   ├── 03-mini-shell/
│   └── 04-signals/
├── week3-concurrency/
│   ├── 05-false-sharing/
│   └── 06-mutex-vs-spinlock/
├── week4-networking/
│   └── 07-epoll-echo-server/
├── week5-os-internals/
│   ├── 08-page-cache/
│   ├── 09-fork-cow/
│   └── 10-mmap-vs-read/
├── week6-kernel-modules/
│   └── 11-trace-your-driver/
└── week7-drivers/
    └── 12-interrupts/
```

Each exercise folder holds its source, a `CMakeLists.txt` (or a kernel `Makefile`), and a `README.md` written from `docs/exercise-template.md`.

## How work is submitted

1. Each exercise has a GitHub issue with the goal, what to build, what to measure, and the questions to answer.
2. Work on one branch per exercise, branched off `main` and named after the folder, for example `ex/02-own-cp`. Week 0 uses `ex/00-setup`. Each issue names its branch.
3. Open a pull request that closes the issue. The exercise README must include the measured numbers and the explanation.
4. The pull request is reviewed in English before merging.

## Environment

- Ubuntu 24.04 (VM or WSL2; kernel work in weeks 6–7 runs in QEMU)
- GCC or Clang with C++20, CMake 3.20+, GoogleTest
- gdb, strace, perf, valgrind, AddressSanitizer, ThreadSanitizer

## References

- The Linux Programming Interface — https://man7.org/tlpi/
- Operating Systems: Three Easy Pieces — https://pages.cs.wisc.edu/~remzi/OSTEP/
- Beej's Guide to Network Programming — https://beej.us/guide/bgnet/
- The Linux Kernel Module Programming Guide — https://sysprog21.github.io/lkmpg/
- Bootlin Linux kernel training slides — https://bootlin.com/doc/training/linux-kernel/linux-kernel-slides.pdf
