# Assembly and manufacturing
To allow for either DIY component assembly or fully assembled by JLCPCB, PCBway, etc.
* Where SMD components are needed, ensure they are easily hand solderable.
    * No components smaller than 0608 metric unless really necessary
    * Avoid QFN packages and similar if possible
* Use off-the-shelf parts and/or modules where possible, prioritise popular components that are far from obsolescence or low stocks
* Avoid sourcing from multiple distributors to ease ordering and BOM tracking.
* Publish production package as part of releases (e.g. Gerber files and BOMs with complete MFT and MFT_PN for PCBWay, JLCPCB etc)

# Power
* Supplied from vehicle 12V via cluster connector
* Integrated control from vehicle ignition signal : cluster must turn on with ignition in ACC position.
* Protection against:
    * Over & under voltage.
    * Transients/Load-dump events.
    * Reverse voltage (faults, installation errors, etc)

# Processing
* Generally preferred are 2-core ESP32 MCUs featuring at least the following drivers : 
    * TWAI driver for CANBus support
    * I2C driver (predominantly in master mode)
    * UART optionally available for debugging
    * MCPWM in capture mode for pulse frequency and duty cycle measurements
# I/O Interfaces
* All ESD and over-voltage protected (unless built into ICs/Modules).
* Original Hi/Lows from the vehicle should be available unfiltered on an internal connector
* Internal I2C bus should be reachable for possible extensions

## Analogue
* Avoid embedded ADC channels on ESP32 MCU, because of calibration and noise issues
* Prefer ADC & DAC IC/modules with serial interface, preferably I2C
    * Oversampling capability desired for averaging purposes
    * All ADC input lines must have at least one RC low-pass filter (base frequency TBD) if there are no other special requirements
* Voltage sensing
    * Simple voltage divider scaling with input protection.
* Resistive inputs
    * Two selectable ranges : 0-270Ohm and 0-2700Ohm 
    * Sensor range user selectable per-input in configuration file
    * Sensor circuit will be scalable and determined by selected configuration.
    * General principle is to use constant-current source that can be adjusted by switching the Rsense via GPIO 
* Active high and lows
    * Current sink circuits should be used on essential telltales to prevent "Telltale malfunction" errors being raised in vehicle ECUs (e.g. ABS or Airbag ECU) 

## Digital
* Slow/latching inputs : 
    * For slow digital inputs that do not have special functionalities (e.g. slow active highs/lows, but not BTN), they should be routed through an I2C IO Expander like those of the 16bit TCA95XX family
    * Critical slow digital inputs should be routed directly to MCU GPIOs after proper protection and level latching (e.g. input button, high-beams)
* Fast/cyclic inputs : 
    * Hardware design should protect for capability of measuring at least up to 2kHz square pulses (stretch target to 5kHz)
    * Inputs should be routed through a fast buffer system, such as CD74HC4050 after protection, directly to MCU GPIO running a MCPWM internal driver for frequency and duty cycle capture

## TWAI / CAN bus implementation
* The base instrument cluster should be broadcasting over CAN at iso-capacity with the original unit in terms of IOs : 
    * 5 Active highs
    * 10 Active lows
    * 1 0-270Ohm resistive analogue sense
    * 2 pulse train inputs (RPM and Speed)
    * 1 100Hz PWM Duty cycle sense (coolant temperature)
    * 1 Voltage sense (12V level sensing)
* Extension of the data displayed on the dash should be possible if the end user desires
* Additional data (e.g. oil temperature, oil pressure etc ) shall be fetched to the dash via a dedicated CANbus (non-FD, 500kBit/s) that is terminated at the interface board
* A dedicated 4P connector will be available for this CanBUS, and comes pre-fitted with a termination cap.
* The CANbus connector should feature CAN H, CAN L, GND and a passthrough of the ignition wire (no more than 10A through) for extension boards.
* The dash should also broadcast over CAN its internal state, for easy debugging and maintaining the driver aware of hardware failures
* Extension "ECUs" should reuse as much as possible from the design of the interface board, especially in terms of sensing methods.
* The implementation should release a DBC file for clarity and ease of update (see software GIT).

# UI
## Screens
* 2x Circular screens, max external diameter ~96mm (approx 3.4inches)
* Each screen has its own MCU (base option ESP32-S3)
* Data feed to/from screens is served by aforementioned CANBus 
* Power supply of the screens is provided by the main interface board at 5V, with separate converter circuits for each screen for redundancy purposes
* UI development is based on LVGL 9.4
* Initial solution relies on [Waveshare's all in one 2.8in circular screens](https://www.waveshare.com/esp32-s3-touch-lcd-2.8c.htm), however power supply design on the interface board shall protect for higher-performance ESP32-P4 screens (developed in a second phase)
* If touch inputs are available, they should be usable for accessing settings
* The displays should feature a night mode and a day mode, with adjustable brightness for each, persisting between ignition cycles, and lockable manually
* The user should be able to switch easily from miles-per-hour to kilometers-per-hour.

##  Configuration & OTA update
* Direct USB port to be present internally to allow direct flashing
* Factory app living on `factory` partition to perform essential tasks, such as setting some calibration values, updating the running software, diagnosing basic issues. Served as a webpage on a Wifi AP when the dash is set to this special mode using a combination of inputs at start-up ("escape sequence").
* A minima, the displays should be updatable over CAN using a ISO-TP like, "proto-UDS" protocol, served from the interface (ITF) board in factory mode. 
* Any OTA should use the OTA api for image validation
* A delivery mechanism should exist to also update factory apps, for which no OTA or Rollback capabilities are needed.


