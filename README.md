# Kernel source: onn. 11 Tablet Pro (SM6225)

Kernel source for the **onn. 11 Tablet Pro**: the Android Common Kernel `android13-5.15` (GKI),
with its full upstream history and a small set of device commits on top.

| | |
|---|---|
| Device | onn. 11 Tablet Pro (Walmart), BOE `100146660` |
| Codename | `onn11TabletPro` |
| SoC | Qualcomm SM6225 (`khaje`, platform `bengal`), Adreno 610 |
| Kernel | GKI `android13-5.15`, KMI generation 8, Linux 5.15 |
| Boot | boot header v4, `init_boot` + `vendor_boot`, Virtual A/B |
| Stock | Android 14, vendor build `049` |
| Build system | Kleaf (Bazel), Clang/LLVM `r450784e` |

This tree builds the **GKI kernel** (`Image` for `boot`) and the GKI modules that ship in
`system_dlkm` (zram, zsmalloc and the rest). The Qualcomm vendor modules (display, touch,
charger, audio and so on) are not in this tree: they come from the stock `vendor_boot` and
`vendor_dlkm`, and load against this kernel because it keeps the GKI KMI.

## Upstream

| | |
|---|---|
| Upstream | <https://android.googlesource.com/kernel/common> |
| Upstream branches | `android13-5.15-2026-09`, `android13-5.15-2026-12` (mirrored here unchanged) |
| Device branch | `lineage-23.2` (default) |

This is not a GitHub fork. The device branch keeps Google's history as is and takes upstream
updates as `Merge branch 'android13-5.15-…'` / `Merge tag 'ASB-…'` commits, never as rebases.
The `android13-5.15-*` branches are plain copies of upstream and carry no device commits.

```sh
git remote add upstream https://android.googlesource.com/kernel/common
git fetch upstream android13-5.15-2026-12
```

## Changes on top of upstream

| Area | Commits | Why |
|---|---|---|
| zram | `UPSTREAM:` / `BACKPORT:` of mainline zram multi-compression (recompression, `recomp_algorithm`, `recompress`, `algo=` parameter) and the follow-up fixes | keep hot pages in lz4 and recompress idle pages with zstd |
| zsmalloc | `zs_lookup_class_index()` (from the mainline backport) and its entry in `abi_gki_aarch64_qcom` | zram recompression calls it; listing it keeps the export in the GKI symbol list |
| `gki_defconfig` | `CONFIG_LRU_GEN_ENABLED`, `CONFIG_ZRAM_DEF_COMP_LZ4`, `CONFIG_ZRAM_MULTI_COMP` | MGLRU on from boot; lz4 by default; zram multi-compression. Only `zram.ko` and the defaults change, not the KMI |
| kheaders | `kheaders: Dereference Bazel sandbox symlinks` | under Kleaf, `CONFIG_IKHEADERS` archived symlinks into the build sandbox instead of the headers |

`git log --no-merges upstream/android13-5.15-2026-12..lineage-23.2` lists them all.

## Build

The kernel builds with Kleaf from the `kernel` branch of
[android_manifest](https://github.com/kewb/android_manifest). That manifest pins every
project to the commits Google's `kernel/superproject` records for
`common-android13-5.15-2026-12`, except `common`, which is this repository.

```sh
mkdir kernel && cd kernel
repo init -u https://github.com/kewb/android_manifest -b kernel
repo sync -c -j8
tools/bazel run //common:kernel_aarch64_dist -- --dist_dir=out/dist
```

The kernel is built with Clang/LLVM only (`LLVM=1` in `build.config.common`, clang
`r450784e` from `build.config.constants`); GCC is not supported for GKI.

`out/dist` then holds `Image` and the GKI modules. Before you flash a
kernel built this way, check it against the stock KMI (`k1-gate1.sh` in
[onn11tabletpro_firmware_tools](https://github.com/kewb/onn11tabletpro_firmware_tools)):
a kernel that breaks the KMI leaves the stock vendor modules unable to load, and the device
will not boot.

For a LineageOS build, stage the result into `device/boe/onn11TabletPro-kernel` as the
device tree's README describes.

## Part of the onn11TabletPro project

| Repository | Branch | Contents |
|---|---|---|
| [android_manifest](https://github.com/kewb/android_manifest) | `main`, `kernel`, `lineage-23.2`, `twrp-14.1` | manifests and project overview |
| [android_device_boe_onn11tabletpro](https://github.com/kewb/android_device_boe_onn11tabletpro) | `lineage-23.2`, `twrp-14.1` | device tree |
| [android_vendor_boe_onn11tabletpro](https://github.com/kewb/android_vendor_boe_onn11tabletpro) | `lineage-23.2` | proprietary vendor files |
| **android_kernel_boe_sm6225** | `lineage-23.2` | this repository |
| [onn11tabletpro_firmware_tools](https://github.com/kewb/onn11tabletpro_firmware_tools) | `main` | host tools for stock firmware, partitions and boot images |

## Contributing

Commits follow the Android Common Kernel tags: `UPSTREAM:`, `BACKPORT:`, `FROMGIT:`,
`FROMLIST:` and `ANDROID:` for patches from upstream Linux or Android, and `onn11:` for
device-only changes. Each commit carries a `Signed-off-by:` line. Google's full patch
requirements are in upstream's
[README.md](https://android.googlesource.com/kernel/common/+/refs/heads/android13-5.15/README.md),
which this file replaces.

## License

GPL-2.0, like the Linux kernel. See `COPYING` and `LICENSES/`.
