<!-- SPDX-License-Identifier: MIT -->
# Samsung Galaxy S21 5G (Exynos, `o1s`) bring-up notes

Bring-up notes for one unlocked, rooted Samsung Galaxy S21 5G (`SM-G991B`),
newest first. For M1/M2a testing, only the `recovery` partition (`sda15`) was
flashed with a locally built test image; `boot` (`sda13`), `vendor_boot`
(`sda14`), `userdata` (`sda34`), and all protected/NV partitions remain
untouched. Raw captures (`getprop`, `live.dtb`/`live.dts`, `/proc/iomem`,
`/proc/interrupts`, `/proc/partitions`, `dmesg`, `/sys/bus/*`) and partition
backups stay off the repository, in `~/android/reference/o1s-stock/` and
`~/android/reference/o1s-nv-backup/`; only verified facts are quoted here, with
no serial numbers, IMEIs, MAC addresses, SSIDs or account names.

## 2026-12-25: M3a touchscreen, hardware keys, pinctrl, and ACPM PMIC rails

M3a brings up Exynos 2100 pinctrl (`ALIVE` + `PERIC0`), hardware Volume keys,
ACPM IPC + S2MPS23/S2MPS24 PMIC touchscreen rails, and the `s6sy761`
touchscreen on mainline Linux `7.3.0-rc6` (`omamobile-exynos2100-o1s-m3a-input`,
commits `f8ac67283`, `f5c9b5303`, `a3e64de83`, `fe1e59b73` in the contributor's
kernel fork).

- **Pinctrl & hardware keys [V]:**
  - Added `samsung,exynos2100-pinctrl` (`ALIVE` `0x14ec0000` `gpa0`–`gpa4` +
    `PERIC0` `0x10430000` `gpp0`–`gpp5`) in `pinctrl-exynos-arm64.c`.
  - Enabled `gpio-keys` (`KEY_VOLUMEUP` on `gpa0-3`, `KEY_VOLUMEDOWN` on
    `gpa0-4`), exposed as `/dev/input/event1`.
- **ACPM IPC & PMIC touchscreen rails [V]:**
  - Added `samsung,exynos2100-acpm-ipc` (`initdata-base` `0x8000` in
    `exynos-acpm.c`), `apm_sram` at `0x02039000` (without `mmio-sram` to avoid
    conflicting SRAM mappings), and `ap2apm_mailbox` at `0x15900000` using
    `samsung,exynos850-mbox` (`INTGR0 = 0x08 << 16`; `google,gs101-mbox`
    timed out with `-ETIME`). Probed `15 channels, 14 usable`.
  - Added minimal `s2mps23-acpm` regulator driver (`CONFIG_REGULATOR_S2MPS23_ACPM=y`)
    powering `s2mps23` `LDO27` (`tsp_io` `1.8V`, reg `0x5f`) and `s2mps24`
    `LDO21` (`tsp_avdd` `3.0V`, reg `0x54`).
- **Touchscreen (`s6sy761`) & M3a boot verification [V]:**
  - Enabled `usi_8` (`0x105d00c0`) + `hsi2c_8` (`0x105d0000`, `400 kHz`) and
    `samsung,s6sy761` at `0x48` (`gpa1-0` IRQ), probing cleanly as
    `/dev/input/event0`.
  - Packed `recovery-o1s-m3a.img` (`31957008` bytes / `30.48 MiB`,
    `SHA256=783f738f8805cf43eed6d0b7bc8bd536e93d6203a78d872d05ea67e3c7e798f5`,
    `exynos2100-o1s.dtb` compiled with `DTC_FLAGS=-@`) and verified live
    touch + Volume keys in Omarchy/Hyprland (currently software-rendered on
    `simpledrm` + `llvmpipe`, pending M3b Mali-G78 `panfrost` + `cpufreq`).

## 2026-12-25: M2b Arch Linux ARM + Omarchy + Hyprland boots from `userdata` (`sda34`)

M2b builds and boots the full Arch Linux ARM + Omarchy + Hyprland rootfs on
`userdata` (`sda34`) while keeping all other 38 UFS nodes strictly read-only.

- **Device package & rootfs build [V]:**
  - Added `packages/omamobile-device-o1s/` (`omamobile-device-o1s 0.1.0-1`)
    with `usb0` `systemd-networkd` (`172.16.42.1/24`, `Metric=900`),
    NetworkManager unmanaged `usb0`, `sshd` config/sysusers, masked
    `systemd-firstboot.service`, and `no-suspend`/`no-idle` logind/sleep
    configs.
  - Built `out/o1s/omamobile-rootfs-o1s-2026.12.25-aarch64.img.zst` (`3.1 GiB`
    compressed; `8977 MiB` of files in an `11584 MiB` `ext4` image labeled
    `omamobile-root`, kernel modules `7.3.0-rc6-omamobile-push1-g81f84c8c7d4e-dirty`,
    Omarchy `4.5.0-3` with 42 Omamobile patches applied, Hyprland `0.57.0-3.7`,
    Mesa `1:26.2.4-1.4`). All **18/18** `tests/rootfs-smoke` checks passed.
