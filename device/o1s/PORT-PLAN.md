<!-- SPDX-License-Identifier: MIT -->
# Omamobile — Samsung Galaxy S21 5G (Exynos, `o1s`, `SM-G991B`) Port Plan

- **Status (`2026-12-25`):** **M3a Touch & Buttons achieved** on mainline Linux
  `7.3.0-rc6` (`omamobile-exynos2100-o1s-m3a-input`, commits `f8ac67283`,
  `f5c9b5303`, `a3e64de83`, `fe1e59b73`, `SM-G991B`, `G991BXXSJHZC2`, booted via
  `recovery` `sda15` into `omamobile-root` on `userdata` `sda34` with
  `boot`/`vendor_boot` untouched). Verified `ALIVE` + `PERIC0` pinctrl,
  `gpio-keys` (`/dev/input/event1`), `exynos-acpm-protocol` (`15 channels, 14
  usable` via `samsung,exynos850-mbox`), `s2mps23-acpm` PMIC rails (`tsp_io`
  `1.8V` + `tsp_avdd` `3.0V`), and `s6sy761` touchscreen (`hsi2c_8@0x48`,
  `/dev/input/event0`) working live in Omarchy/Hyprland (currently
  software-rendered on `simpledrm` + `llvmpipe`, pending M3b GPU/cpufreq).
  Details: [NOTES.md](NOTES.md) and
  [HARDWARE-DISCOVERY.md](HARDWARE-DISCOVERY.md).

---

## Single-Slot Safety Checklist (`CONTRIBUTING.md` §3.1)

`o1s` is a single-slot (non-A/B) Samsung phone with no fastboot; images are
flashed in Samsung Download Mode via Heimdall or Odin. Accordingly,
`device/o1s/device.conf` stays on `BOOT_METHOD=ram-only`, `BOOT_IMAGES=""` and
`UFS_RW=""` so generic Omamobile tools refuse to touch the device until a
single-slot policy and storage guard path are agreed.

1. **Prerequisites before flashing anything beyond `recovery` M1/M2a (`boot` / `userdata`):**
   - Download and checksum-verify the exact stock Samsung firmware package
     matching the installed bootloader (`G991BXXSJHZC2`) as the offline restore
     path (M2b `userdata` `sda34` testing proceeded with the full stock
     package download waived/pending because `boot`, `vendor_boot`, `super`,
     and all protected/NV partitions remain untouched and 36/36 backups are
     verified; required before any `boot`/`vendor_boot` flash).
   - Take a full read-only off-device backup of every partition except
     `userdata` and `super` (the raw LUNs `sdb`, `sdc` and `sde` included),
     checked against `sha256sum` taken on the phone, into
     `~/android/reference/o1s-nv-backup/` (never committed), including an
     unmounted `efs` backup matching its checksum (completed in M2a via
     `efs-unmounted.img` + `efs-unmounted.sha256`).
2. **Never-touch partitions:**
   - Never write `efs`, `sec_efs`, `cpefs`, `param`, `up_param` (signature-checked
     by S-BOOT), `steady`, `persistent`, `keystorage`, `keyrefuge`, `bota`,
     `harx`, `uh`, `uhcfg`, `sdb`, `sdc`, `sde` or `vbmeta*` (except stock
     restore).
3. **Power/charging hazard under mainline:**
   - Until `MAX77705` charger/fuel-gauge and `PCA9468` drivers are working on
     mainline, never leave the phone charging unattended while running a
     mainline kernel.
4. **Button-by-button way back to stock Android (Download Mode):**
   1. Power the phone completely off (or force restart by holding
      **Power + Volume Down** for ~7–10 s until the screen goes black).
   2. Hold **Volume Up + Volume Down** together and plug in the USB-C cable
      from the PC to enter Samsung **Download Mode**.
   3. Press **Volume Up** once at the warning screen to continue.
   4. Restore the verified stock `G991BXXSJHZC2` firmware (`BL`, `AP`, `CP`,
      `CSC`) using Odin or Heimdall.

---

## Bring-Up Milestones

| Stage | Goal | Exit criteria | Status |
| --- | --- | --- | --- |
| **M0** | Stage 0 rooted capture (`live.dts`, `dmesg`, `/proc/iomem`, `/vendor/firmware` list), guarded descriptor, hardware map | `device.conf`, `NOTES.md`, `HARDWARE-DISCOVERY.md`, `PORT-PLAN.md`, `docs/DEVICES.md`, `tools/pr-check` pass | **Done** (`o1s-stage0`) |
| **M0b** | Off-device NV/partition backup (`efs`, `sec_efs`, `cpefs`, `param`, `up_param`, `sdb`/`sdc`/`sde`, etc.) + `SHA256SUMS` | Verified read-only backup in `~/android/reference/o1s-nv-backup/` | **Done** (36/36 bit-for-bit, including unmounted `efs` `efs-unmounted.img`) |
| **M1** | **First light:** `S-BOOT -> mainline Linux` (`exynos2100-o1s.dts`) + shared Omamobile initramfs | Framebuffer console (`simple-framebuffer` at `0xfa000000`, `DECON0 TRIG_CON` `0x19f00030` -> `0x00003061` manual SSH write) + **USB gadget networking** working | **Done** (`7.3.0-rc6-omamobile-push1`, `75305e98b`) |
| **M2a** | **Read-only UFS:** Exynos 2100 UFS driver (`13100000.ufs`) + `ufs-ro` guard | `SAMSUNG KLUEG8UHDC-B0E1` enumerated at `FAST series_B G_4 L_2` across 5 LUNs / 35 partitions with 39/39 `ro=1` and `/dev/sda` removed | **Done** (`omamobile-exynos2100-o1s-m2-ufs`, `31aeafe29` / `81f84c8c7`) |
| **M2b** | **Rootfs on `userdata`:** Arch Linux ARM + Hyprland + Omarchy on `sda34` | Arch Linux ARM + Omarchy boots from `userdata` (`sda34`) with all non-`userdata` UFS partitions `ro=1` | **Done** (`omamobile-rootfs-o1s-2026.12.25-aarch64`, `o1s-m2b-rootfs`) |
| **M3a** | **Input & PMIC rails:** `ALIVE`+`PERIC0` pinctrl, `gpio-keys`, ACPM IPC + `s2mps23`/`s2mps24` rails, `s6sy761` touchscreen (`hsi2c_8@0x48`) | Touch (`/dev/input/event0`) + Volume keys (`/dev/input/event1`) working live in Omarchy | **Done** (`omamobile-exynos2100-o1s-m3a-input`, `fe1e59b73`) |
| **M3b** | **GPU & performance:** Mali-G78 GPU (`panfrost`), ACPM CPU DVFS (`cpufreq`), display KMS (`1080x2400`) | Hyprland + `omamobile-shell` hardware-accelerated and responsive | **Next** |
| **M4** | **Daily basics:** `BCM4375B1` Wi-Fi/BT, `MAX77705` battery/charging, `ABOX` + `CS35L41` audio, sensors, `s2idle` suspend, complete `omamobile-device-o1s` package | `tools/phone-smoke` passes on real hardware | Not started |

---

## Reference sources

Check the licence of each file before taking code from one of these.

- Upstream Linux (`arch/arm64/boot/dts/exynos/`)
- Samsung GPL kernel source for `SM-G991B` (`exynos2100`)
- Omamobile single-slot Samsung references: `device/gta4xlwifi/` and `device/r8q/`
