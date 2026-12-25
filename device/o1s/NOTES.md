<!-- SPDX-License-Identifier: MIT -->
# Samsung Galaxy S21 5G (Exynos, `o1s`) bring-up notes

Bring-up notes for one unlocked, rooted Samsung Galaxy S21 5G (`SM-G991B`),
newest first. For M1 testing, only the `recovery` partition (`sda15`) was
flashed with a locally built test image; `boot` (`sda13`), `vendor_boot`
(`sda14`), `userdata` (`sda34`), and all protected/NV partitions remain
untouched. Raw captures (`getprop`, `live.dtb`/`live.dts`, `/proc/iomem`,
`/proc/interrupts`, `/proc/partitions`, `dmesg`, `/sys/bus/*`) and partition
backups stay off the repository, in `~/android/reference/o1s-stock/` and
`~/android/reference/o1s-nv-backup/`; only verified facts are quoted here, with
no serial numbers, IMEIs, MAC addresses, SSIDs or account names.

## 2026-12-25: M1 first light — mainline Linux 7.3.0-rc6 boots with OLED console and USB SSH

Mainline Linux `7.3.0-rc6-omamobile-push1` (branch
`omamobile-exynos2100-o1s-m1`, commit `75305e98b` in the contributor's kernel
fork) booted directly on the Galaxy S21 5G (`SM-G991B`, `o1s`) via a locally
packed `recovery` image (`sda15`, built offline while `device.conf` remains on
`BOOT_METHOD=ram-only`), keeping `boot` (`sda13`) and `vendor_boot` (`sda14`)
untouched. Verified with all 8 CPUs online, `6.8G` `MemTotal` (`6.7G`
available via `free -h`), live `simpledrm` console on the `1080x2400` OLED
panel, and USB NCM SSH.

- **S-BOOT `recovery` v2 boot requirements (`[V]`):**
  - Android Boot Image v2 (`page_size=4096`, `header_size=1660`,
    `kernel_addr=0x10008000`, `ramdisk_addr=0x14000000`,
    `tags_addr=0x10000000`, `dtb_addr=0x110000000` (verbatim from
    `recovery.img`'s v2 header), `os_version=0x1c00063c`), with
    `DT_TABLE_MAGIC` (`0xd7b7ab1e`) wrappers for both `rec_dtbo` and `dtb`
    plus the `SEANDROIDENFORCE` trailer.
  - Kernel `Image` header `image_size` must fit under S-BOOT's ~32 MiB limit
    (slimmed from 42.06 MiB to 25.75 MiB via `device/o1s/kernel.config`,
    `recovery-o1s-m1.img` 30.46 MiB).
  - Base DTB (`exynos2100-o1s.dtb`) compiled with `-@` (`__symbols__`), root
    `#address-cells = <2>; #size-cells = <1>;`, `dtb-hw_rev = <0x00>;`,
    `dtb-hw_rev_end = <0xff>;`, `/ect` (`parameter_address = <0x90000000>`,
    `parameter_size = <0x52000>`), and all 8 symbols targeted by S-BOOT's
    embedded DPM overlay (verified from `sdb.img`): `dpm`, `dss`,
    `log_arrdumpreset`, `log_arrdumppanic`, `log_fatal`, `ehld_dbgc`, `itmon`,
    and `memlogger_policy`.
- **USB gadget & SSH (`[V]`):** `usbdrd_phy0@10c00000`
  (`samsung,exynos990-usbdrd-phy`, PMU syscon `0x15860000` offset `0x72c`)
  wired to `usb@10e00000` (`snps,dwc3`) brings up the USB NCM gadget and
  Dropbear SSH in ~0.38 s (`omamobile: USB gadget up on 10e00000.usb`).
- **Display console (`[V]`):** `simple-framebuffer` at `0xfa000000` (`1080x2400`
  `a8r8g8b8`) binds `simpledrm` (`/dev/fb0`, `/dev/dri/card0`). Reading
  `DECON0` `TRIG_CON` (`0x19f00030`) over SSH returned `0x00003071` (hardware
  trigger masked via bit 4); writing `0x00003061` manually over SSH
  (`/tmp/devmem 0x19f00030 0x3061`) unmasked the panel and displayed the live
  Linux console and blinking cursor on the OLED (`SIMPLEFB_TRIG_CON` is not
  yet set in `device.conf` while `BOOT_METHOD=ram-only`).
- **Storage guard (`[V]`):** `initramfs/init`'s `ufs-ro` guard ran fail-closed
  (`every partition read-only`); no UFS disks are enumerated yet in M1
  (`13100000.ufs` is M2).
- **Watchdogs & `ramoops` (`[V]`/`[I]`):** `watchdog_cl0@10050000`
  (`samsung,exynos990-wdt`) probed on hardware (`s3c2410-wdt`);
  `watchdog_cl1@10060000` was added to `exynos2100.dtsi` (not yet booted on
  hardware). `ramoops@8f000000` (`pstore` console) was wired in
  `exynos2100-o1s.dts` and `device/o1s/kernel.config`, but remained unverified
  across reboots as the reference TWRP kernel did not probe `ramoops`.

## 2026-12-25: M0b off-device partition & NV backup

Before any M1 flash, copied all 36 non-`userdata`/`super` partitions and raw
LUNs (`sdb`, `sdc`, `sde`) read-only over rooted `adb` into
`~/android/reference/o1s-nv-backup/` (2.3 GiB, `chmod 444`, never committed).
Cross-checked `SHA256SUMS` against on-phone `sha256sum`: 35/36 matched
bit-for-bit (`boot`, `vendor_boot`, `recovery`, `dtbo`, `param`, `up_param`,
`sec_efs`, `cpefs`, `radio`, `vbmeta`, `vbmeta_system`, `sdb`, `sdc`, `sde`);
only live-mounted `efs` differed while booted in Android. Verified Download Mode
restore of the backed-up `recovery.img` (TWRP) via `heimdall` before
proceeding; full offline stock `G991BXXSJHZC2` Odin/Heimdall firmware
download remains pending before any `boot` or `userdata` work (M2+).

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
