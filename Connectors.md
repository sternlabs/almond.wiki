# Peripherals
## EXT1 RAMPS
- 0.1" 10 pin

pin|role
---|----
1|beeper
2|encoder button (to gnd)
3|LCDE, SPI LCD DATA
4|LCDRS, SPI LCD CS
5|LCD4, SPI LCD SCK
6|LCD5
7|LCD6
8|LCD7
9|GND
10|VCC
  
## EXT2 RAMPS
- 0.1" 10 pin

pin|role
---|----
1|SD MISO
2|SD SCK
3|encoder2 (to gnd)
4|SD CS
5|encoder1 (to gnd)
6|SD MOSI
7|SD socket card detect
8|RESET (to gnd)
9|GND
10|KILL (?)


## USB (2x/3x)
- standard 5/9-pin motherboard 0.1" header format

pin|role
---|----
1|VBUS1
2|VBUS2
3|DM1
4|DM2
5|DP1
6|DP2
7|GND1
8|GND2
9|(key)
10|shield

## Ethernet
* R+, R-, T+, T-
* 2x LED
* VCC, GND
* RJ45 connector?  sata? something else?

## LCD + touch
* FFC?

## Power in (5V-24V)

# Driver boards
### Stepper board idea
- I2C/UART (shared)
- RESET/STEP/DIR
- ENDSTOPS (2)
- GND/VCC (3.3V)
- SYSTEM VCC (e.g. 24V)
- onboard uC
- [BergStak](https://cdn.amphenol-icc.com/media/wysiwyg/files/documentation/datasheet/boardwiretoboard/bwb_bergstak_05mm_mezzanine.pdf) 2x05 connector for signals
- BergStak 2x05 connector for power (limit to 12V?) (at 90 degree to prevent rotated insertion), maybe another 2x05 for additional current