---
date: 2026-12-21T09:00:00
draft: true
title: "GNU Linux-Libre 7.4 Released, 'Free The Firmware' Call To Reverse Engineer More Firmware"
summary: "Following today's Linux 7.4 stable kernel release, the GNU Linux-libre 7.4-gnu downstream kernel is now out for that kernel flavor that strips out non-free-software microcode/firmware elements, other "
categories:
  - posts
---

---

# GNU Linux-Libre 7.4 Ships With A "Free The Firmware" Initiative

For years the pitch for GNU Linux-libre has been simple: use the Linux kernel without any proprietary code touching your machine. The corollary has always been harder — the hardware itself often still needs binary blobs to function. With the 7.4-gnu release landing hours after upstream Linux 7.4, the libre kernel project has drawn a public line about that gap and started recruiting for a solution.

## What Happened

Following the Linux 7.4 stable kernel release on 20 December 2026, the downstream GNU Linux-libre 7.4-gnu kernel is out. It carries forward the same de-blobbing work as every previous release: stripping non-free firmware and microcode elements, removing blob-like data embedded in C code, and disabling the ability to load non-free kernel modules.

Alongside the release, the project announced a **Free The Firmware** initiative — a wiki-hosted effort at FreeTheFirmware.org to coordinate reverse engineering of device firmware and other community work aimed at freeing firmware. The framing is blunt: in the project's words, "hardware simply refuses to work in freedom."

## Why It Matters

Linux-libre is the strictest practical expression of kernel freedom, and it collides with a reality most desktop users ignore: modern hardware increasingly expects firmware to be loaded at run time. GPUs, WiFi chips, Bluetooth controllers, and video processors frequently won't initialize without it. A libre kernel can refuse to ship the blob, but it can't make the device work without one.

That tension has historically been handled quietly, driver by driver, in the libre tree. Free The Firmware makes it an explicit, organized project instead — a place to coordinate reverse engineering work rather than each person rediscovering which chip is unusable.

It's also worth noting the maintenance burden this represents. Every kernel release means re-auditing new drivers and chasing blobs that hide in plain sight.

## Key Details

**Cleaning work dropped** — several drivers were removed upstream in Linux 7.4, so their libre-specific patches no longer apply:

- Moxa Intellio tty
- VUB300 USB to SDIO/SD/MMC host controller
- Realtek RTL8723BS SDIO WiFi adapter

**New blobs found in new drivers** — including references for Realtek RTL8723B and Qualcomm Bluetooth. The most interesting case: blobs containing executable code disguised as arrays of numbers in a new driver, a reminder that "looks like data" doesn't mean "isn't code."

**Updated cleaning of existing drivers:**

- AMDGPU
- Adreno GPU
- Iris VPU
- Intel Iwlwifi
- Realtek RTW89 WiFi
- Intel AVS
- Intel and Mediatek Bluetooth
- Realtek PHYs
- NXP WiFi
- USB Moxa UPORT Serial
- AW88399 HD-audio side codec

The release also brings new artwork for GNU Linux-libre 7.4-gnu.

## Checking What Your Drivers Actually Request

If you want to see the firmware dependency problem on your own hardware, `modinfo` will list firmware files a module asks for, and `dmesg` will show what the kernel failed to find:

```bash
# List firmware files requested by a kernel module
modinfo -F firmware <module_name>

# See firmware load failures at boot
dmesg | grep -i firmware
```

That output is effectively a wishlist for the Free The Firmware wiki — every device listing a blob it needs is a candidate for reverse engineering.

Downloads and the full Free The Firmware announcement went out via the project's mailing list on the same day as the kernel release.

Source: [Read the full article](https://www.phoronix.com/news/GNU-Linux-Libre-7.4-gnu)
