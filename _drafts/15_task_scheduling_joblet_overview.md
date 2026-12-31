---
layout: post
title: "How the Joblet tree works at a high level"
tags: [concurrency]
description: "An architectural overview of the lock-free tree behind Joblet: hierarchical 64-bit bitmasks, subtrees, intrusive handles, and caller-owned lifecycles."
---
After we saw why flat per-priority queues struggle at high core counts, we can look at the concurrent tree I designed for [Joblet](https://github.com/nfrechette/joblet).

*TL;DR: TODO -- summarize the three-level (and four-level) 64-bit bitmask tree, how it avoids the drawbacks of Work Contracts, and why separating scheduling from execution keeps the hot path small.*

## Inspiration from Work Contracts -- and what had to change

TODO: Briefly recap [Work Contracts](https://github.com/buildingcpp/work_contract) and link back to the earlier post in this series:

* Right insight: logarithmic tree search replaces linear queue scans.
* Key drawbacks we had to solve: no priority support, fixed capacity that fails when full, dirty root counters updated on every add and remove, and indirect dispatch through `std::function`.

## Tree shape: leaves, subtrees, and root masks

TODO: Walk through the default `single_domain` 3-level layout:

* **Leaf:** Holds 64 joblet slots, one 64-bit work mask per priority (up to 15 priorities), plus one 64-bit free mask -- all fitting cleanly in cache lines.
* **Subtree:** One subtree per worker thread, holding 64 leaves (4,096 resident slots per subtree) plus per-priority subtree work masks and a subtree free mask.
* **Root:** One 64-bit work mask per priority across up to 64 subtrees (each on its own cache line to prevent cross-priority false sharing).
* Mention `single_subtree` (2 levels) and `multi_domain` (4 levels, up to 4,096 subtrees across 64 domains).

## Why bitmasks beat counters

TODO: Contrast signal-tree counters (which mutate on every single add/remove and keep the root dirty) with 64-bit bitmasks (which only flip on empty <-> non-empty transitions). When a subtree already has work, adding or removing locally never touches the root!

## Intrusive zero-payload handles and caller-owned lifecycles

TODO: Explain `joblet_t` (one internal state word, zero payload), `thread_context_t` (one per worker thread, never shared), zero heap allocation in the core, and how the caller chooses function pointers, vtables, member handles, or 3-bit tags.

## Walkthrough of `add` and `try_remove`

TODO: Trace a single `add` (allocate free slot -> write pointer -> publish work mask bottom-up) and a single `try_remove` (check root priority masks -> descend to subtree -> descend to leaf -> reserve bit with `fetch_and` -> return pointer). Reference the upcoming deep-dive posts for each invariant.
