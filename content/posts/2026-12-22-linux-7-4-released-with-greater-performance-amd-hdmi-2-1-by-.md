---
date: 2026-12-20T09:00:00
draft: true
title: "Linux 7.4 Released With Greater Performance, AMD HDMI 2.1 By Default & New Hardware"
summary: "As anticipated, the Linux 7.4 stable kernel is out today as the final kernel release of 2026. The 2026 LTS kernel version has yet to be officially declared as what is typically the last major kernel r"
categories:
  - posts
---

---

Linux 7.4 is out, and it lands as the final kernel release of 2026. Released by Michael Larabel's reporting on 20 December, the stable kernel arrives with a mix of AMD-focused graphics and power-management work, first-touch Apple Silicon support, Valve hardware Device Trees, and measurable performance gains accumulated over several LTS cycles.

## What happened

The Linux 7.4 stable kernel shipped on 20 December 2026, closing out the calendar year. Interestingly, the 2026 LTS designation still hasn't been formally assigned. Traditionally the last major release of the year becomes the LTS, but Greg KH has previously suggested Linux 7.3 would be the one to carry that label, which would make 7.4 a short-lived stable branch rather than a long-term one.

## Why it matters

For AMD users, this cycle packs in three meaningful changes at once. AMDGPU now has HDMI 2.1 support enabled by default, meaning newer display setups no longer need special kernel builds or driver flags to get full-bandwidth output. AMD PerfOpt lands for better performance on AMD APUs, and there's additional device driver enablement aimed at upcoming Zen 6 Ryzen client platforms — groundwork laid before the hardware ships rather than after.

The Apple side is more of a signal than an immediate win. Linux 7.4 adds initial support for Apple M4 and A18 Pro SoCs, but — as with M3 support — it isn't end-user usable yet. The work only gets far enough to boot to a console, existing purely to foster future development. Still, upstream SoC support appearing this early is what eventually turns a console-only boot into a daily-driver experience.

Also new: the initial Device Tree for the Steam VR headset, more Device Trees for Snapdragon X2 laptops, and assorted other new hardware driver bits.

## Key details

- **AMDGPU HDMI 2.1** — now on by default rather than opt-in.
- **AMD PerfOpt** — performance work targeting AMD APUs.
- **Zen 6 enablement** — driver groundwork for upcoming Ryzen client platforms.
- **Apple M4 and A18 Pro** — initial SoC support; console boot only, no end-user usability yet.
- **New hardware descriptions** — first Steam VR headset Device Tree, additional Snapdragon X2 laptop Device Trees, plus other driver additions.
- **Performance work** — optimizations spanning Btrfs through to CPU scheduler enhancements.
- **Very busy cycle** — driven in large part by AI/LLM-generated bug reports and patches.

## The numbers

The headline benchmark comparison spans LTS kernels from Linux 5.10 to 7.4: a **24% geometric mean improvement while using 83% of the CPU power**. That's several years of incremental scheduler, filesystem, and architecture-level work showing up as a single ratio — better throughput per watt on the same workloads, not just faster absolute performance.

If you want to build or test it yourself, the release is available from kernel.org, or directly from the mainline repository:

```bash
git clone git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
cd linux
git checkout v7.4
```

## What's next

Attention moves straight to the holiday Linux 7.5 merge window, which opens while 7.4 settles into stable maintenance. For the lengthier breakdown of individual changes, the Linux 7.4 feature overview walks through the full list.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.4-Released)
