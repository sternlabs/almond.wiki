Modules provide the business end of the controller.  Being separate, they allow for extensibility.

# Physical specification

- standard 2.54mm headers have 3A current rating
- each module should probably have its own current sense circuit for status reporting
- note that some devices need 5V supply (TMC2100)

## Connector
- 2.54mm pitch header is cheap & can carry plenty current; option for using ribbon cables to relocate module
- Mini PCI-E / M.2(NGFF) looks more "professional"; needs mounting hardware

# Types

## Stepper
- 1 stepper driver (= 1 stepper motor)
- 2 endstops

### Signals
- RESET/STEP/DIR
- ENDSTOPS (2)
- GND/VCC (3.3V)
- Trinamic: configuration via UART or SPI (TMS2660)
- Motor current set via V_REF; should be settable via DAC (I2C? MCP4706A0 or DAC5571)

## MOSFET (PWM)
- 1 power MOSFET (for heater); Smoothie uses 12.5A for bed, 4A for hotend.  Reported: 22A@12V for mk2a bed
- 1 analog (thermistor) input
- 1 (2?) medium power MOSFET (for fan control)

# Smoothieboard
## Extension boards
https://docs.google.com/document/d/144EbmhN6z-J2V_Zw7GfJpZrfD-B0dC3cuea9oWPgxNM/
## Infinite extruders
https://docs.google.com/document/d/1yJnCG1fGhp64-zeYBpuORSVDRx_d7kL48Qw4BJoBYs4