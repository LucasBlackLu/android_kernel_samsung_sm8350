# kernel_samsung_sm8350

Main kernel for **Samsung SM8350 (lahaina)** — Galaxy S21 / S21+ / S21 Ultra
(`o1q` / `t2q` / `p3q`), LineageOS 24 (Android 16), Linux 6.12 (GKI).

## Upstream Baseline

- **ACK**: AOSP `kernel/common`, branch `android16-6.12-2026-06`, tag
  `android16-6.12-2026-06_r3` (commit `8a69376da734`, Linux **6.12.81**).
  Full upstream ACK commit history is preserved.
- **Qualcomm CLO msm wiring**: vendor manifest
  `LA.VENDOR.16.2.1.r1-11800-LAHAINA.0` (KERNEL.PLATFORM.5.0), from
  `https://git.codelinaro.org/clo/la`:
  - `kernel/common` `ks-kernel.lnx.5.0.r81-rel` (`d4c55b36fc97`):
    ACK `android16-6.12-2026-06_r3` plus CLO kernel patches (DMA/swiotlb and
    IOMMU vendor hooks, lockdep/RCU/mm fixes, kbuild/bazel glue).
  - `kernel/qcom` (soc-repo) `kernel.lnx.6.12.r70-rel` (`46f13428ae2d`):
    Qualcomm overlay — `Kconfig.msm`, `Kconfig.ext`, `ack2soc`,
    `build.config.msm.*` and Qualcomm driver sources — flattened onto the
    ACK tree (core files keep the ACK version, Qualcomm driver paths take
    the soc-repo version, per-directory Makefiles are merged).

## Branches

- `android16-6.12-2026-06`: pure ACK common kernel (upstream reference).
- `lineage-24.0-6.12-clo`: pure upstream baseline — ACK
  `android16-6.12-2026-06_r3` + CLO msm wiring, no OEM modifications.
- `lineage-24.0-6.12`: distribution branch for Samsung SM8350 LineageOS 24
  bringup (baseline + Samsung drivers, defconfigs and build hooks).
- `lineage-23.0` / `lineage-24.0`: legacy 5.4 kernel, unchanged.

## Companion Repositories

- External Qualcomm modules:
  `https://github.com/LucasBlackLu/android_kernel_samsung_sm8350-modules`
- SoC devicetrees:
  `https://github.com/LucasBlackLu/android_kernel_samsung_sm8350-devietrees`