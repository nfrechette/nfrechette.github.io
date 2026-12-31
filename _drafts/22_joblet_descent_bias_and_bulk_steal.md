---
layout: post
title: "Joblet internals: descent bias, residency bounds, and bulk steal"
tags: [concurrency]
description: "How Joblet spreads workers across leaves with flat-index carry stepping, bounds per-leaf residency for fairness, and arms bulk steals under contention."
---
If every thread always picks the lowest set bit (`ctz`) when it descends a bitmask tree, all thieves collide on leaf 0 and slot 0. Joblet breaks that convoy with a lightweight descent bias, bounds how long any worker camps on one leaf, and switches to bulk steals when contention rises.

*TL;DR: TODO -- explain flat-index bit-lane descent bias, `scan_bit_from` codegen, the per-leaf residency bound (`k_max_leaf_residency`), and contention-armed bulk stealing.*

*Source notes: `joblet/docs/details/descent_bias.md` and `joblet/docs/details/bulk_steal.md`.*

## Why naive lowest-bit selection creates thief convoys

TODO: Show what happens when 31 idle consumers all call `countr_zero` on the same root mask, subtree mask, and leaf mask: everyone races on the exact same bit, failing `fetch_and` and retrying.

## Flat-index descent bias and carry stepping

TODO: Explain Joblet's per-context descent bias (`descent_bias.md`):

* Flat-index bit-lane encoding that advances across slot, leaf, and subtree lanes with simple carry stepping.
* How `scan_bit_from` rotates and scans with minimal instructions on x86 (`rorx`/`tzcnt`) and ARM64 (`ror`/`rbit`/`clz`).

## Bounding leaf residency for 100% fairness

TODO: Explain `k_max_leaf_residency`: why staying in one leaf forever can starve other leaves when tasks re-add themselves, and how a simple residency counter bounds unfairness while keeping cache locality high.

## Contention-armed bulk steal

TODO: Explain `bulk_steal.md`:

* In the uncontended case, stealing one item at a time is fast and avoids moving extra work.
* When a thief hits contention on a remote leaf (or sees high-volume handoff), bulk steal claims a batch of work from the victim leaf in one atomic mask operation and seats the extras into the thief's own local subtree.
* Explain how this transforms one-producer, N-consumers handoff throughput (up to **11x** faster than TBB queue per thread on M1 Max) and how bulk steal interacts with the residency bias.
