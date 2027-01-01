# SukiSU S24 — Kernel

Samsung Galaxy S24 Exynos (SM-S921B / e1s) kernel project.

The [ezif branch](https://github.com/x1colegal/SukiSU-S24-Kernel/tree/ezif) contains the integrated kernel source; this branch contains import and integration automation.

## Kernel additions and changes compared with the original Samsung EZIF configuration

- Integrated SukiSU Nova and SUSFS.
- Enabled BBR TCP congestion control and selected it as the default instead of CUBIC.
- Enabled NAT66 (IPv6 NAT and MASQUERADE) through legacy ip6tables/Netfilter.
- Changed the default ZRAM compressor from LZO-RLE to ZSTD, including the driver default.

These are changes made by this project, not a list of features assumed to be enabled in the original Samsung firmware.

EZIF is the confirmed working firmware. Newer One UI 9.0 firmware versions may work, but compatibility has not been tested or confirmed. Keep a backup and a working recovery method.

## Downloads

Download [SukiSU-S24 v1.0](https://github.com/x1colegal/SukiSU-S24/releases/tag/v1.0) or browse [all releases](https://github.com/x1colegal/SukiSU-S24/releases/). The v1.0 release uses [Build #81](https://github.com/x1colegal/SukiSU-S24/actions/runs/52434087708).

## Original source

[Samsung Open Source](https://opensource.samsung.com/) via [dx4m's EZIF source commit](https://github.com/dx4m/android-kernel-samsung-e1s/commit/dbb1ce47f0ea615acb2a8e70555c5347206016c6).

## Related repositories

- [Build and releases](https://github.com/x1colegal/SukiSU-S24)
- [Manager and userspace](https://github.com/x1colegal/SukiSU-S24-Manager)
