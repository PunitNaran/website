---
date: 2026-12-29T09:00:00
draft: true
title: "USB4STREAM Improvements For Linux 7.5, LLM Bots Dig Into The 'Gadget Driver Mess'"
summary: "Along with the unusual staging pull request for Linux 7.5 given its uncertainty moving forward, Greg Kroah-Hartman also today submitted all of the USB/Thunderbolt updates for this next version of the "
categories:
  - posts
---

---

## The gadget driver mess is getting attention — this time from LLM bots

For years, the Linux USB gadget subsystem has been the quiet corner of the kernel tree: essential hardware support, low maintainer traffic, and a codebase that mostly just needed to keep working. That changed in Linux 7.5, where Greg Kroah-Hartman's USB/Thunderbolt pull request explicitly calls out AI/LLM bots digging through the gadget driver code — and coming away with what he calls "semi-reasonable results."

## What happened

Michael Larabel reports that Kroah-Hartman submitted all of the USB and Thunderbolt updates for Linux 7.5 on 28 December 2026, landing alongside the unusual staging pull request whose future is described as uncertain. The USB/Thunderbolt pull is out of the ordinary for two reasons: the volume of changes attributed to LLM-assisted review, and new work on USB4STREAM.

The USB gadget subsystem is what lets a Linux machine act as a USB *peripheral* rather than as a USB *host*. It's the code behind USB-to-Ethernet adapters, various file transfer solutions, keyboard/mouse emulation, and serial consoles.

## Why it matters

Two things stand out.

**USB4STREAM coupling.** Intel's ongoing work around USB4STREAM enables PC-to-PC transfers over USB4/Thunderbolt. Linux 7.5 adds the USB4STREAM *coupling* feature — the next step in making direct machine-to-machine links over that transport a first-class kernel capability rather than a niche experiment.

**A wave of removal-race fixes.** Kroah-Hartman describes "loads of reference counting 'fixes' for removal races, such that it's amazing that any of this seemed to work at all for people." He's blunt about their real-world weight: the issues have existed for a long time, they're *theoretical*, and almost nobody has actually hit them — which makes them low priority. The hoped-for outcome is that these get flushed out, or that older drivers are simply removed because nobody needs them. Android, he notes, moved to the "modern" gadget API years ago. Those cleanups are deferred to future kernel releases; 7.5 is described as "a good start."

## Key details from the pull request

Kroah-Hartman's own summary for 7.5-rc1 breaks down as:

- **Thunderbolt** — driver updates and additions, specifically the `usb4stream` work plus lots of DMA tunnel fixups, intended to work better across a wider range of systems.
- **TypeC** — "lots and lots" of fixes, additions, and updates. This is the majority of the entire pull, driven by new hardware additions and by "people letting LLMs run loose on the complexity that is the typec api and hardware interfaces." The goal: more stability on odd hardware types.
- **USB gadget** — so many updates. Reference counting fixes for removal races, as above.
- **USB serial** — driver updates, fixes, and device ID additions.
- **USB misc** — driver updates.
- **dwc3 / dwc2** — fixes and updates for more hardware types.
- **chipidea / cdns3** — driver updates.
- **USB host controllers** — minor updates and "fixes."
- **musb** — driver fixes.
- **USB storage** — "fixes" for purposefully-malicious devices.
- Plus small cleanups, spelling changes, and other tiny changes across the USB driver tree.

All of it has been sitting in `linux-next` for a while. Kroah-Hartman notes the only outstanding issue was merge conflicts, which he planned to send separately from the pull request to help with resolution.

## The LLM question

What's genuinely notable here isn't the feature list — it's the process. Kroah-Hartman's framing is that the bots have finally engaged with a subsystem maintainers had struggled to get attention for, and he wants that "noise hopefully soon settling down" while producing enough churn to retire older, unused gadget drivers. Whether the reference-counting fixes turn out to matter in practice is secondary to them surfacing at all.

If you're tracking when this lands, check your kernel before expecting any of it:

```shell
# Which kernel are you actually running?
uname -r

# USB topology and attached devices
lsusb -t

# Thunderbolt/USB4 host controller presence and bound driver
lspci -k | grep -iA3 'thunderbolt\|usb4'
```

Anything showing USB4STREAM coupling support will require a kernel new enough to have merged this pull — 7.5-rc1 and later.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.5-USB)
