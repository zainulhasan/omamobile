<!-- SPDX-License-Identifier: MIT -->
# `o1s` Hardware Discovery & Subsystem Map (`2026-12-25`)

Hardware facts collected from Stage 0 read-only rooted adb captures on a
Samsung Galaxy S21 5G (`SM-G991B`, bootloader `G991BXXSJHZC2`, running a custom
Android 16 ROM with kernel `5.4.302`) stored privately in
`~/android/reference/o1s-stock/` (`[V]`).

*(Note: the installed custom ROM spoofs `ro.product.model=SM-S901B`,
`ro.product.device=r0s` and `ro.boot.verifiedbootstate=green` in Android
properties, while `/sys/devices/soc0/`, `ro.boot.em.model`, `ro.bootloader`
and the live device tree confirm `SM-G991B` / `o1s` on `EXYNOS2100`.)*

---

## 1. Platform & Boot Chain
- **SoC `[V]`:** Samsung `EXYNOS2100` (`ro.boot.hardware=exynos2100`,
  `ro.board.platform=universal2100_r`, `soc0/revision=17`,
  `compatible = "samsung,armv8", "samsung,exynos2100"`).
- **RAM `[V]`:** 8 GB (`MemTotal: 7375776 kB`, `androidboot.ddr_size=8`).
- **Storage `[V]`:** 256 GB UFS (`13100000.ufs`) across 5 LUNs (`sda`..`sde`).
  Single-slot non-A/B partition layout (`boot` = `sda13`, `vendor_boot` =
  `sda14`, `recovery` = `sda15`, `dtbo` = `sda11`, `super` = `sda28`,
  `userdata` = `sda34`).
- **Bootloader `[V]`:** Samsung S-BOOT `G991BXXSJHZC2`, Download Mode
  (Heimdall/Odin), no fastboot. Unlocked (`androidboot.warranty_bit=1`,
  `androidboot.verifiedbootstate=orange`).

## 2. Display & GPU
- **Panel `[V]`:** `1080x2400`, `480 dpi`, backlight exposed at
  `/sys/class/backlight/panel` (`panel_drv_0`, `SDC_A10104`, panel ID
  `0xa10104` / `10551556`, bootloader framebuffer `0xfa000000`).
- **GPU `[V]` / `[I]`:** ARM Mali (`arm,mali` in live DT `[V]`); target mainline
  driver is `panfrost` + Mesa once clocks, regulators and OPP tables are wired `[I]`.

## 3. Input & Biometrics
- **Touchscreen `[V]`:** `sec_touchscreen` (`slsi,slsi_ts`) on `i2c-4@0x48`
  (`exynos5-i2c`).
- **Hardware keys & switches `[V]`:** `gpio_keys`, `sec-pmic-key`, `hall`,
  `certify_hall`.
- **Fingerprint `[V]`:** Qualcomm ultrasonic `qcom,qbt2000` (`fps_qbt2000` in
  `dmesg`, Trustlet Fingerprint).

## 4. Sensors
- **IMU `[V]`:** STMicroelectronics `LSM6DSO` (accelerometer + gyroscope).
- **Magnetometer `[V]`:** AKM `AK09918C`.
- **Barometer `[V]`:** STMicroelectronics `LPS22HHTR`.
- **Ambient light `[V]`:** AMS `TMD4912` (front light/CCT/IR) + `tsl2510`
  (`i2c-2@0x29`, rear ALS).
- **Grip / SAR `[V]`:** `isg5320a` (`i2c-5@0x28`).
- **Secure Element / eSE `[V]` / `[I]`:** `p61` (`spi5.0` `[V]`), `sec_k250a`
  (`i2c-7@0x23`, Samsung `S3K250AF` StrongBox/eSE `[I]`).

