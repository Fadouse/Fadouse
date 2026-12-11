
```text
YanXin Li <fadouse@pm.me>
17 years old

Evasion and Defense
Harness and Agentic

# Linux Kernel

vhost: reject used ring batches larger than the ring

Reported an oversized used-ring batch bug in vhost that could lead to
out-of-bounds writes on the used ring and dirty-log bitmap.

Subsystem:   drivers/vhost
Commit:      700737df3b82 | cve-2026-143490 (ubuntu critical, cvss 9.4)

ufs: use u64 for directory size in ufs_last_byte

Fixed a 64-bit directory-size truncation in UFS that could lead to
out-of-bounds reads and writes when parsing crafted filesystem images.

Subsystem:   fs/ufs
Commit:      1eff23433e73 | cve-2026-99448 (linux cna, cvss 7.8)

erofs: validate fsoffset alignment and fix metadata reads

Fixed late fsoffset validation and unadjusted metadata reads in EROFS
that could lead to out-of-bounds reads when mounting block-backed images.

Subsystem:   fs/erofs
Commit:      83e569b475d3

net/sched: act_ife: return -EAGAIN after dropping rtnl_lock in load_metaops_and_vet()

Fixed an RTNL-unlock race in TC IFE metadata autoloading that could
lead to a use-after-free during concurrent filter replacement.

Subsystem:   net/sched
Commit:      d35a725a7c96

# Windows Evasion

rop-syscall-kit: my first project to bypass elastic defend :)
one-real-call (release soon): proxy calling compatible with intel cet, ibt, cfg, and related windows mitigations.
neko-c2 (release soon): fully w^x vm interpreter, cross-platform, extremely small (payload at few kb) c2 framework.

# Obfuscation

neko-obfuscation: an ai-native, advanced java bytecode and jni-free native obfuscator.
fadouse/native-obfuscation: a fork of radioegor146/native-obfuscator with additional features.

# Harness and Agent

riemann-agent: an efficient agent harness with programmatic calls, persistence, and friendly ui/ux.
pi-math: render complex latex in a tui for pi.
```
