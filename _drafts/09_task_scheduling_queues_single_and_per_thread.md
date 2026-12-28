---
layout: post
title: "Task scheduling with concurrent queues"
tags: [concurrency]
description: "Comparing single shared queues, per-thread queues with neighbor steal (Silk), and work-stealing task pools (oneTBB) as core counts grow."
---
Now that we understand how concurrent queues behave under contention, we can look at how real task schedulers assemble them into a multi-threaded runtime.

*TL;DR: TODO -- compare a single shared queue, one queue per thread with neighbor steal, and work-stealing task pools across steady state, producer-consumer handoff, and oversubscription.*

## Design 1: One shared concurrent queue

TODO: The simplest thread pool: every thread pushes and pops from one global MPMC queue.

* Pros: Simple, global FIFO order, zero victim search when idle.
* Cons: Single contention bottleneck on head and tail. Cite the Joblet benchmark numbers showing how `TBB shared queue` collapses from 1T to 32T.

## Design 2: One queue per thread with neighbor steal

TODO: Give each worker thread its own MPMC queue. Push and pop locally in the common case; steal from neighbors when empty.

* Reference [ClickHouse Silk](https://github.com/ClickHouse/silk) and its topology-ordered neighbor steal.
* Pros: Linear scaling when every thread has local work, strong cache locality.
* Cons: One-producer, N-consumers handoff still funnels through the producer's queue; oversubscription (N threads on 1 queue) causes severe contention; idle threads must scan `O(T)` neighbor queues.

## Design 3: Work-stealing task pools (`oneTBB`)

TODO: Explain per-thread locked-on-steal task pools (`task_arena` / `task_group` in [oneTBB](https://github.com/uxlfoundation/oneTBB), contrasted with lock-free Chase-Lev deques).

* Pros: LIFO local pop keeps fork/join subtrees hot in cache; random victim selection avoids thief convoys.
* Cons: Assumes transient fork/join graphs (resident tasks that re-add themselves starve others under LIFO); heap allocation and virtual dispatch overhead per task; victim pool locks stall thieves when a victim is preempted.

## What is still missing

TODO: None of these three designs gives us strict per-task user-space priorities without multiplying the number of queues. That leads directly to the next post.
