---
layout: post
title: "Tick phase handling with strict priorities"
tags: [performance]
description: "How to map multi-phase game frame ticks onto Joblet's strict priority levels for automatic look-ahead and periodic render work without phase barriers."
---
Game engines and real-time simulations usually organize each frame into ordered phases: input and physics, gameplay and animation, visibility and render preparation, and background streaming. The traditional solution inserts a hard barrier between phases, which drains all worker threads to idle at every boundary.

*TL;DR: TODO -- show how mapping frame phases to Joblet's 1-to-15 strict priority levels lets workers automatically look ahead to the next phase when the current phase narrows, while keeping critical render work responsive.*

## The problem with hard phase barriers

TODO: Show a classic frame timeline with phase barriers. When the last long task of Phase 1 runs on one core, the other 15 cores sit idle even though ready tasks for Phase 2 are already known.

## Mapping phases to priority bands

TODO: Walk through the pattern from `joblet/examples/tick_phases/main.cpp`:

* Configure a `joblet_tree_t<10>` (or similar priority count up to 15).
* Assign each frame phase a priority band (for example, Phase 1 = priorities 1-3, Phase 2 = priorities 4-6, Phase 3 = priorities 7-9), reserving priority `0` for urgent render or audio tasks.
* As soon as a Phase 1 task spawns follow-up work for Phase 2 or Phase 3, it adds it directly to the tree at the lower priority band.

## Automatic look-ahead without barriers

TODO: Explain what happens automatically:

* While Phase 1 has parallel work, every worker runs Phase 1 because its priority is strictly higher.
* When Phase 1 narrows down to its last few tasks, idle workers descend the tree and immediately start ready Phase 2 work -- zero barrier stalls, zero extra synchronization code.
* If a Phase 1 task spawns more Phase 1 work, workers pick it up before any further Phase 2 work.

## Protecting render and background work

TODO: Show how priority `0` preempts phase work cooperatively (via `contains_below` or between short tasks), and how `boost_n` or `k_starved_removal_period` ensures background work still makes steady progress across frames.
