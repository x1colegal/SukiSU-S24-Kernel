# SukiSU S24 — Kernel

Integrated Samsung EZIF Linux kernel source for **Galaxy S24 Exynos (SM-S921B / e1s)**.

## Source layout

- `ezif`: integrated kernel source used by the build workflow.
- `main`: source import and integration automation.
- `KernelSU/`: integrated SukiSU Nova kernel implementation.
- `arch/arm64/configs/e1s_defconfig`: device configuration.

## Configuration

SukiSU Nova, SUSFS, BBRv1 default, ZSTD ZRAM default (including the driver default), legacy IPv6 NAT and nftables disabled. The previous experimental BBRv3 backport is not included in v1.0.

The kernel is built with the matching Manager certificate by the main repository's workflow. Use that workflow for the release configuration rather than building an arbitrary defconfig alone.

v1.0 kernel source revision: [209359cf](https://github.com/x1colegal/SukiSU-S24-Kernel/commit/209359cf6b3329736b428358665eb12e5421b5de).

## Downloads

Get the matching kernel and Manager from [GitHub Releases](https://github.com/x1colegal/SukiSU-S24/releases). The v1.0 release uses [Build #81](https://github.com/x1colegal/SukiSU-S24/actions/runs/52434087708).

## Repositories

| Repository | Purpose |
| --- | --- |
| [SukiSU-S24](https://github.com/x1colegal/SukiSU-S24) | Build automation, packaging and releases |
| [SukiSU-S24-Kernel](https://github.com/x1colegal/SukiSU-S24-Kernel/tree/ezif) | Integrated EZIF kernel source |
| [SukiSU-S24-Manager](https://github.com/x1colegal/SukiSU-S24-Manager) | Manager and userspace source |

## Credits and licensing

Based on [dx4m's Samsung kernel](https://github.com/dx4m/android-kernel-samsung-e1s), [SukiSU Nova](https://github.com/SukiSU-Nova/SukiSU-Nova), [SUSFS](https://gitlab.com/simonpunk/susfs4ksu) and [dx4m's build scripts](https://github.com/dx4m/kernel-buildscript-e1s). Original licenses and copyright notices apply. Independent project, not affiliated with Samsung or upstream SukiSU Nova.
