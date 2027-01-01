# SukiSU S24 — Kernel

Integrated Samsung EZIF Linux kernel source for **Galaxy S24 Exynos (SM-S921B / e1s)**.

## Source layout

- `ezif`: integrated kernel source used by the build workflow.
- `main`: source import and integration automation.
- `KernelSU/`: integrated SukiSU Nova kernel implementation.
- `arch/arm64/configs/e1s_defconfig`: device configuration.

## Kernel additions and changes compared with the original Samsung EZIF configuration

- Integrated SukiSU Nova and SUSFS.
- Enabled BBR TCP congestion control and selected it as the default instead of CUBIC.
- Enabled NAT66 (IPv6 NAT and MASQUERADE) through legacy ip6tables/Netfilter.
- Changed the default ZRAM compressor from LZO-RLE to ZSTD, including the driver default.

These are changes made by this project, not a list of features assumed to be enabled in the original Samsung firmware.

EZIF is the confirmed working firmware. Newer One UI 9.0 firmware versions may work, but compatibility has not been tested or confirmed. Keep a backup and a working recovery method.

The kernel is built with the matching Manager certificate by the main repository's workflow. Use that workflow for the release configuration rather than building an arbitrary defconfig alone.

v1.0 kernel source revision: [209359cf](https://github.com/x1colegal/SukiSU-S24-Kernel/commit/209359cf6b3329736b428358665eb12e5421b5de).

## Downloads

Download [SukiSU-S24 v1.0](https://github.com/x1colegal/SukiSU-S24/releases/tag/v1.0) or browse [all releases](https://github.com/x1colegal/SukiSU-S24/releases/). The v1.0 release uses [Build #81](https://github.com/x1colegal/SukiSU-S24/actions/runs/52434087708).

## Repositories

| Repository | Purpose |
| --- | --- |
| [SukiSU-S24](https://github.com/x1colegal/SukiSU-S24) | Build automation, packaging and releases |
| [SukiSU-S24-Kernel](https://github.com/x1colegal/SukiSU-S24-Kernel/tree/ezif) | Integrated EZIF kernel source |
| [SukiSU-S24-Manager](https://github.com/x1colegal/SukiSU-S24-Manager) | Manager and userspace source |

## Credits and licensing

Original Samsung EZIF source: [Samsung Open Source](https://opensource.samsung.com/) via [dx4m's exact EZIF commit](https://github.com/dx4m/android-kernel-samsung-e1s/commit/dbb1ce47f0ea615acb2a8e70555c5347206016c6).

Based on [dx4m's Samsung kernel](https://github.com/dx4m/android-kernel-samsung-e1s), [SukiSU Nova](https://github.com/SukiSU-Nova/SukiSU-Nova), [SUSFS](https://gitlab.com/simonpunk/susfs4ksu) and [dx4m's build scripts](https://github.com/dx4m/kernel-buildscript-e1s). Original licenses and copyright notices apply. Independent project, not affiliated with Samsung or upstream SukiSU Nova.
