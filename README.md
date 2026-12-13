```text
From:   YanXin Li <fadouse@pm.me>
Age:    17
Focus:  Kernel Security, Evasion & Defense, Agent Harnesses, ML Theory
```

## Linux Kernel

```text
[REPORT] vhost: oversized used-ring batches
    Potential out-of-bounds writes to the used ring and dirty-log bitmap.

    Subsystem:  drivers/vhost
    Commit:     700737df3b82
    CVE:        CVE-2026-143490 | CVSS 9.4 (Ubuntu Critical)

[PATCH] ufs: fix 64-bit directory size truncation
    Prevent out-of-bounds reads and writes on crafted filesystem images.

    Subsystem:  fs/ufs
    Commit:     1eff23433e73
    CVE:        CVE-2026-99448 | CVSS 7.8
```

## Windows Evasion

- `rop-syscall-kit` — My first Elastic Defend bypass project :)
- `one-real-call` — Windows proxy calling compatible with Intel CET, IBT and CFG. *(WIP)*
- `neko-c2` — Cross-platform C2 framework with a W^X VM interpreter and a payload of a few KB. *(WIP)*

## Obfuscation

- `neko-obfuscation` — AI-native Java bytecode and JNI-free native obfuscator.
- `fadouse/native-obfuscation` — Extended fork of `radioegor146/native-obfuscator`.

## Harnesses & Agents

- `riemann-agent` — Lightweight agent harness with programmatic tool calls, persistence and a clean UI.
- `pi-math` — LaTeX math rendering in Pi's terminal UI.

## Research

- [`geometry-certified-attention`](https://github.com/Fadouse/geometry-certified-attention) — Tight query bounds, optimal recovery and computational limits of certified softmax attention. Formalized in Lean 4.
