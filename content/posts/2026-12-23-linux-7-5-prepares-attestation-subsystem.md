---
date: 2026-12-22T09:00:00
draft: true
title: "Linux 7.5 Prepares Attestation Subsystem"
summary: "The Linux Trusted Security Module (TSM) changes merged today for the Linux 7.5 kernel have laid out the initial Attestation Subsystem..."
categories:
  - posts
---

---

Linux has never had a single front door for hardware attestation. Ask a TPM for a signed quote and you get one set of plumbing. Ask Intel TDX, AMD SEV, or an Arm CCA realm for evidence and you get something different again — different flows, different discovery, different userspace expectations. With the Trusted Security Module (TSM) changes merged for the Linux 7.5 kernel, that patchwork finally has a home: an Attestation Subsystem in `drivers/attestation`.

## What happened

The Linux 7.5 merge window picked up the TSM work today, and alongside it the initial Attestation Subsystem landed in the kernel tree. The new subsystem is intended to collect all Root of Trust ("ROT") hardware drivers in one place — TPMs, confidential computing components, and other on-device security hardware — rather than leaving them scattered across subsystems that grew up around individual technologies.

The motivation was spelled out on the kernel mailing list over recent months. From the cover text of the series:

> "Linux has several attestation interfaces, each tied to one technology. Extending a measurement takes device-specific flows for TPM, CCA, TDX and SEV, none of them discoverable, and requesting a signed quote takes another set, SPDM included. A new root of trust has no logical home short of squeezing it into `tsm_report` and `tsm_mr`: `tsm_report` covers reports alone, the MRs went to `tsm_mr`, and SPDM fits neither."

The stated goal is to support platform, TEE, and device roots of trust through one model — "so that a program extends a register or asks for evidence without knowing the hardware behind it."

## Why it matters

Roots of Trust have become a significant security technology in the server space. They are used to confirm the supply chain has not been tampered with, and to verify directly that devices are running expected, untampered firmware and software. When every vendor exposes its own ioctl surface, remote attestation tooling has to grow a new code path per platform, and every new ROT needs somewhere to live.

The subsystem documentation is blunt about what a ROT actually is: a hardware device that securely holds a private key, can generate signed evidence reflecting its current state, and often includes a measurement register system for building a tamper-proof log signed by that key. More sophisticated ROTs may also provide functions such as sealing. A Trusted Platform Module is the well-known example, but many much simpler ROT specifications now exist — including on-device ROTs reached over SPDM rather than sitting on the CPU's own platform bus.

## Key details

- **New directory:** `drivers/attestation` is now being set up to house the various attestation/ROT drivers going forward.
- **Scope:** local-to-CPU roots of trust *and* on-device ROTs accessed through SPDM.
- **Technologies named in the series:** TPM2, TDX, SEV-SNP, Arm CCA, FIRME, Caliptra, and PCI/TSM-backed devices.
- **Unified operations:** extending a measurement register and requesting a signed quote/evidence, without the caller needing to know which hardware backs the request.
- **Replaces the stopgap:** `tsm_report` and `tsm_mr` were the previous homes for reports and measurement registers, neither of which accommodated SPDM.

A rough sketch of how callers see it, in pseudo-API terms — one register, one quote, any backend:

```c
// Conceptual view of the unified model described in the series.
// Not a real header — illustrates the "one model" goal.

struct attestation_dev;            // TPM2, TDX, SEV-SNP, CCA, SPDM device...

int  att_extend(struct attestation_dev *dev,
                const void *measurement, size_t len);

int  att_get_quote(struct attestation_dev *dev,
                   const struct att_nonce *nonce,
                   struct att_evidence *out);   // signed by the ROT's private key
```

For anyone maintaining attestation agents, verification services, or confidential-computing launch stacks, this is the unglamorous groundwork that makes a single code path viable: discovery, measurement extension, and evidence retrieval stop being three vendor-specific problems and start being one.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.5-Attestation-Subsystem)
