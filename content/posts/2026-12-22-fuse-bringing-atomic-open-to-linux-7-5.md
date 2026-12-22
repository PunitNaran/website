---
date: 2026-12-20T09:00:00
draft: true
title: "FUSE Bringing Atomic Open To Linux 7.5"
summary: "The FUSE changes have been submitted for Linux 7.5 in further improving user-space file-system implementations. The main feature highlight for this next kernel is atomic open support..."
categories:
  - posts
---

---

## FUSE gets atomic open in Linux 7.5

Every operation on a FUSE filesystem is a negotiation between kernel space and a user-space process, and that negotiation is where performance goes to die. A simple `open()` on a FUSE-mounted network filesystem can turn into a lookup round-trip followed by an open round-trip — two trips across a boundary that was never meant to carry much traffic. Linux 7.5 is set to collapse at least one of those trips.

### What happened

The FUSE changes submitted for Linux 7.5 focus on improving user-space filesystem implementations, and the headline feature is atomic open support. It arrives as a new flag, `FUSE_OPEN_ATOMIC`, which lets a FUSE lookup and an open or create be combined into a single call rather than two separate ones.

The patch series went through nine rounds of revision before being judged ready for introduction in Linux 7.5. Notably, the work was carried out with Claude Code, a detail that makes it one of the more visible AI-assisted contributions heading into a mainline release.

Schematically, the change removes one kernel-to-user-space round-trip per open:

```c
/* Conceptual view of the improvement — one round-trip instead of two */

/* Before: lookup, then open/create = 2 user-space round-trips */
lookup(path);
open(path, flags);

/* With FUSE_OPEN_ATOMIC: lookup + open/create in a single call */
open_atomic(path, flags, FUSE_OPEN_ATOMIC);
```

### Why it matters

FUSE is the backbone of a large slice of user-space storage: network filesystem clients, container and overlay tooling, encrypted and cloud-backed mounts. Those are exactly the cases where latency per operation compounds, because each round-trip can cross a network link or at minimum a context boundary. Removing a mandatory lookup step from the open path is a straightforward efficiency win, and it benefits any FUSE-based network filesystem whose workload is heavy on file opens.

That said, no performance numbers were shared with the v9 patch series, so the magnitude of the gain is still unquantified in public. Anyone wanting concrete figures will have to benchmark it themselves once the code lands.

### Key details

- **New capability:** `FUSE_OPEN_ATOMIC` combines a FUSE lookup with an open or create in one call.
- **Target release:** Linux 7.5, the first kernel version of 2027.
- **Development history:** nine revision rounds; the work was done using Claude Code.
- **Primary beneficiary:** FUSE-based network filesystems, where reducing round-trips directly reduces latency.
- **Benchmarks:** none published with the v9 series.
- **Additional efficiency gain:** FUSE now caches unsupported ioctl requests, avoiding repeated round-trips for calls it will never handle.
- **Maintenance:** the pull request also carries the usual batch of bug fixes.

For developers maintaining FUSE filesystems, the practical takeaway is that the open path in a user-space daemon no longer has to be structured as two discrete handlers. Caching of unsupported ioctls is the quieter win there — daemons that probe for capabilities or pass ioctls through unconditionally will stop paying for requests that are guaranteed to fail.

Source: [Read the full article](https://www.phoronix.com/news/Linux-7.5-FUSE)
