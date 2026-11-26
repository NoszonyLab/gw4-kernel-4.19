# Galaxy Watch4 kernel 4.19 with CIP

The Samsung Galaxy Watch4 kernel (Exynos W920, s5e5515, Linux 4.19.151) brought up to date with the
[Civil Infrastructure Platform](https://www.cip-project.org/) SLTS 4.19 kernel: every stable release
from 4.19.152 to 4.19.325, plus the CIP backports after the end of 4.19.y. Current base:
`v4.19.325-cip137`.

## Branches

| Branch | Watch | Bootloader | Contents | Status |
|---|---|---|---|---|
| `main` | SM-R860 and SM-R870 | any | Samsung source + CIP + the fixes below | builds |
| `r870-bl2` | SM-R870 (44 mm) | **rev2 only** | `main` + Samsung's SM-R870 device tree and defconfig + the watch patches | boots on One UI 6 Watch `R870XXU1IYI1` |
| `r860-bl2` | SM-R860 (40 mm) | **rev2 only** | `main` + the watch patches | builds, **not booted yet** |

On the SM-R870 the kernel was checked after boot for: both cores online, Wi-Fi, root (Magisk), the
charge limit, the display, the sensor hub and the memlogger, with no new warnings against the 4.19.151
kernel. Deep sleep, GPS and Samsung Health have not been checked again on this kernel.

**Bootloader rev2** is the bootloader with binary and anti-rollback version 2: `R870XXS2JZG3` and
`R860XXS2JZG3`, the bootloader of One UI 8 Watch, made for the 5.15 kernel. The `-bl2` branches carry
the changes a 4.19 kernel needs to run on it (see below). They are written for, and tested with, that
bootloader only. Do not flash a kernel from a `-bl2` branch on a watch with bootloader rev1.

`main` has no watch patches and does not depend on the bootloader. It is what Samsung published, merged
with CIP, plus the fixes for the problems the merge brought (below).

There is no separate SM-R860 commit from Samsung: Samsung published the full common source as the
SM-R860 package, with the SM-R860 device tree (`freshbs`) and `exynos5515-freshbs_defconfig` in it,
and the SM-R870 as a small package with its device tree (`freshbl`) and defconfig only.

## History

```
v4.19.151                                   upstream stable, the merge base
└─ Import Samsung R860XXU1IXK1              tag samsung/R860XXU1IXK1
   └─ Update to Samsung IYI1                tag samsung/R860XXU1IYI1
      └─ Merge CIP v4.19.325-cip137         conflict resolution described in the merge commit
         ├─ .gitignore files restored
         ├─ fixes for two bugs in the CIP backports (below)
         └─ main
            ├─ r870-bl2: SM-R870 device tree and defconfig, watch patches
            └─ r860-bl2: watch patches
```

The Samsung commits are the archives from [opensource.samsung.com](https://opensource.samsung.com/)
byte for byte; the commit messages give the upload ids and checksums. Only the file modes differ (the
archives mark almost every file executable).

### Conflict resolution

Samsung's tree is the Android Common Kernel plus vendor code, and in places newer than 4.19 (fscrypt,
f2fs, erofs, random, binder). The rule for every conflict: keep Samsung's behaviour, apply a CIP fix
where Samsung does not already have it, and port it by hand where Samsung's newer code has the same bug.
The merge commit lists the decisions, including the CIP commits that were not applied and why.

### Fixes on top of CIP

Separate commits on `main`, for bugs in the 4.19 backports of CIP and for a CIP change that breaks the
Samsung code:

- `fs: do not unlock s_umount through an error pointer in do_new_mount`: mounting with an empty
  subtype (`-t fuse.`) dereferenced an error pointer.
- `usb: dwc3: gadget: set connected again after a bus reset`: after the first bus reset the gadget
  stayed "disconnected", so ep0 gave back stalled requests with the wrong status and isochronous
  transfers did not start.
- `dma-coherent: accept the same reserved pool assigned to a device again`: Samsung assigns a device's
  reserved memory when the device is created and again in the driver's probe; with the CIP change
  that reports a failed assignment, the second one failed and the kernel panicked at boot.

## Watch patches (`-bl2` branches)

| Patch | Needs bootloader rev2 |
|---|---|
| `acpm_ipc`: request the IRQ after the device is set up | yes |
| `mcd_panel`: always run the panel init sequence in the kernel | yes |
| `s5e5515 pmucal`: leave the core INT_EN bits to the firmware | yes |
| `exynos-cpupm`: use the fast monotonic clock for the sleep length | no |
| `arm64: psci`: park cores whose CPU_OFF returns, restart them on CPU up | yes |
| `arm64: sleep`: hash the MPIDR as it is for sleep_save_stash | yes |
| `exynos-cpupm`: port the 5.15 driver for the rev2 EL3 and APM firmware | yes |
| `battery_v2`: add the batt_full_capacity charge limit | no |
| `decon`: show a boot splash on a panel handed over blank | yes |

Each commit message explains the problem and the change.

## Building

Toolchain: AOSP clang `clang-r383902` and binutils 2.27 (`aarch64-linux-android-4.9`), as Samsung uses.

```bash
export ARCH=arm64 PLATFORM_VERSION=14 ANDROID_MAJOR_VERSION=u
make O=out CC=clang CLANG_TRIPLE=aarch64-linux-gnu- \
     CROSS_COMPILE=aarch64-linux-android- exynos5515-freshbl_defconfig   # SM-R870
make O=out CC=clang CLANG_TRIPLE=aarch64-linux-gnu- \
     CROSS_COMPILE=aarch64-linux-android-
```

Use `exynos5515-freshbs_defconfig` for the SM-R860. On bootloader rev2 the Samsung hypervisor clients
must be off (`CONFIG_UH`, `RKP`, `KDP`, `KDP_CRED`, `KDP_NS`, `KDP_DMAP`), because the rev2 hypervisor
expects the 5.15 kernel. The host programs of the 4.19 tree need `HOSTCFLAGS=-fcommon` with GCC 10 or
later.

## License

GPL-2.0, as the Linux kernel (`COPYING`). Firmware blobs in `firmware/` and the vendor drivers are as
Samsung published them.
