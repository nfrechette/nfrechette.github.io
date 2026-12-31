---
layout: post
title: "Joblet internals: single-bit reservation, memory order, and safe parking"
tags: [concurrency]
description: "Why Joblet's fetch_and slot reservations need only acquire memory order, how try_remove guarantees safe thread parking, and how k_idle_wake removes x86 fences."
---
In lock-free code, every unnecessary `seq_cst` or `acq_rel` barrier costs real cycles on both x86 and ARM64 -- yet a single under-synchronized atomic creates a subtle data race. Joblet's memory-order protocol is verified with ThreadSanitizer and GenMC RC11 model checks.

*TL;DR: TODO -- explain why all five `fetch_and` reservation sites need only `acquire` order, prove the exact in-flight miss guarantee for safe worker parking, and introduce the opt-in `k_idle_wake` idle subtree mask.*

*Source notes: `joblet/docs/details/reservation_memory_order.md`, `joblet/docs/details/miss_and_parking_guarantee.md`, and `joblet/docs/details/idle_subtree_mask.md`.*

## Single-bit reservation with `fetch_and`

TODO: Explain how `try_remove` claims a joblet slot by clearing a single bit in a leaf work mask with `fetch_and`. Only one thread can observe the bit transitioning from `1` to `0`.

## Why `acquire` is enough (and `acq_rel` is not needed)

TODO: Walk through all five reservation sites in the tree. Show why the winning thread only needs `acquire` to see the joblet pointer written before the producer's `release` publish, and why no subsequent reader depends on the `fetch_and` releasing anything.

## The miss guarantee and safe event-count parking

TODO: Explain the classic lost-wakeup race when an idle worker goes to sleep on a condition variable or event count. State Joblet's exact in-flight guarantee when `try_remove` returns `nullptr`, walk through the safe event-count parking protocol, and note the extra conditions for masked removal.

## Eliminating external fences on x86 with `k_idle_wake`

TODO: Explain why a standard event count requires a `seq_cst` fence on every `add` on x86, and how Joblet's opt-in `k_idle_wake` per-subtree idle mask lets `add` return a `joblet_idle_mask_t` with zero extra fences while preserving cache-cluster locality on wake (`claim_idle_worker` with `preferred_mask`).
