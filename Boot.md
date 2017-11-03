- [Freescale Community BSP](https://freescale.github.io/#documentation) (based on Yocto)
- [i.MX BSP Porting Guide](http://icaredbd.com:8079/reading/fls/fsl-yocto-L4.1.15_2.0.0-ga/doc/i.MX_BSP_Porting_Guide.pdf)

## How to Fuse?
- u-boot's `imxotp` command
- Freescale's MFG tool ([apparently deprecated](https://community.nxp.com/docs/DOC-94139))

# Sequence options
1. eMMC primary (offset 0)
2. eMMC secondary "redundant boot" (offset 0x200) (set PERSIST_SECONDARY_BOOT)
3. recovery on SPI (set BOOT_CFG4[6])
4. SD/MMC manufacture mode (do not blow SDMMC_MFG_DISABLE)
5. serial download via UART1/USB1OTG

When BOOT_MODE == 0b00 and BT_FUSE_SEL=0 (initial boot, no fuses set), or BOOT_MODE == 0b01, boot starts with step 4.

Default BOOT_MODE == 0b00, jumper option to BOOT_MODE = 0b01 to force serial loader.
