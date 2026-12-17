---
layout: post
title: "Joblet internals: spill lists, batch add, and 3-bit tags"
tags: [performance]
description: "How Joblet handles unbounded capacity with local-only spill lists, speeds up bulk submissions with batch add, and packs 3-bit tags into pointers for free."
---
A fixed-capacity tree fails or blocks when a burst of work exceeds its resident slots. Joblet solves this without heap allocation by spilling overflow directly through the intrusive `joblet_t` handle itself -- and also supports batch submissions and zero-storage 3-bit tags.

*TL;DR: TODO -- explain local-only spill eviction and FIFO drain under `spill_claim`, partial-win batch `add`, and how 3-bit joblet tags ride in unused alignment bits.*

*Source notes: `joblet/docs/details/spill_list.md`, `joblet/docs/details/batch_add.md`, and `joblet/docs/details/joblet_tags.md`.*

## Overflow without allocation: the spill list

TODO: Explain what happens when all 4,096 resident slots in a subtree are full (or a thread overflows):

* Local-only eviction: overflow joblets chain through their own intrusive `joblet_t` state word into a per-subtree, per-priority lock-free stack.
* FIFO drain lists under `spill_claim` so spilled work drains cleanly without reversing order indefinitely.
* Per-subtree spill counts with lazy masks so the non-spilled hot path pays zero overhead.
* Note that equal-priority spill lists guarantee liveness, not strict ordering.

## Batch add and partial-win reservation

TODO: Walk through the multi-joblet `add` overload (`batch_add.md`):

* Reserve multiple free bits in a leaf in one atomic operation.
* Partial-win reservation when a leaf has fewer free slots than the batch size.
* Why Joblet omits an internal batch cap and lets the caller choose batch sizes.

## Zero-storage 3-bit joblet tags

TODO: Explain `k_joblet_tags = true` (`joblet_tags.md` and `examples/tagged_dispatch/main.cpp`):

* On 64-bit platforms, 8-byte-aligned `joblet_t*` pointers have 3 unused low bits -- enough for up to 8 job kinds with zero dispatch pointer inside each job struct.
* How tags survive both resident tree slots and spill list `m_state` transitions.
* Why `joblet_ptr_t` uses an incomplete pointer type to stay register-passed under the Win64 ABI.
