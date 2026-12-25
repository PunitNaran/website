---
date: 2026-12-24T09:00:00
draft: true
title: "Linux 7.5 Drops Most ARM32 Board Files, Adds Apple M4 Pro/Max + M5 & Qualcomm Maili"
summary: "Merged to Linux 7.5 Git was a very large update to the SoC tree -- including the many ARM and RISC-V Device Trees. This Linux 7.5 merge was about 50% larger than what hit the SoC tree just for the Lin"
categories:
  - posts
---

---

Linux 7.5's SoC merge was one of the biggest in a while — not because someone added a flashy new driver, but because the kernel finally finished cleaning out a decade of dead ARM32 board files while simultaneously picking up Apple Silicon M-series targets and a brand-new Qualcomm Oryon core.

## What happened

Michael Larabel reports that the SoC tree update merged for Linux 7.5 was roughly 50% larger than the one that landed during the Linux 7.4 cycle. It touches both 64-bit ARM and RISC-V: new ARM64 and RISC-V Device Tree files, several new SoCs, and a significant amount of code deletion.

The deletion side is the headline. Now that Linux 7.3 has been declared the 2026 LTS kernel, the long-planned removal of legacy ARM support went in. That means most of the remaining ARM32 board files — the pre-Device-Tree targets — are gone, along with platform support for No MMU and ARM1136r2-based SoCs, both previously deprecated. The cleanup lightened the tree by **54k lines**.

"Not most" is literally most, though: m68k Coldfire 2/3 from 1994 and later, plus the SuperH J2, remain maintained among NOMMU platforms.

## Why it matters

Every line removed from `arch/arm` is a line nobody has to audit, backport, or patch security fixes into anymore. Device Tree has been the ARM description mechanism for over a decade; keeping hand-written board files alive was pure maintenance tax. With Linux 7.3 locked in as LTS, the prerequisite was met and the axe finally swung.

If you're running an old ARM32 board that depended on a mach-* board file rather than Device Tree, that support is now gone. Everything else keeps working through DT as before.

## Key details

**New ARM64 SoCs:**
- **Apple M4 Pro / M4 Max / M5** — initial targets, explicitly to foster further mainline development. They currently boot to a console with minimal functionality. (As an aside, the AI-focused Aurora Silicon project is reportedly working well on an Apple M6 Mac Mini in early tests.)
- **Rockchip RK3506** — three Cortex-A7 cores
- **Qualcomm Kuno** — Cortex-A7-based design
- **Qualcomm Maili** — new SoC built on eight Oryon-3 cores
- **Allwinner A733** — Allwinner's current fastest SoC

**New RISC-V platforms:**
- MIPS Boston FPGA-based development board for the P8700 RISC-V core
- CVA6, the OpenHW Group's FPGA-based RISC-V implementation
- Tenstorrent Atlantis, featuring eight high-end RISC-V Ascalon cores

**New boards and vendors:**
- ASUS Ascent QN10 and HP OmniBook Ultra kg0xxx, both Snapdragon X2 designs
- Ambarella enters mainline with the CV75 platform. The California company has been making computer vision and AI edge SoCs since 2004, but had been carrying its Linux support entirely downstream until now.

**Raspberry Pi:**
- A patch adding reboot mode support so the kernel can talk to Raspberry Pi firmware for A/B update-style usage
- The Raspberry Pi PMIC driver finally lands mainline

## Checking what your tree looks like

To see the scale of the removal yourself in a local clone:

```shell
# How much ARM code changed between 7.4 and 7.5
git diff --stat v7.4..v7.5 -- arch/arm | tail -n 1

# Which legacy board directories survived
ls arch/arm/mach-* 2>/dev/null

# Confirm your board's Device Tree is still present
ls arch/arm64/boot/dts/
```

The full SoC change list for Linux 7.5 lives in the pull requests now in Linux Git — worth reading if any of the above platforms are on your hardware roadmap.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.5-SoC)