## 5. I2C / SPI / ACPM Bus Inventory (`[V]` from `/sys/bus/{i2c,spi}/devices` + `live.dts`)
| Bus | Controller | Addresses observed | Verified IC |
| --- | --- | --- | --- |
| `i2c-0` | `exynos5-i2c` | `0x57`, `0x66` | `nxp,pca9468` (`0x57` direct charger), `maxim,max77705` (`0x66` charger/gauge/PDIC/vibrator) |
| `i2c-1` | `exynos5-i2c` | `0x3b` | `idt,mfc-charger` (`0x3b` wireless charger) |
| `i2c-2` | `exynos5-i2c` | `0x29`, `0x2b` | `ams,tsl2510` (`0x29` rear ALS), `pn547` (`0x2b` NFC) |
| `i2c-3` | `exynos5-i2c` | `0x0c`, `0x51` | `ak737x` AF actuator (`0x0c`), front camera EEPROM (`0x51`) |
| `i2c-4` | `exynos5-i2c` | `0x48` | `slsi,slsi_ts` (`0x48` touchscreen) |
| `i2c-5` | `exynos5-i2c` | `0x28` | `isg5320a` (`0x28` grip sensor) |
| `i2c-6` | `exynos5-i2c` | `0x40`, `0x41` | Dual `cirrus,cs35l41` speaker amplifiers (`0x40`, `0x41`) |
| `i2c-7` | `exynos5-i2c` | `0x23` | `sec_k250a` (`0x23`, Secure Element) |
| `i2c-8` | `exynos5-i2c` | `0x59` | `s2mpb02,s2mpb02mfd` (`0x59` sub-PMIC) |
| `i2c-9` | `exynos5-i2c` | `0x2d` | `exynos-is-cis-gw2` (`0x2d` rear camera) |
| `i2c-10` | `exynos5-i2c` | `0x10` | `exynos-is-cis-3j1` (`0x10` front camera) |
| `i2c-11` | `exynos5-i2c` | `0x0c`, `0x0f`, `0x50` | `ak737x` actuators (`0x0c`, `0x0f`), rear camera EEPROM (`0x50`) |
| `i2c-12` | `exynos5-i2c` | `0x10` | `exynos-is-cis-2ld` (`0x10` rear camera) |
| `i2c-13` | `exynos5-i2c` | `0x10`, `0x51` | `exynos-is-cis-imx563` (`0x10` rear camera), `rear2` EEPROM (`0x51`) |
| `i2c-14` | `exynos-acpm-mfd-bus` | `0x1f` | `samsung,s2mps23mfd` (main PMIC) |
| `i2c-15` | `exynos-acpm-mfd-bus` | `0x2f` | `samsung,s2mps24mfd` (sub PMIC) |
| `spi5.0` | `spi` | `CS0` | `p61` (embedded SE) |
| `spi7.0` | `spi` | `CS0` | `ssp,BCM4773` (GNSS) |
| `spi8.0` | `spi` | `CS0` | `poc_spi` |

## 6. Audio, Connectivity, Modem & Power
- **Audio `[V]`:** `samsung,abox` DSP (`calliope_sram.bin`, `calliope_dram.bin`)
  + dual `cirrus,cs35l41` speaker amplifiers (`i2c-6@0x40`/`0x41`).
- **Wi-Fi / Bluetooth `[V]`:** Broadcom `BCM4375B1` (`samsung,brcm-wlan`,
  firmware `bcm4375B1_*.hcd`, `bcmdhd_sta.bin_b1`).
- **GNSS `[V]`:** Broadcom `BCM4773` (`spi7.0`).
- **NFC `[V]`:** `pn547` driver/compatible (`i2c-2@0x2b`, firmware
  `nfc/libsn100u_fw.so`, NXP SN100U).
- **Modem `[V]`:** Integrated Exynos 5123 (`s5123ap` in `live.dts`, `cpif`
  driver).
- **Battery / Charging `[V]`:** `maxim,max77705` (charger, fuel gauge, PDIC,
  vibrator at `i2c-0@0x66`), `nxp,pca9468` direct charger (`i2c-0@0x57`),
  `idt,mfc-charger` wireless charger (`i2c-1@0x3b`). **Do not leave charging
  unattended under mainline** until charger and fuel-gauge drivers are brought
  up and verified.
