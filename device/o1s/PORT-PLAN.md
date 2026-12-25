<!-- SPDX-License-Identifier: MIT -->
# Omamobile — Samsung Galaxy S21 5G (Exynos, `o1s`, `SM-G991B`) Port Plan

- **Status (`2026-12-25`):** Stage 0 read-only rooted facts captured from real
  hardware (`G991BXXSJHZC2`, unlocked bootloader, Magisk root). Nothing written
  to the phone by Omamobile yet. Details: [NOTES.md](NOTES.md) and
  [HARDWARE-DISCOVERY.md](HARDWARE-DISCOVERY.md).

---

## Single-Slot Safety Checklist (`CONTRIBUTING.md` §3.1)

`o1s` is a single-slot (non-A/B) Samsung phone with no fastboot; images are
flashed in Samsung Download Mode via Heimdall or Odin. Accordingly,
`device/o1s/device.conf` stays on `BOOT_METHOD=ram-only`, `BOOT_IMAGES=""` and
`UFS_RW=""` so generic Omamobile tools refuse to touch the device until a
single-slot policy and storage guard path are agreed.

1. **Prerequisites before flashing anything:**
   - Download and checksum-verify the exact stock Samsung firmware package
     matching the installed bootloader (`G991BXXSJHZC2`) as the offline restore
     path.
   - Take a full read-only off-device backup of every partition except
     `userdata` and `super` (the raw LUNs `sdb`, `sdc` and `sde` included),
     checked against `sha256sum` taken on the phone, into
     `~/android/reference/o1s-nv-backup/` (never committed).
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
| **M0** | Stage 0 rooted capture (`live.dts`, `dmesg`, `/proc/iomem`, `/vendor/firmware` list), guarded descriptor, hardware map | `device.conf`, `NOTES.md`, `HARDWARE-DISCOVERY.md`, `PORT-PLAN.md`, `docs/DEVICES.md`, `tools/pr-check` pass | **In progress** |
| **M0b** | Full off-device NV backup (`efs`, `sec_efs`, `cpefs`, `param`, `up_param`, `sdb`/`sdc`/`sde`, etc.) + `SHA256SUMS` | Verified read-only backup in `~/android/reference/o1s-nv-backup/` | Next |
| **M1** | **First light:** `S-BOOT -> mainline Linux` (`exynos2100-o1s.dts`) + shared Omamobile initramfs | Framebuffer console (`simple-framebuffer` at `0xfa000000`) + **USB gadget networking (`ssh root@172.16.42.1`)** working | Not started |
| **M2** | **Storage & rootfs:** Exynos 2100 UFS driver (`13100000.ufs`) + read-only storage guard | Arch Linux ARM + Omarchy boots from `userdata` (`sda34`) with all non-`userdata` UFS partitions `ro=1` | Not started |
| **M3** | **Usable phone:** Touch (`slsi_ts` `i2c-4@0x48`), buttons (`gpio_keys`), GPU (`panfrost`), display KMS (`1080x2400`) | Hyprland + `omamobile-shell` interactive via touch | Not started |
| **M4** | **Daily basics:** `BCM4375B1` Wi-Fi/BT, `MAX77705` battery/charging, `ABOX` + `CS35L41` audio, sensors, `s2idle` suspend, `omamobile-device-o1s` package | `tools/phone-smoke` passes on real hardware | Not started |

---

## Reference sources

Check the licence of each file before taking code from one of these.

- Upstream Linux (`arch/arm64/boot/dts/exynos/`)
- Samsung GPL kernel source for `SM-G991B` (`exynos2100`)
- Omamobile single-slot Samsung references: `device/gta4xlwifi/` and `device/r8q/`
