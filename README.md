# ZWRT Builder for STAR SG651H (Denali Parallel NAND + GPY211)

Automated GitHub Actions cloud build of [`fxfall/ZWRT`](https://github.com/fxfall/ZWRT) adapted for the **STAR-NET (星网锐捷) SG651H** hardware revision equipped with:

- **SoC**: ZTE ZX279133 (Dual-core A53 @ 1000 MHz, non-secure boot)
- **RAM**: 512 MiB DDR4 1600 Mbps
- **Flash**: 256 MiB Parallel SLC NAND (`denali-nand-dt`, Toshiba `TC58BVG1S3HTA00`, `boot_ctrl 0x10e10170 = 0x00010011`)
- **2.5G PHY**: MaxLinear `GPY211C` on `mdio1` (`zx_mdio_extern`) address `0x07` (`PHYID = 0x67C9DE10`)
- **Optical BOSA**: `UX3361` (10G XG-PON, calibration preserved RO in `GN25L95_datas @ 0x0fe00000`)

## Repository Contents

- `files/zx279133-star-sg651h.dts` — Adapted DTS replacing SPI-NAND + YT8821 with Parallel Denali NAND (`&nand`) + `GPY211C @ 0x07`, keeping `u-boot`, `usercfg`, `others`, `wlan`, `parameter tags (@ 0x0a700000)`, and `GN25L95_datas (@ 0x0fe00000)` strictly read-only.
- `oem_dump/` — Live read-only dumps extracted from U-Boot (`sg651h_oem_uboot.dtb`, `sg651h_oem_uboot_fdt.dts`, `uboot_hw_probe.txt`).
- `.github/workflows/build-sg651h-denali.yml` — Automated OpenWrt/ZWRT build workflow publishing `initramfs.itb`, `squashfs-sysupgrade.bin`, and `SHA256SUMS.txt` to Releases & Artifacts.

## Safety Redline

Never erase or overwrite `u-boot (0x0)`, `usercfg (0xe00000)`, `others (0x1700000)`, `wlan (0x1800000)`, `parameter tags (0xa700000)`, or `GN25L95_datas (0xfe00000)`. Always boot `initramfs.itb` in RAM first and back up all OEM partitions before flashing.
