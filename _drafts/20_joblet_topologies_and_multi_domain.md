---
layout: post
title: "Joblet internals: scaling topologies from 1 to 4,096 subtrees"
tags: [performance]
description: "How Joblet's compile-time topologies adapt from a two-level single-subtree tree to a four-level multi-domain tree spanning 4,096 subtrees across 64 domains."
---
A mobile phone with 3 performance cores, a desktop with 32 threads, and a dual-socket server with 384 threads do not have the same hardware shape. Joblet lets you select the tree depth at compile time through `k_topology` without changing your task code.

*TL;DR: TODO -- compare Joblet's three topologies (`single_subtree`, `single_domain`, and `multi_domain`), explain the 4-level domain protocol for up to 4,096 subtrees, and cover root-scan load-chain optimizations.*

*Source notes: `joblet/docs/details/single_subtree_tree.md` and `joblet/docs/details/multi_domain_tree.md`.*

## `single_subtree`: two levels for low-core or single-consumer workloads

TODO: Explain `single_subtree` (leaf + subtree, no root masks):

* Eliminates root-level loads and stores completely.
* Ideal for embedded/low-core pools, single-consumer pipelines, or dedicated subsystems that do not need per-thread subtrees.

## `single_domain`: three levels for up to 64 threads

TODO: Recap the default 3-level topology (leaf -> subtree -> root), supporting up to 64 worker subtrees (up to 262,144 resident slots before spill). Fits nearly all mobile, console, and desktop CPUs.

## `multi_domain`: four levels for hundreds of cores and cache clusters

TODO: Walk through `multi_domain` (`multi_domain_tree.md` and `examples/tree_of_domains/main.cpp`):

* Up to 64 domains, each holding 1 to 64 subtrees (up to **4,096** subtrees total).
* Two reasons to use `multi_domain`: machines with more than 64 threads, or grouping subtrees by L3 cache cluster / CCX / NUMA node even below 64 threads.
* Protocol rules for bottom-up publishing and top-down clearing across four levels.
* Root-scan load-chain optimizations that keep the extra level fast.
* Domain-level steal masks so workers drain their local domain before touching another socket.
