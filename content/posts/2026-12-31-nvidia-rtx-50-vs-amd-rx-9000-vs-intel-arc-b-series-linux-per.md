---
date: 2026-12-29T09:00:00
draft: true
title: "NVIDIA RTX 50 vs. AMD RX 9000 vs. Intel Arc B-Series Linux Performance For EOY2026"
summary: "For those wondering how the latest NVIDIA GeForce RTX 50, AMD Radeon RX 9000 series, and Intel Arc Battlemage graphics cards are competing under Linux with the very latest drivers, here is a year-end "
categories:
  - posts
---

---

Three vendors, one kernel, one Mesa release, and eleven graphics cards: Michael Larabel's year-end Linux GPU roundup lands with the newest drivers of 2026 on all three sides — NVIDIA's GeForce RTX 50 Blackwell, AMD's Radeon RX 9000 series, and Intel's Arc Battlemage — and it's the most complete picture of where Linux graphics actually stands right now.

## What happened

The benchmark run is a 10-page Phoronix comparison published 29 December 2026, testing everything on **CachyOS Linux** with the **Linux 7.3 kernel** as the latest at the time of testing. Driver stacks were the current releases for each vendor:

- **Mesa 26.3.3** supplying OpenGL and Vulkan for the Radeon RX 9000 and Arc Battlemage parts
- **ROCm** for AMD GPU compute
- **Intel Compute Runtime** for Intel GPU compute
- **NVIDIA 620.85.02** for the GeForce RTX 50 Blackwell cards

The cards tested are the ones Larabel had on hand:

- Intel Arc B570, Arc B580, Arc Pro B70
- Radeon RX 9060 XT, RX 9070, RX 9070 GRE, RX 9070 XT
- NVIDIA GeForce RTX 5060 Ti, RTX 5070, RTX 5080, RTX 5090

## Why it matters

The timing is the point. Linux graphics drivers have moved quickly over the past few months, and Intel's Arc B-Series in particular is now shipping with the **Jay compiler** — a meaningful change to how the open Intel stack works. A year-end snapshot with the very latest driver options on all three vendors is the cleanest way to see whether that progress shows up in games, compute, and AI workloads rather than just in synthetic scores.

The roundup also goes beyond frame rates. GPU **power consumption** and **performance-per-Watt** were measured alongside raw throughput, which is the metric that matters most for anyone running a desktop or homelab box where efficiency and idle behaviour count as much as peak FPS.

## The stack under test

Every number in the comparison comes out of this software combination, which is worth recording verbatim so results can be reproduced or at least compared against:

```bash
# Test environment for the EOY2026 Linux graphics comparison
#
# Distro    : CachyOS Linux
# Kernel    : Linux 7.3
# Mesa      : 26.3.3   -> OpenGL + Vulkan (AMD Radeon RX 9000, Intel Arc)
# Compute   : ROCm (AMD), Intel Compute Runtime (Intel)
# NVIDIA    : 620.85.02 Linux driver stack (GeForce RTX 50 "Blackwell")

uname -r        # -> 7.3
```

## What was measured

The 10 pages cover a broad spread of workloads, mixing games with compute and AI:

- **3DMark Wild Life** and **GPUScore Breaking Limit**
- **GravityMark** Vulkan ray-tracing
- **Unigine Superposition**
- **Cyberpunk 2077**
- **DiRT Rally 2.0**, **HITMAN**, and **RTIV**
- **YQuake2** and **ParaView**
- **OpenCL benchmarks**
- **Lemonade / Llama.cpp Vulkan AI** inference, plus a second round of Lemonade AI benchmarks

That last category is the one to watch for Linux desktop users who don't want to touch CUDA. Vulkan-based LLM inference through Lemonade and llama.cpp is increasingly the default path on AMD and Intel hardware, and seeing how RTX 50 compares in the same harness says something about whether NVIDIA still holds a clear software advantage outside of gaming.

The results are spread across the remaining pages — synthesis benchmarks first, then games, then compute and AI — so the headline takeaway is the setup itself: Mesa 26.3.3, ROCm, Intel Compute Runtime, and NVIDIA 620.85.02 all benchmarked on Linux 7.3 under identical conditions.

Source: [Read the full article](https://www.phoronix.com/review/linux-graphics-eoy2026)
