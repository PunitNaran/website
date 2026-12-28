---
date: 2026-12-27T09:00:00
draft: true
title: "Shotcut 27.1 Alpha Introduces New Vulkan GPU Pipeline, New Optional AI Features"
summary: "Following the recent OpenShot 4.3 video editor release with a full Vulkan video pipeline, fellow open-source video editor Shotcut is introducing a new experimental Vulkan video pipeline. Shotcut 27.1 "
categories:
  - posts
---

---

Shotcut, one of the longest-running free video editors around, has finally shipped the kind of GPU overhaul its users have been waiting for. On 26 December 2026, the project released **Shotcut 27.1 Alpha**, headlined by a new experimental Vulkan-based video processing pipeline — arriving shortly after OpenShot 4.3 landed its own full Vulkan video pipeline.

## What happened

Shotcut 27.1 Alpha introduces a Vulkan GPU processing pipeline that builds on top of **libplacebo** and runs on Windows, Linux, and macOS. It's explicitly labeled experimental, and it comes bundled with a second headline feature: **"Coproducer"**, a set of assistant utilities that mix AI and non-AI helpers, plus optional AI chat backed by an OpenAI-compatible API and external API support through the Model Context Protocol (MCP).

The release also carries security fixes and assorted enhancements, detailed in the GitHub release announcement. Stable Shotcut 27.1 is expected before the end of January.

## Why it matters

The most consequential detail is buried in the deprecation notice: **Shotcut's OpenGL/Movit mode is now deprecated, with likely removal sometime in 2027.** In other words, this isn't a side branch — the Vulkan pipeline is positioned to replace Shotcut's existing GPU path, and anyone building on the old rendering stack has a migration window, not a choice.

The second thing worth noting is the framing around AI. Shotcut has added assistant tooling, but the AI features are optional, and the AI chat is optional too, working through an OpenAI-compatible API rather than locking users into a single vendor. For a project with a large offline-editing user base, "available if you want it, off if you don't" is a meaningful design decision.

## Key details

- **New experimental Vulkan GPU pipeline**, built on libplacebo, working on Windows, Linux, and macOS.
- **Hardware video decoding** and **hardware encoding** in the new pipeline.
- **16-bit floating point linear GPU filtering** — useful headroom for grading and repeated operations.
- **Video preview** handled on the GPU path.
- **GPU proxy generation**, speeding up work with high-resolution media.
- **HDR tone mapping and SR to HDR**, plus additional features.
- **OpenGL/Movit mode deprecated**, with removal likely in 2027.
- **"Coproducer"**: assistant utilities combining AI and non-AI features; the AI parts are optional.
- **Optional AI chat** via an OpenAI-compatible API, and **external API support via MCP**.
- **Security fixes** and other enhancements per the GitHub release notes.
- **Stable 27.1 expected before the end of January 2027.**

## Checking whether you can run it

The new pipeline is Vulkan-based, so it's worth confirming your driver actually exposes a usable Vulkan device before switching modes in an alpha build. These commands are generic Linux diagnostics, not Shotcut-specific:

```shell
# Confirm a Vulkan-capable driver is present and see which devices are exposed
vulkaninfo --summary

# If vulkaninfo is missing, install the Vulkan loader/tools package
# Debian/Ubuntu:
sudo apt install vulkan-tools
# Fedora:
sudo dnf install vulkan-tools

# Identify the GPU and driver in use
lspci -k | grep -A 3 -i vga
```

On Windows and macOS, the Vulkan path ships with the same build — no separate backend to hunt for.

## Caveats

Shotcut 27.1 Alpha is an alpha, and the Vulkan pipeline is described as experimental. That's a reasonable place to put a new rendering stack this early, but it also means expect rough edges and plan accordingly: keep project backups, and don't treat an alpha as your only editor during a deadline. The security fixes are, however, worth having regardless of which pipeline you use.

If the January timeline holds, the OpenGL/Movit deprecation clock starts seriously ticking in 2027 — so if you're maintaining scripts, tutorials, or workflows built around Shotcut's older GPU mode, now is the time to test against Vulkan.

Source: [Read the full article](https://www.phoronix.com/news/Shotcut-27.1-Alpha)
