---
date: 2026-12-27T09:00:00
draft: true
title: "Intel's Jay Compiler Providing Nice Performance Gains For Intel Gaming / AI / Graphics On Linux"
summary: "Intel's Jay shader compiler within Mesa has come together quite nicely this year as a replacement to their older 'BRW' shader compiler code. With this quarter's Mesa 26.3 release, newer Xe2 and Xe3 gr"
categories:
  - posts
---

---

## A New Shader Compiler Finally Lands For Intel Linux Graphics

For years, Intel Linux graphics users have had to make do with a shader compiler stack that was showing its age. That changes with Mesa 26.3, where Intel's Jay shader compiler is enabled by default for Xe2 and newer hardware — and Phoronix's latest benchmark work shows the payoff across gaming, compute, and AI workloads.

## What Happened

Michael Larabel of Phoronix published a six-page benchmark review of Intel's **Jay** shader compiler within Mesa, positioned as the replacement for the older **"BRW"** shader compiler code. With the Mesa 26.3 release, newer Xe2 and Xe3 graphics benefit from Jay by default, improving Intel Linux graphics performance heading into the new year.

Jay isn't Vulkan-only. It's being used by both the **Iris Gallium3D** driver (OpenGL) and the **ANV Vulkan** driver, so the gains cover both halves of Intel's Linux graphics stack.

Larabel had been meaning to run Jay benchmarks and finally found time in his schedule over the holidays, testing on **CachyOS** with the Mesa 26.3 graphics stack.

## Why It Matters

- **Default-on for modern Intel GPUs.** If you're on Battlemage (Xe2) or newer — Lunar Lake, Panther Lake Xe3 — you get Jay without any flags or tweaks.
- **Covers both APIs.** Iris and ANV both use it, so OpenGL and Vulkan workloads see the same underlying compiler.
- **Broad workload coverage.** The review doesn't stop at games. Benchmark pages cover 3DMark, GPUScore, and GravityMark; Cyberpunk 2077, DiRT Rally 2.0, and HITMAN; YQuake2 and ParaView; plus Lemonade with llama.cpp on Vulkan for AI inference. That last category is notable — a new shader compiler improving LLM inference throughput via Vulkan is a real benefit for local AI users on Intel hardware.
- **A clean fallback exists.** You can still A/B Jay against BRW yourself, which makes this easy to validate on your own hardware.

## Key Details

- Compiler: **Jay**, replacing **BRW** in Mesa
- Release: **Mesa 26.3**
- Enabled by default on: **Intel Xe2 and newer** (Battlemage, Lunar Lake, Panther Lake)
- Drivers: **Iris** (Gallium3D/OpenGL) and **ANV** (Vulkan)
- Test hardware in the review: **Intel Arc Pro B70** (Battlemage discrete) and **Panther Lake** Xe3 integrated graphics
- Test OS: **CachyOS** with Mesa 26.3
- Fallback control: `anv_disable_jay=true` environment variable

## Toggling Jay Yourself

The review notes that Jay can fall back to the older BRW shader compiler on Mesa 26.3 with Xe2+ by setting an environment variable. That makes benchmarking the difference straightforward — run the same workload twice, once with Jay and once without:

```bash
# Default on Mesa 26.3 for Xe2+ — Jay is used automatically
glmark2

# Force the legacy BRW shader compiler for comparison
anv_disable_jay=true glmark2

# Or export it for a whole session / test harness
export anv_disable_jay=true
```

For a Vulkan-based workload, the same variable applies to ANV, so it's worth re-running any compute or AI benchmarks you care about both ways before drawing conclusions:

```bash
# Compare Jay vs. BRW on a Vulkan compute path
anv_disable_jay=false ./your_vulkan_benchmark   # Jay
anv_disable_jay=true  ./your_vulkan_benchmark   # BRW
```

If you're on Battlemage, Lunar Lake, or Panther Lake and haven't updated Mesa yet, this is the quarter's upgrade worth prioritizing. The compiler work landed quietly, but it touches every shader you compile — graphics and compute alike.

Source: [Read the full article](https://www.phoronix.com/review/intel-jay-linux)
