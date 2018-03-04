# Components
- [imx6ull](https://www.nxp.com/products/microcontrollers-and-processors/arm-based-processors-and-mcus/i.mx-applications-processors/i.mx-6-processors/i.mx-6ull-single-core-processor-with-arm-cortex-a7-core:i.MX6ULL)
  - [datasheet](https://www.nxp.com/docs/en/data-sheet/IMX6ULLCEC.pdf)
  - [reference manual](https://www.nxp.com/docs/en/reference-manual/IMX6ULLRM.pdf)
- RAM: DDR3L, 16 bit, 1 chip
- sd card for user data
  - [**USDHC1**] can perform manufacture mode boot (bottom of the board, maybe just the pads)
- embedded flash for os image
  - [**USDHC2**] eMMC, 8GB - need to find distributors
- display interface
  - optional, expose via socket (18bit rgb + i2c for touch, (backlight via i2c/pwm?)) 18 bit as some of the 24bit pins are used for other features. Also most displays are 18bit color.
  - [info](https://www.embeddedartists.com/sites/default/files/docs/misc/iMX_Adding_Displays.pdf)
- usb (e.g. camera)
  - wifi on board via USB
  - hub for internal use?
- wifi
  - [rtl8188 module](https://www.alibaba.com/product-detail/realtek-rtl8188eus-wifi-adapter-for-android_60135934020.html?spm=a2700.7724838.2017115.85.1dd75f166jI3P6)

- Ethernet
  - May expose ethernet peripheral for ethernet plug in module if desired.
- fpga: [ice40](https://www.digikey.com/product-detail/en/lattice-semiconductor-corporation/ICE40HX1K-CB132/220-1566-ND/3083576) via [icestorm](http://www.clifford.at/icestorm/) + [yosys](http://www.clifford.at/yosys/) + [arachne-pnr](https://github.com/cseed/arachne-pnr)
  - **I2C**
  - 8 generic GPIO
  - [**SPI**] [configuration via spi](https://www.latticesemi.com/~/media/LatticeSemi/Documents/ApplicationNotes/IK/iCE40ProgrammingandConfiguration.pdf?document_id=46502)
  - The fancy auto SPI
  - communication via linux userland SPIdev
- Reprap LCD controller
  - [**SPI**] for SD card reader
  - We can bitbang SPI for the fancy 128 display
- LCD + touch
  - NVCC_LCD pins
- hard/soft power on, hard/soft power off

# Related
- https://github.com/KevinOConnor/klipper