---
layout: post
title: "Task scheduling with priorities"
tags: [concurrency]
description: "Why user-space task priorities break flat queue designs: one pool per priority, per-priority queues, cooperative yielding, and priority-scan collapse."
---
Real-time applications rarely treat all work as equal. Audio mixing, input handling, frame rendering, asset streaming, and background compression all compete for the same CPU cores. Once a scheduler must enforce task priorities, simple queue layouts hit a wall.

*TL;DR: TODO -- compare OS-thread pools per priority against a single pool with per-priority queues, explain cooperative yielding, and show why scanning `T * P` queues collapses at 32 threads.*

## Why user-space schedulers cannot preempt

TODO: Only the OS kernel can involuntarily preempt a running thread. Explain the two architectural choices this forces on a user-space scheduler.

## Approach 1: One worker pool per priority

TODO: Give each priority its own OS thread pool at a matching OS thread priority.

* Pros: Involuntary preemption and kernel priority-inversion boosts.
* Cons: `P * C` threads for `C` cores causes oversubscription, context switches, cache eviction, and kernel wakeups. OS priority semantics also differ across Windows, Linux, macOS, Android, and iOS.

## Approach 2: One worker pool with per-priority queues

TODO: Match thread count to core count and enforce priorities in user space. Compare the two sub-variants:

* **One shared queue per priority (`P` queues total):** Contends heavily on every priority that carries real load.
* **One queue per priority per thread (`T * P` queues total):** Keeps local work fast at low core counts, but an idle worker or a worker looking for higher-priority work must scan across all `T` threads and `P` priorities.
* Show how `TBB queue per priority` collapses on Zen+ at 32 threads (128 queues to probe) and why even an indexed bitmask (`tbb, queue masked`) still pays shared atomic counters.
* **Hybrid note (oneTBB `task_arena::priority`):** oneTBB shares one global `market` worker pool across arenas with **3** priority levels (`low`, `normal`, `high`), but isolates each arena's task pools. Cover the downsides: no direct cross-arena stealing, global dispatcher migration and leave-policy overhead, duplicated per-arena `arena_slot` / `task_stream` state, no cheap in-place priority boost, and coarse **3**-level granularity.

## Cooperative yielding and starvation

TODO: Explain how long low-priority tasks cooperate with high-priority arrivals by polling a cheap check (like `contains_below`) at safe points, and why strict priority requires an aging or boost mechanism so low-priority work never starves.

## Moving beyond flat queues

TODO: To make strict priority fast at high core counts, we need a data structure that finds the highest-priority available work in `O(log T)` instead of `O(T * P)`. Enter concurrent trees.
