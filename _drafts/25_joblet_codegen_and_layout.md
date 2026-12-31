---
layout: post
title: "Joblet internals: hot-path codegen, tail calls, and cache-line layout"
tags: [concurrency, performance]
description: "The low-level engineering behind Joblet's hot path: frameless tail calls, the 128-byte false-sharing floor, relaxed walks without RCpc, and multi-ISA dispatch."
---
A clean lock-free algorithm gets you most of the way, but at 10 to 20 nanoseconds per operation, compiler codegen, ABI calling conventions, cache-line layout, and target ISA flags can easily double or halve throughput.

*TL;DR: TODO -- cover priority-split descent, the frameless tail-call contract, Win64 argument packing, the 128-byte false-sharing floor, relaxed priority walks on ARMv8.0, and load-time multi-ISA dispatch (`joblet::dispatch`).*

*Source notes: `joblet/docs/details/descent_and_tail_calls.md`, `joblet/docs/details/cache_line_padding.md`, `joblet/docs/details/entry_point_inlining.md`, `joblet/docs/details/template_parameters.md`, and `joblet/docs/integration.md`.*

## Frameless leaf functions and the tail-call contract

TODO: Explain how Joblet structures `add` and priority-split descent as frameless leaf functions ending in tail jumps so the hot path touches zero stack memory. Cover Win64 argument packing (keeping hot parameters in the 4 register slots) and owned-bit `fetch_add` publish.

## Cache-line padding and the 128-byte floor

TODO: Explain `cache_line_padding.md`:

* Why `joblet_thread_context_t` carries `alignas(k_false_sharing_size)`.
* Why Joblet enforces a 128-byte floor even on x86 CPUs where `hardware_destructive_interference_size` reports 64 bytes (adjacent-line hardware prefetchers and Apple Silicon's 128-byte cache lines).
* Share the Zen+ retire-stall measurements.

## Compiler-driven inlining and `JOBLET_EXTERN_TEMPLATE`

TODO: Explain why `add`, `try_remove`, and `boost_n` omit `JOBLET_FORCE_NOINLINE` (`entry_point_inlining.md`), how `JOBLET_EXTERN_TEMPLATE` splits hot inline entry points from cold implementation headers, and how `joblet_tree_settings_t` uses `if constexpr` / `requires` for zero-cost compile-time configuration.

## Target ISA flags and load-time multi-ISA dispatch

TODO: Walk through the real-world ISA cliffs from `docs/integration.md`:

* **x86-64:** Baseline `x86-64` lacks `POPCNT`, `BMI1` (`blsi`), and `BMI2` (`andn`) available in `x86-64-v3`.
* **Android ARM64:** Default `arm64-v8a` (`armv8-a`) enables `-moutline-atomics`, turning every atomic RMW into a `compiler-rt` function call that breaks the frameless leaf layout (nearly 2x instructions on `try_remove`!). Also cover RCpc (`ldapr` vs `ldar`) and `k_relaxed_priority_walk` (faster on Apple A10X, slower on Pixel 9).
* How the optional `joblet::dispatch` target compiles multiple ISA slices and picks the fastest one at load time so one binary stays both portable and fast.
