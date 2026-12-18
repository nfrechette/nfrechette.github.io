---
layout: post
title: "Joblet internals: starvation defense with priority boost and starved removal"
tags: [performance]
description: "How Joblet prevents low-priority starvation under strict priority with zero hot-path overhead using heartbeat priority boost and periodic starved removal."
---
Strict priority is a double-edged sword: if high-priority tasks arrive continuously, lower-priority tasks may never run. Many schedulers solve this with timestamps or aging counters checked on every pop, which slows down the hot path for everyone. Joblet keeps the hot path clean and offers three opt-in starvation defenses.

*TL;DR: TODO -- explain cooperative yielding via `contains_below`, heartbeat-driven `boost_n` (in-place entry boost, flat sweep, spilled-first turns), and opt-in worker-side `k_starved_removal_period`.*

*Source notes: `joblet/docs/details/boost.md` and `joblet/docs/details/starved_removal.md`.*

## Cooperative yielding with `contains_below`

TODO: Explain how a long-running low-priority task can poll `tree.contains_below(priority)` -- a single cheap root-mask read -- to check whether higher-priority work has arrived and yield cooperatively.

## Heartbeat-driven priority boost (`boost_n`)

TODO: Walk through `boost.md` and `examples/boost_heartbeat/main.cpp`:

* A dedicated heartbeat thread (or periodic frame tick) calls `boost_n` using a `joblet_boost_context_t`.
* Each boosted joblet moves up one priority level at a time, and **never into priority `0`** (so urgent realtime tasks stay strictly protected).
* In-place entry boost: how Joblet flips priority mask bits in place without moving the joblet pointer out of its slot.
* Flat entry-order sweep, spilled-first turns, and the overflow sweep tail.
* Note why 1-priority and 2-priority trees omit `boost_n`.

## Worker-side periodic starved removal

TODO: Walk through `starved_removal.md`:

* Enable `k_starved_removal_period` in `joblet_tree_settings_t` when you do not want a separate heartbeat thread.
* Whenever priority `0` is empty, workers periodically serve one lower-priority item using per-priority cursors and store alternation.
* Priority-0 protection: priority `0` work always runs first.
