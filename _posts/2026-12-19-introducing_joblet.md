---
layout: post
title: "Introducing Joblet"
tags: [concurrency, releases]
description: "Joblet is a portable, header-only C++20 lock-free task scheduler built on a concurrent tree with strict user-space priorities and zero core allocation."
image: /public/joblet/joblet_banner.jpg
twitter:
  card: summary_large_image
---
I am happy to unveil a new open source C++20 library: [Joblet](https://github.com/nfrechette/joblet) ([MIT license](https://github.com/nfrechette/joblet/blob/main/LICENSE)). Joblet is a portable, header-only, lock-free task scheduler for real-time applications on 64-bit platforms.

*TL;DR: Most task schedulers use concurrent queues, which struggle to scale to high core counts, especially once you add strict user-space priorities. Inspired by the CppCon talk on Work Contracts, I built a novel lock-free concurrent tree that keeps the hot path small and flat. Joblet is 100% header-only C++20 with zero runtime dependencies and zero core heap allocation. On a 32-thread AMD Zen+ desktop, it reaches **1.36B ops/sec** at steady state, beats a per-priority oneTBB queue baseline by up to **75x**, and cuts oversubscription latency by **73.5x**.*

![Joblet banner](/public/joblet/joblet_banner.jpg){: width="1344" height="756"}

## Why I built a new task scheduler

I have been interested in user-space task schedulers ever since I first worked with the [PlayStation 3](https://en.wikipedia.org/wiki/Cell_(processor)) and its unusual CPU topology. Although that hardware was uniquely exotic, modern processors now also have [heterogeneous topologies](https://en.wikipedia.org/wiki/ARM_big.LITTLE) with a mix of slow, mid, and fast cores that must all work together. At the same time, [server hardware](https://en.wikipedia.org/wiki/Epyc) now ships with hundreds of cores per socket. When every worker scans per-thread, per-priority queues or contends on shared state across cache clusters, overhead grows with core count -- as the benchmarks below show, a queue-per-priority baseline already collapses at 32 threads.

When I surveyed the state of the art in user-space task schedulers, almost every production system relied on concurrent queues or work-steal deques. Those designs work well at low core counts and with a single priority level. However, I was not happy with how they scaled as core counts grew, especially when a real-time application requires strict user-space task priorities (something quite common in video games and realtime applications).

With one queue per thread and one queue per priority, an idle worker must scan across threads and priorities to find work. That linear scan hurts throughput, amplifies cache-line contention, and breaks down under heavy oversubscription or bursty producer-consumer handoffs.

The [CppCon talk](https://www.youtube.com/watch?v=oj-_vpZNMVw) on [Work Contracts](https://github.com/buildingcpp/work_contract) pointed me in a different direction. The author had the right insight: replace flat queues with a concurrent tree so that workers find work in logarithmic time. However, when I studied the Work Contracts design in detail, I found several drawbacks across common real-time workloads -- fixed capacity, dirty root counters under load, no priority support, and indirect dispatch through `std::function`. We will dive into those trade-offs in a future post.

I was also inspired by a [ClickHouse blog post](https://clickhouse.com/blog/silk-fiber-runtime-for-clickhouse) on their [Silk](https://github.com/ClickHouse/silk) fiber library and how it treats CPU topology as a first-class input to work steals, so workers prefer nearby cores before they cross cache clusters or NUMA nodes.

I decided to test a novel form of concurrent tree that keeps the best part of the tree idea while it solves those drawbacks. The experiment worked far better than I anticipated, and it grew into Joblet. Finally, I wrote the library to put maximum control in user hands through the API: instead of a closed runtime that hides policy, Joblet lets your application control memory placement, thread pools, steal order, wake behavior, and dispatch.

To share what I learned along the way, I will start a [new blog post series on user-space task schedulers]({% post_url 2026-12-25-task_scheduling_toc %}). The series will cover the fundamentals of user-space task dispatch, compare the major designs in the field, and explain how the Joblet tree works in detail.

## Core concepts

Joblet follows a strict separation of concerns: **Joblet schedules work, and your application runs it.**

* **Intrusive handles with zero payload:** Each `joblet_t` stores a single internal state word (8 bytes). It carries no payload, no callback, no `std::function`, and no allocator hook. You embed `joblet_t` in your own job type (as a base class or as a data member), add it to a `joblet_tree_t`, and invoke it yourself when `try_remove` returns its pointer.
* **Zero core allocation:** The tree owns no threads, no mutexes, and no heap memory. Your application controls job memory, thread pools, sleep and wake policy, and dispatch. You can even construct the tree inside a caller-owned buffer because `calculate_size` is `constexpr`.
* **Strict user-space priorities (1 to 15):** You select the priority count at compile time as a template argument. Each tree level stores hierarchical 64-bit bitmasks -- one mask per priority -- so a worker inspects the root masks and descends directly to the highest-priority work instead of a linear scan across queues.
* **Bounded starvation with no hot-path penalty:** Strict priority can starve low-priority work if high-priority tasks arrive without pause. Joblet gives you three ways to bound starvation without overhead on the hot path: long tasks can poll `contains_below` to yield cooperatively, a heartbeat thread can call `boost_n` to raise older work one priority level at a time, or you can enable `k_starved_removal_period` to serve lower priorities periodically.
* **Cache-aware topology and steal control:** The default single-domain topology supports up to **64** subtrees (one per logical core). A multi-domain topology scales up to **4,096** subtrees grouped into **64** domains for high-core-count machines and multi-cluster CPUs. Callers can steer steals with bitmasks to prefer an SMT sibling or the same L3 cache cluster before a remote steal.

## Performance highlights

To test how the tree holds up in practice, I measured Joblet (4 priorities) against four [oneTBB](https://github.com/uxlfoundation/oneTBB) baselines across four real machines: an **AMD Threadripper 2950X** (Zen+, 16 cores / 32 threads, `x86-64-v3`), an **Apple M1 Max** (8 performance cores, ARM64), a **Google Pixel 9** (8 threads, Android ARM64), and an **iPad Pro 2018** (3 threads, iOS ARM64).

The four oneTBB baselines represent the standard ways teams build queue-based schedulers:

* **TBB shared queue:** One concurrent queue shared by all threads. No locality and no priorities.
* **TBB queue per thread:** One concurrent queue per thread with neighbor steal when empty -- the same per-thread queue model that Silk uses. Adds locality, but no priorities.
* **TBB queue per priority:** Four concurrent queues per thread, scanned in strict priority order. This is the closest functional match to Joblet.
* **TBB `task_group`:** Work-steal deques through `task_arena` and `task_group` for fork/join trees. No per-task priorities.

When I started, my main target was to beat the queue-per-priority baseline, because it is the closest functional match. In the end, Joblet goes further: with 4 strict priorities enabled, it matches the queue-per-thread baseline -- which has no priorities at all -- and exceeds it on most core metrics across many platforms and benchmarks.

Here are the key highlights at each machine's full thread count, with empty task payloads (`weight:0` in the benchmark suite) so the numbers isolate pure scheduler overhead:

![Steady-state throughput at full thread count across AMD Zen+, Apple M1 Max, Google Pixel 9, and iPad Pro 2018 comparing Joblet against oneTBB queue baselines](/public/joblet/joblet_steady_state.png){: width="1280" height="780"}

![One producer, N consumers handoff throughput across AMD Zen+, Apple M1 Max, Google Pixel 9, and iPad Pro 2018 comparing Joblet against oneTBB baselines](/public/joblet/joblet_handoff.png){: width="1280" height="630"}

![Oversubscription latency with all threads sharing one unit across AMD Zen+, Apple M1 Max, Google Pixel 9, and iPad Pro 2018 comparing Joblet against TBB queue per thread](/public/joblet/joblet_oversubscription.png){: width="1280" height="600"}

A few results stand out from the broader suite:

* **Priorities stay cheap as core count grows:** On Zen+ at 32 threads ([Zen+ steady-state benchmark](https://github.com/nfrechette/joblet/blob/main/docs/benchmarks/scaling.md#zen-steady-state)), TBB queue per priority peaks at **229M ops/sec** at 16 threads and collapses to **18.0M ops/sec** at 32 threads. Joblet scales cleanly to **1.36B ops/sec** with 4 strict priorities enabled the whole time.
* **Strong mobile and desktop balance:** On Pixel 9 (Android ARM64), Joblet is **2.78x** faster than TBB queue per thread at steady state and **16x to 19x** faster than `TBB task_group` across all four balanced and unbalanced fork/join shapes (**313 to 417 us** vs. **5,491 to 7,914 us**). On M1 Max at 8 threads ([M1 Max fork/join benchmark](https://github.com/nfrechette/joblet/blob/main/docs/benchmarks/fork_join.md#m1-max-fork-join)), Joblet also beats `TBB task_group` on all four fork/join shapes (**135.7 to 288.2 us** vs. **190.3 to 368.0 us**).
* **Task graphs scale with strict priority:** On Zen+ at 32 threads ([Zen+ task graph benchmark](https://github.com/nfrechette/joblet/blob/main/docs/benchmarks/task_graph.md#zen-shapes)), Joblet traverses a 32,769-node independent task graph in **56.0 us** versus **76.6 us** for TBB queue per thread and **1,695.5 us** for TBB queue per priority (**30.3x** faster). On balanced fork/join (`b=8`, [Zen+ fork/join benchmark](https://github.com/nfrechette/joblet/blob/main/docs/benchmarks/fork_join.md#zen-fork-join)), Joblet finishes in **517.7 us** versus **609.4 us** for `TBB task_group` and **8,018.4 us** for TBB queue per priority (**15.5x** faster).
* **Zero starvation:** Across all four machines, Joblet reaches **100%** fairness coverage with zero starved benchmark rows ([fairness benchmarks](https://github.com/nfrechette/joblet/blob/main/docs/benchmarks/fairness.md) and [starvation benchmarks](https://github.com/nfrechette/joblet/blob/main/docs/benchmarks/starvation.md)).

## Easy to integrate

I designed Joblet so that you can add it to your engine or codebase with minimal effort:

* **100% header-only C++20:** Add `includes/` to your include path or link `joblet::joblet` in CMake. When you consume Joblet as a CMake subproject, all tests, examples, and optional targets stay off by default.
* **Zero runtime dependencies:** The core headers rely only on standard C++20 `<bit>` and lock-free 64-bit `std::atomic`. You do not need any of the `external/` submodules to build or ship Joblet.
* **Portable across 64-bit platforms:** Continuous integration tests Linux (`x64` and `ARM64`), macOS (`ARM64`), Windows (`x64` with MSVC and `clang-cl`), and Android (`ARM64`), plus TSan, ASan, UBSan, and [GenMC](https://github.com/MPI-SWS/genmc) RC11 model checks.
* **Fast compile times and multi-ISA dispatch when you need them:** Large projects can enable `JOBLET_EXTERN_TEMPLATE` to instantiate each tree type once per binary while hot entry points (`add` and `try_remove`) stay inline in the header. For Android `ARM64` and baseline `x86-64` binaries that must run on old CPUs and still use LSE atomics, RCpc loads, or BMI1/BMI2 on modern cores, an optional compiled target (`joblet::dispatch`) adds load-time ISA dispatch.

In CMake, integration takes two lines:

```cmake
add_subdirectory(external/joblet)
target_link_libraries(my_app PRIVATE joblet::joblet)
```

In C++, a minimal dispatch loop looks like this:

```cpp
#include <joblet/joblet_tree.h>

struct my_job_t : joblet::joblet_t
{
    void (*fn)(my_job_t*) = nullptr;
};

using tree_t = joblet::joblet_tree_t<4>;        // 4 priorities: 0 (highest) to 3 (lowest)
using context_t = tree_t::thread_context_t;

tree_t tree(num_threads);                       // one subtree per worker thread
context_t context;                              // one context per thread, never shared
context.initialize(tree);

my_job_t job;
job.fn = [](my_job_t*) { /* run work */ };

tree.add(context, job, uint32_t(joblet::joblet_priority_t::normal));

while (joblet::joblet_t* next = tree.try_remove(context))
{
    auto* work = static_cast<my_job_t*>(next);
    work->fn(work);
}

context.flush();                                // return cached free entries before tree destruction
```

The repository includes [**13** single-file runnable examples](https://github.com/nfrechette/joblet/tree/main/examples) that cover function-pointer, vtable, member, and tagged dispatch, multi-threaded worker pools, lock-free event counts, idle wake, boost heartbeats, topology-aware steal masks, and multi-domain trees.

## Who Joblet is for

Joblet is for teams that build **game engines, real-time simulations, audio and media pipelines, and other latency-sensitive C++20 applications**. If you already control your own thread pool, job memory, and execution model -- and you want a fast, lock-free, cross-platform scheduler with strict user-space priorities -- Joblet fits directly into your architecture without a heavy runtime.

On the other hand, Joblet is not an all-in-one task runtime. It does not manage OS threads, hide closures behind `std::function`, or provide a high-level `parallel_for` or task-graph DSL. It is the scheduler core underneath that layer, built to stay minimal so your engine keeps full control.

## What comes next

The library is live today at [github.com/nfrechette/joblet](https://github.com/nfrechette/joblet), and the documentation site lives at [nfrechette.github.io/joblet](https://nfrechette.github.io/joblet/). Try it out, read the [integration guide](https://github.com/nfrechette/joblet/blob/main/docs/integration.md), the [examples](https://github.com/nfrechette/joblet/blob/main/examples/README.md), and the [benchmark docs](https://github.com/nfrechette/joblet/blob/main/docs/benchmark.md), and [open an issue](https://github.com/nfrechette/joblet/issues) if you find a bug or have a workload you want to test.

In the [new series on user-space task schedulers]({% post_url 2026-12-25-task_scheduling_toc %}), I will start from the basics, examine how concurrent queues and Work Contracts behave under load, and then break down the exact data structures, bitmasks, and memory-order invariants that make Joblet fast.
