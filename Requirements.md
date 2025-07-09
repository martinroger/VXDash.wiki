# Assembly
To allow for either DIY component assembly or fully assembled by JLCPCB, PCBway, etc.
* Where SMD components are needed, ensure they are easily hand solderable.
* Use off-the-shelf parts and/or modules where possible.
* Avoid sourcing from multiple distributors to ease ordering and BOM tracking.

# Power
* Supplied from vehicle 12V.
* Integrated control from vehicle ignition signal.
* Protection against:
    * Over & under voltage.
    * Transients/Load-dump events.
    * Reverse voltage (faults, installation errors, etc)

# I/O Interfaces
All ESD and over-voltage protected (unless built into ICs/Modules).
## Analogue
Use ADC & DAC IC/modules with serial interface, preferably I2C.
* Voltage input
    * Simple voltage divider scaling with input protection.
* Resistive input
    * Sensor range user selectable per-input in configuration.
    * Sensor circuit will be scalable and determined by selected configuration.

## Digital
Robust digital inputs with suitable voltage level thresholds (TBD).

PWM inputs. Up to 2kHz??

## CAN expansion
Remove processing load from the dash to remote sensor controllers via CAN bus.

# UI
## Screen
* 2x Waveshare circular screens.
* Driven by CAN
* Embedded system likely to use LVGL.
* Different themes & colours.
    * User configurable (see section below)
* Touch inputs?


##  Configuration
* Configuration via YAML file TBD.
* Method of configuration upload TBD: BT? WiFi? SD card?


