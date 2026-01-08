**TO BE UPDATED**

[[/img/emulatorBoardArch.png|Emulator board architecture]]

# Emulator board architecture
## PWM generators

The emulator board uses the LEDC component to generate three precise PWMs and then level-shifts them with an inverting NMOSFET.

To note, because of clock limitations and the range that needs to be covered (0-1kHz for RPM and Speed, 100Hz fixed for coolant) the actual frequency resolution (or steps) is relatively large, and the minimum achievable frequency is also non-negligible.

These limitations are displayed by the PWM control commands (and quantified), which are relayed to the Node-red interface as well, that will bump the sliders to the nearest achievable value.

## Mux'ed Active highs and lows

The active highs and lows are essentially switched from the battery source via either PMOSFETs or NMOSFETs (depending on which is adequate). The FETs themselves are commanded by a TCA9555PWR I2C IO expander, allowing entire configurations ("masks") to be set in one go.

To note, there are some limitations when using this board with the original instrument cluster, due to the wider input voltage range that is acceptable for it to turn on. For example, turning IGNITION off will not shut down the original cluster, unless also ABS/Alternator telltales are turned on, dropping the ignition voltage quite low.

This issue does not exist on the VX Dash.

## Selectable fuel sender resistance

Two banks of resistors, one of 8 x 270 Ohm in parallel, and one of 8 x 2000 Ohm in parallel, are connectable in parallel via a second TCA9555PWR I2C IO expander. 
The resistors can be individually connected in and out of the parallel groups via an NMOSFET, thus allowing a variety of values to be generated.

Generally, the original fuel gauge seems to be precise only on a 25-240 Ohm range.

## Direct GPIOs

On the emulator board, there are no direct GPIOs triggering interrupts that are connected to the controller. The "Start IGN" button is also not active, due to the power-up architecture of the emulator board (and should be removed).

## UART console

The software of the emulator board relies on REPL-style commands sent over Serial, and responses from the board that can then be fetched and parsed to a Node-JS interface.

### Base commands

### PWM control commands

### GPIO control commands

### Resistance control commands

### Node-Red interface

# Hardware version 0.2

[[/img/emulatorBoard0.2.png|Emulator board v0.2]]

Features stronger current delivery capability from the IGNITION circuit and LOW BEAM circuit, and stronger sink capabilities on ABS, AIRBAG and ALTERNATOR.

Note that the START IGN slider button doesn't do anything and can be omitted, and that the 5V power circuit is only there for testing.

**Only compatible with SW v0.2.x and above!**