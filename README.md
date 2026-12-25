```text
From:   YanXin Li <fadouse@pm.me>
Focus:  Kernel Security, Evasion & Defense, Agent Harnesses, ML Theory
```

## Linux Kernel

```text
[REPORT] vhost: reject used ring batches larger than the ring
    Prevent out-of-bounds writes to the used ring and dirty-log bitmap.

    Subsystem:  drivers/vhost
    Commit:     700737df3b82
    CVE:        CVE-2026-143490 | CVSS 9.4 (Ubuntu Critical)

[PATCH] ufs: use u64 for directory size in ufs_last_byte
    Prevent out-of-bounds reads and writes on crafted filesystem images.

    Subsystem:  fs/ufs
    Commit:     1eff23433e73
    CVE:        CVE-2026-99448 | CVSS 7.8

[PATCH] erofs: validate fsoffset alignment and fix metadata reads
    Prevent out-of-bounds reads of the superblock, checksum, and metadata on block-backed mounts.

    Subsystem:  fs/erofs
    Commit:     c9f1f6a547f6
    CVE:        CVE-2026-146246 | CVSS 5.1

[PATCH] iommufd: reject mmap() of not-yet-finalized objects with iommufd_try_inc_users()
    Prevent slab-use-after-free when racing mmap() against an aborted object creation ioctl.

    Subsystem:  drivers/iommu/iommufd
    Commit:     0119a233c428
```

## Bug Bounty
```
[REPORT] Tencent QQ remote out-of-bounds write via crafted media image.
```

## Windows Evasion

- `rop-syscall-kit` — My first Elastic Defend bypass project :)

## Obfuscation

- `neko-obfuscation` — AI-native Java bytecode and JNI-free native obfuscator.
- `fadouse/native-obfuscation` — Extended fork of `radioegor146/native-obfuscator`.

## Harnesses & Agents

- `riemann-agent` — Lightweight agent harness with programmatic tool calls, persistence and a clean UI.
- `pi-math` — LaTeX math rendering in Pi's terminal UI.


## Research

- [`geometry-certified-attention`](https://github.com/Fadouse/geometry-certified-attention) — Tight query bounds, optimal recovery and computational limits of certified softmax attention. Formalized in Lean 4.