- **M2b recovery boot image (`recovery-o1s-m2b.img`) [V]:**
  - Built `31948816` bytes (`30.47 MiB`,
    `SHA256=46bf2bcc716286e96ebb01249e465424c042b795f6ed1fd90577accdff9db586`)
    with `etc/omamobile-ufs-rw` = `userdata` and `etc/omamobile-root-label` =
    `omamobile-root`, flashed to `RECOVERY`.
- **Live Arch Linux ARM + Omarchy boot on `SM-G991B` [V]:**
  - Streamed `omamobile-root` (`12146704384` bytes / `11.3 GiB`) into
    `/dev/sda34` over USB NCM SSH and configured `firstboot.conf`.
  - On reboot into `RECOVERY`, the initramfs grew `/dev/sda34` to `222G`
    (`8.6G` used, `211G` free), removed `/dev/sda`, left `sda34` `ro=0` and
    **38/38** other UFS nodes `ro=1`, and `switch_root`ed into Omarchy.
  - `omamobile-firstboot.service` exited `0/SUCCESS`; `sddm.service` launched
    `omarchy.desktop` (`uwsm` + `Hyprland` + `quickshell`) on `card0-Unknown-1`
    (`simpledrm`).
  - Automated `DECON0 TRIG_CON` (`0x19f00030 -> 0x00003061`) locally on the
    live device via `omamobile-o1s-display-trig.service`, confirming the Omarchy
    lock screen on the OLED panel, and staged `simpledrm` Hyprland configs
    (`monitors.lua` `2.25x` scale, `looknfeel.lua` blur/shadow/animations
    disabled) locally on the device (not yet packaged in
    `omamobile-device-o1s`).

## 2026-12-25: M2a UFS storage (HS-G4 2-lane) behind read-only guard

M2a enables the Exynos 2100 UFS host controller (`13100000.ufs`) and PHY
(`13104000`) on mainline Linux `7.3.0-rc6` (`omamobile-exynos2100-o1s-m2-ufs`,
commits `31aeafe29` and `81f84c8c7` in the contributor's kernel fork), while
keeping every block device strictly read-only (`ro=1`).

- **Driver & DT bring-up [V]:**
  - `drivers/ufs/host/ufs-exynos.c`: added `UFS_EXYNOS2100_SHARABLE`
    (`BIT(21) | BIT(20)` = `0x300000`) and `exynos2100_ufs_drvs` matched by
    `samsung,exynos2100-ufs`, using `gs101` UTRD/PRDT/OCS quirks,
    `UFSHCD_QUIRK_BROKEN_AUTO_HIBERN8`, and `gs101_ufs_pre_link` (`gs201` quirks
    failed link bring-up with `NOP OUT failed -22`).
  - `arch/arm64/boot/dts/exynos/exynos2100.dtsi` & `exynos2100-o1s.dts`: wired
    `200 MHz` `ufs_core_clk` (`26 MHz` failed with `not available pclk range`),
    `sysreg_hsi1_ufs@11020000`, `ufs_0_phy@13104000` (`google,gs101-ufs-phy` +
    PMU `0x728`), and `ufs_0@13100000`; enabled `&ufs_0_phy` and `&ufs_0` on
    `o1s`.
- **Boot & UFS verification (`recovery-o1s-m2a.img`) [V]:**
  - Built `32243728` bytes (`30.75 MiB`,
    `SHA256=9803a11e444b0cf0b54755964d529511aeef53c6c6cdf69711252e96fc8abe38`),
    flashed to `RECOVERY`, and booted into the live `1080x2400` OLED console +
    USB NCM SSH.
  - `exynos-ufshc 13100000.ufs: Power mode changed to : FAST series_B G_4 L_2`.
  - Enumerated `SAMSUNG KLUEG8UHDC-B0E1`: 5 LUNs (`sda` 256 GB / 238 GiB,
    `sdb` 4 MiB, `sdc` 4 MiB, `sdd` 8 MiB, `sde` 20 MiB) and 35 partitions
    (`sda1`–`sda34`, `sdd1`).
  - Verified fail-closed `ufs-ro` guard: `/dev/sda` whole-disk node removed and
    39/39 individual partitions and raw LUNs (`sda1`–`sda34`, `sdb`, `sdc`,
    `sdd`, `sdd1`, `sde`) locked `ro=1`.
- **M0b `efs` (`sda1`) completion [V]:**
  - Pulled `/dev/sda1` unmounted over SSH into
    `~/android/reference/o1s-nv-backup/efs-unmounted.img` (`20M`, `chmod 444`)
    and verified bit-for-bit against the device (`SHA256=14d4b14994e414d6abd731e815add1b817444a8f47d5c2b13e0e8188fc354060`,
    saved to `efs-unmounted.sha256`), completing 36/36 M0b partition backups.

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
