<!-- SPDX-License-Identifier: MIT -->
# Samsung Galaxy S21 5G (Exynos, `o1s`) bring-up notes

Stage 0: stock/hardware facts from one unlocked, rooted Samsung Galaxy S21 5G
(`SM-G991B`), read over `adb` + `su`, newest first. Nothing has been written to
the phone by Omamobile. Raw captures (`getprop`, `live.dtb`/`live.dts`,
`/proc/iomem`, `/proc/interrupts`, `/proc/partitions`, `dmesg`, `/sys/bus/*`)
stay off the repository, in `~/android/reference/o1s-stock/`; only verified
facts are quoted here, with no serial numbers, IMEIs, MAC addresses, SSIDs or
account names.

## 2026-12-25: stage 0 hardware capture (read-only, adb + root)

Captured live hardware state while running a custom Android 16 ROM
(`BP2A.250605.031.A3.S901BXXSOGZH3`, kernel `5.4.302-ChicletKernel-UPSTREAM-v7-VANILLA`,
Magisk `uid=0` root).

- **Prop spoofing vs real hardware:** the custom ROM spoofs
  `ro.product.model=SM-S901B`, `ro.product.device=r0s` and
  `ro.boot.verifiedbootstate=green` in userspace properties. Hardware and
  bootloader sources (`ro.boot.em.model=SM-G991B`, `ro.product.vendor.device=o1s`,
  `ro.bootloader=G991BXXSJHZC2`, `/sys/devices/soc0/machine`, `/proc/cmdline`
  and `/sys/firmware/fdt`) confirm `SM-G991B` (`o1s`) on `EXYNOS2100`, with an
  unlocked bootloader (`androidboot.warranty_bit=1`,
  `androidboot.verifiedbootstate=orange`).
- **SoC / RAM:** `EXYNOS2100` (`soc0/revision=17`), 8 GB RAM
  (`MemTotal: 7375776 kB`).
- **Display:** `1080x2400` at `480 dpi`, panel ID `0xa10104` (`SDC_A10104`),
  bootloader framebuffer at `0xfa000000`.
- **Layout:** single-slot (non-A/B: `ro.boot.slot_suffix` and
  `ro.build.ab_update` are empty), dynamic partitions (`super`), Samsung S-BOOT
  with Download Mode (Heimdall/Odin), no fastboot.

### Storage and partitions

Read from `/proc/partitions` and `/dev/block/by-name` (`13100000.ufs`). Storage
is **256 GB UFS** across five LUNs (`sda` through `sde`):

| LUN | Size (1 KiB blocks) | Holds |
| --- | --- | --- |
| `sda` | 249,892,864 (~238.3 GiB) | 34 partitions: `efs` (`sda1`), `sec_efs` (`sda2`), `steady` (`sda3`), `param` (`sda4`), `up_param` (`sda5`), `keystorage` (`sda6`), `bota` (`sda7`), `harx` (`sda8`), `uh` (`sda9`), `uhcfg` (`sda10`), `dtbo` (`sda11`), `blcmd` (`sda12`), `boot` (`sda13`), `vendor_boot` (`sda14`), `recovery` (`sda15`), `radio` (`sda16`), `cp_debug` (`sda17`), `nad_refer` (`sda18`), `persistent` (`sda19`), `misc` (`sda20`), `keyrefuge` (`sda21`), `dqmdbg` (`sda22`), `vbmeta` (`sda23`), `vbmeta_system` (`sda24`), `metadata` (`sda25`), `fmp_selftest` (`sda26`), `reserved` (`sda27`), `super` (`sda28`), `prism` (`sda29`), `optics` (`sda30`), `cache` (`sda31`), `omr` (`sda32`), `spu` (`sda33`), `userdata` (`sda34`) |
| `sdb` | 4,096 (4 MiB) | raw LUN (bootloader / firmware) |
| `sdc` | 4,096 (4 MiB) | raw LUN (bootloader / firmware) |
| `sdd` | 8,192 (8 MiB) | `cpefs` (`sdd1`, 6 MiB) |
| `sde` | 20,480 (20 MiB) | raw LUN |

What this means for the port:

- **Single-slot Samsung boot chain:** there are no `_a`/`_b` slots and no
  `fastboot`. `device.conf` is guarded with `BOOT_METHOD=ram-only`,
  `BOOT_IMAGES=""` and `UFS_RW=""` so generic Omamobile image/flash/push/install
  commands refuse it.
- **Protected partitions:** `efs`, `sec_efs`, `cpefs`, `param`, `up_param`,
  `steady`, `persistent`, `keystorage`, `keyrefuge`, `vbmeta`, `vbmeta_system`,
  `bota`, `harx`, `uh`, `uhcfg`, `sdb`, `sdc`, `sde` are never written.
