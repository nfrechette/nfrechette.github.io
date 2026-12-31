---
layout: post
title: "Joblet internals: free mask invariant and per-thread entry cache"
tags: [concurrency]
description: "How Joblet allocates resident tree slots without a heap allocator using hierarchical free masks, allocation hints, and per-context add and release caches."
---
Joblet performs zero heap allocations in the core tree. Instead, every subtree owns a fixed pool of 4,096 resident slots across 64 leaves, managed lock-free with hierarchical free masks and a per-thread entry cache.

*TL;DR: TODO -- explain leaf and subtree free masks, the allocation hint with direct probe, per-context add and release caches, aliased co-residency, and why contexts must flush before tree destruction.*

*Source notes: `joblet/docs/details/free_mask_invariant.md` and `joblet/docs/details/free_entry_cache.md`.*

## The free mask invariant

TODO: Explain the dual of the work mask: each leaf has a 64-bit free mask, each subtree has a 64-bit free-leaf mask, and the root has a free-subtree mask for remote borrows when a local subtree fills up.

## Allocation hint and direct probe

TODO: Explain how each `thread_context_t` tracks an allocation hint so `add` probes its hot leaf directly instead of descending from the subtree mask on every allocation.

## Per-context add cache and release cache

TODO: Explain why touching the leaf free mask on every single `add` and `try_remove` still costs too many atomics:

* Each `thread_context_t` keeps a local **add cache** (pre-reserved free slots ready for immediate `add`) and **release cache** (freed slots held locally before batch-returning to the leaf free mask).
* Local transfers between release cache and add cache cost zero atomics.
* Compare pointer versus index encoding in the cache.

## Aliased co-residency and mixed-priority steals

TODO: Explain what happens when a worker steals from another thread's leaf and holds or returns slots across subtrees, and why `context.flush()` returns cached free entries before reading stats, parking indefinitely, or destroying the tree.
