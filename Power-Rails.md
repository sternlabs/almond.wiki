# i.MX6ULL
* VDD_SNVS_IN 2.4V-3.6V, 500uA max
  * RTC battery back up, max 0.3V below VDD_HIGH_IN (schottky from VDD_HIGH_IN)
* VDD_HIGH_IN 2.8V-3.6V, 125mA + LDO_2P5 draw
* NVCC_DRAM_2P5, driven directly from VDD_HIGH_CAP output
* NVCC_DRAM 1.28V-1.45V (DDR3L)
  * current depends on memory used and activity
* VDD_SOC_IN 1.375V-1.5V (900MHz), 500mA max
  * 125mV above VDD_SOC_CAP and VDD_ARM_CAP
* VDDA_ADC_3P3 3.0V-3.6V, 35mA max
* USB_OTG1_VBUS, USB_OTG2_VBUS 4.4V-5.5V, 50mA max (each)

# USB peripherals
* VBUS 5V 500mA (min)
