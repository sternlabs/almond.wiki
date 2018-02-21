# i.MX6ULL
* USB_OTG1_VBUS, USB_OTG2_VBUS 4.4V-5.5V, 50mA max (each)
* VDD_SNVS_IN 2.4V-3.6V, 500uA max
  * RTC battery back up, max 0.3V below VDD_HIGH_IN (schottky from VDD_HIGH_IN)
* VDD_HIGH_IN 2.8V-3.6V, 125mA + 50mA on VDD_HIGH_CAP/NVCC_DRAM_2P5
* VDDA_ADC_3P3 3.0V-3.6V, 35mA max
* NVCC_DRAM 1.28V-1.45V (DDR3L)
  * 50mA max? (current depends on memory used and activity)
* VDD_SOC_IN 1.375V-1.5V (900MHz), 500mA max
  * 125mV above VDD_SOC_CAP and VDD_ARM_CAP

# DDR3 memory
* 1.283V-1.45V 275mA (DDR3L)
* 1.425V-1.575V 275mA (DDR3L in DDR3 mode)

# eMMC
* VCC 2.7V–3.6V 60mA
* VCCQ 1.65V–1.95V or 2.7V–3.6V (not in HS200 mode) 60mA

# ice40
* VCC 1.14V-1.26V 23mA peak
* VPP_2V5 1.71V-3.46V 8mA peak
* VCCPLL 1.14V-1.26V 8mA peak
* VCCIO 1.71V-3.46V 9mA peak
* VCC_SPI 1.71V-3.46V

# RTL8188EUS
* VCC 3.3V 150mA / 250mA max (data unclear)

# USB peripherals
* VBUS 5V 500mA (min)

# External SD
* power supply 3.3V 400mA max
* optionally 1.8V signalling

# Summary
* 12V-24V power in, ideally 5V (USB) in for reduced operation (development)
* 5V 1100mA
  * 2x VUSB device 500mA
  * 2x USB_OTGx_VBUS 50mA
* 3.3V 1320mA
  * VDD_HIGH_IN 125mA + 50mA
  * VDDA_ADC_3P3 35mA
  * eMMC VCC 60mA
  * RTL8188EUS 250mA
  * SD 400mA
  * 8x module@50mA 400mA
* 1.8V 75mA
  * eMMC VCCQ (low voltage mode) 60mA + 15mA iMX6 IO
  * optional SD IO
* 1.35V/1.5V 325mA?
  * DDR3 275mA
  * NVCC_DRAM 50mA max?
* 1.4V 500mA
  * VDD_SOC_IN 500mA
* 1.2V 31mA
  * ice40 VCC 23mA, VCCPLL 8mA

# Solution
* 12/24V -> 5V http://rohmfs.rohm.com/en/products/databook/datasheet/ic/power/switching_regulator/bd9e302efj-e.pdf or http://www.richtek.com/assets/product_file/RT8299/DS8299-04.pdf
* 5V -> {3.3V, 1.4V, 1.35V} https://www.diodes.com/assets/Datasheets/AP3402.pdf
* 3.3V -> {1.8V, 1.2V} http://ww1.microchip.com/downloads/en/DeviceDoc/mic5365.pdf
