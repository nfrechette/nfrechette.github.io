---
layout: post
title: "Task scheduling with Work Contracts"
tags: [concurrency]
description: "How Work Contracts replace flat queues with a counter-based signal tree, where the design scales, and its trade-offs under contention."
---
In the previous post, we saw how flat queue designs behave under contention and why idle threads pay `O(T)` empty-queue scans. [Work Contracts](https://github.com/buildingcpp/work_contract) (presented at [CppCon](https://www.youtube.com/watch?v=oj-_vpZNMVw)) take a different path: they replace flat queues with a concurrent signal tree so workers find work in logarithmic time.

*TL;DR: TODO -- explain how Work Contracts and `signal_tree` work, show where counter-based trees scale and where they lose ground (dirty root counters, fixed capacity, `std::function` dispatch, and no priorities), and note why the published scalability chart measures `signal_set` alone rather than `work_contract_group`.*

## How the signal tree works

TODO: Walk through `signal_tree` / `signal_set` and `work_contract_group`:

* Binary tree of atomic counters over a fixed set of contract slots.
* Workers descend from the root toward nonzero subtrees to select a signaled contract, and signal upward when a contract becomes ready.
* Compare this logarithmic search against the `O(T)` linear neighbor scan from per-thread queues.

## What Work Contracts get right

TODO: Cover the main strengths of the design:

* **Logarithmic discovery:** Idle threads skip empty branches instead of probing every queue.
* **No per-thread queue assignment required:** Workers descend a shared structure to find ready work.
* **Explicit contract lifecycle:** Long-lived contracts represent recurring work rather than allocating a new task object for every run.

## Trade-offs and limits under load

TODO: Cover the drawbacks that show up in real-time workloads:

* **Dirty root counters:** Counters mutate on every add and remove, not only on empty `<->` non-empty transitions, so the root stays hot under contention.
* **Fixed capacity:** The tree size is fixed up front; once full, new contracts cannot be added.
* **Indirect dispatch through `std::function`:** Adds indirection and type-erasure overhead to every run.
* **No priority support:** All contracts share one priority level.

## A note on the published scalability chart

TODO: Clarify what the published near-linear Work Contracts chart actually measures:

* It benchmarks `signal_set<0>` set+select of a bare integer (no contract state machine and no dispatch) over **262,144** slots (**4,096** independent one-word trees) on 16 pinned cores.
* The `work_contract_group` benchmark driver uses **8,192** contracts (**128** trees) -- a **32x** smaller population.
* At smaller populations, hint-drift separation degrades and scaling drops.

## What is still missing

TODO: Even with logarithmic discovery in a concurrent tree, Work Contracts still have no priority levels. In the next post, we will see what happens when a scheduler must enforce strict user-space priorities.
