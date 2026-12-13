---
layout: post
title: "Animation Compression: Table of Contents"
tags: [animation-compression]
toc: "Animation Compression"
description: "Character animation compression is an exotic topic that seems to need to be re-approached only about once per decade."
---
Character animation compression is an exotic topic that seems to need to be re-approached only about once per decade. Over the course of 2016 I've been developing a novel twist to an older technique and I was lucky enough to be invited to talk about it at the [2017 Game Developers Conference (GDC)](https://www.gdconf.com/). This gave me the sufficient motivation to write this series.

The amount of material available regarding animation compression is surprisingly thin and often poorly detailed. My hope for this series is to serve as a reference for anyone looking to improve upon or implement efficient character animation compression techniques.

Each post is self-contained and detailed enough to be approachable to a wide audience.

## Table of Contents

### Foundations

* [Preface]({% post_url 2016-10-25-anim_compression_preface %}): why this series exists and what it covers.
* [Terminology]({% post_url 2016-10-26-anim_compression_terminology %}): shared terms for clips, tracks, samples, poses, and coordinate spaces.
* [Animation Data]({% post_url 2016-10-27-anim_compression_data %}): what raw animation clips contain and how engines lay them out.
* [Animation Data in Numbers]({% post_url 2020-08-09-animation_data_numbers %}): measured statistics across production animation data sets.

### Compression Accuracy

* [Simulating Mesh Skinning]({% post_url 2016-11-01-anim_compression_accuracy %}): how to measure compression error in object space with rigid joint shells.
* [Dominance Based Error Estimation]({% post_url 2023-02-26-dominance_based_error_estimation %}): faster object-space error estimation without a full hierarchy evaluation.

### Core Techniques

* [Constant Tracks]({% post_url 2016-11-03-anim_compression_constant_tracks %}): how to detect and collapse static or default tracks.
* [Range Reduction]({% post_url 2016-11-09-anim_compression_range_reduction %}): how to normalize track values to their local min/max range before quantization.
* [Uniform Segmenting]({% post_url 2016-11-10-anim_compression_uniform_segmenting %}): how to split clips into fixed-size segments for tighter range reduction and better cache locality.

### Compression Families

* [Main Compression Families]({% post_url 2016-11-13-anim_compression_families %}): an overview of the primary animation compression methods.
* [Simple Quantization]({% post_url 2016-11-15-anim_compression_quantization %}): how to store fixed-rate samples at reduced bit rates.
* [Advanced Quantization]({% post_url 2017-03-12-anim_compression_advanced_quantization %}): how to search for the lowest bit rate per track within an error threshold.
* [Sub-sampling]({% post_url 2016-11-17-anim_compression_sub_sampling %}): how to drop samples uniformly to trade temporal resolution for size.
* [Linear Sample Reduction]({% post_url 2016-12-07-anim_compression_key_reduction %}): how to remove keys that linear interpolation can reconstruct.
  * [Pitfalls of Linear Sample Reduction: Part 1]({% post_url 2019-07-23-pitfalls_linear_reduction_part1 %})
  * [Pitfalls of Linear Sample Reduction: Part 2]({% post_url 2019-07-25-pitfalls_linear_reduction_part2 %})
  * [Pitfalls of Linear Sample Reduction: Part 3]({% post_url 2019-07-29-pitfalls_linear_reduction_part3 %})
  * [Pitfalls of Linear Sample Reduction: Part 4]({% post_url 2019-07-31-pitfalls_linear_reduction_part4 %})
* [Curve Fitting]({% post_url 2016-12-10-anim_compression_curve_fitting %}): how to fit B-splines and other curves to animation tracks.
* [Signal Processing]({% post_url 2016-12-19-anim_compression_signal_processing %}): frequency-domain methods such as wavelets and the DCT.
* [Error Compensation]({% post_url 2016-12-22-anim_compression_error_compensation %}): how to adjust child tracks to cancel error from their ancestors.

### Advanced Optimizations and Special Cases

* [Bind Pose Additive]({% post_url 2018-05-08-anim_compression_additive_bind %}): how to store animations as deltas relative to the bind pose.
* [Bind Pose Stripping]({% post_url 2022-01-23-anim_compression_bind_pose_stripping %}): how to remove constant bind-pose tracks from compressed clips.
* [Clip Metadata Packing]({% post_url 2020-08-11-clip_metadata_packing %}): compact bit layout for per-track and per-segment metadata.
* [Morph Target Animation Compression]({% post_url 2020-05-04-morph_target_compresion %}): how to compress scalar floating-point tracks such as blend shapes.
* [Progressive Animation Streaming]({% post_url 2021-01-17-progressive_animation_streaming %}): how to stream animation data in levels of detail over time.
* [Compressing Looping Animations]({% post_url 2022-04-03-anim_compression_looping %}): how to handle wrap-around playback cleanly without extra samples.
* [Manipulating the Sampling Time for Fun and Profit]({% post_url 2022-06-05-anim_compression_rounding_time %}): how to round sample times to skip interpolation or snap to keyframes.

### Case Studies and Talks

* [Case Studies]({% post_url 2016-12-23-anim_compression_case_studies %}): how production engines compress animation in practice.
* [Unreal Engine 4]({% post_url 2017-01-11-anim_compression_unreal4 %}): compression algorithms and memory layout in UE4.
* [Unity 5]({% post_url 2017-01-30-anim_compression_unity5 %}): curve compression and keyframe reduction in Unity 5.
* [GDC 2017 Presentation]({% post_url 2017-03-08-anim_compression_gdc2017 %}): slides and notes from the GDC 2017 talk.

## ACL: An open source solution

My answer to the lack of open source implementations of the above algorithms and topics has prompted me to start my own. See all the code and much more over on GitHub for the [Animation Compression Library](https://github.com/nfrechette/acl) as well as its *Unreal Engine* [plugin](https://github.com/nfrechette/acl-ue4-plugin)!
