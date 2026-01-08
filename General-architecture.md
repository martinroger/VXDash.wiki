
**TO BE UPDATED** 

# General architecture functional block diagrams

[[/img/interfaceBoardFuncMap.png|Functional map for the interface board]]

# Blocks description

## CC source, 2 levels

Under discussion in [this thread.](https://github.com/martinroger/VXDash/discussions/38)

## ADC, min 2ch
- Used to sense the protected 12V value and the fuel sender resistance.
- Good candidate is the **TI ADS1115** (4 channels or 2x differential channels) which seems fairly well supported already on ESP32 and fairly common to source.

## IO Expander
- Active highs and lows tend to be slow/latching and not be timing-critical.
- For 16 channels multiplexing, preferred are TI TCA9555 or TCA9539 as they are readily available and already have an ESP component implemented.
- For 8 channels multiplexing, TI TCA9554(A) is a good candidate.

## Opto-isolator arrays
- Some active highs and lows on the car seem to be monitored by other ECUs (e.g. ABS telltale) for open-circuit conditions or short circuit conditions. It might be best to emulate an actual LED/bulb "by hardware" using opto-isolators, with sufficiently high CTR (e.g. 63-125% with Vf ~ 1.35V)  to get clean hi/lo level snapping with short transients. 
- ** TODO : refresh the selection of opto-isolator in the BOM, this unit might be a bit "aged".** -> New Diodes Inc DPC817 series, cheap and good stock.

## CMOS buffer (CD74HC4050)
- For pulse trains and PWM signals, fast transmit characteristics and high noise immunity are desirable.
- Testing seems to indicate that this type of CMOS is perfectly capable of doing the level shifting and de-noising (with the help of a couple decoupling capacitors) for stable frequency measurements and PWM duty cycle measurements in the 0-1kHz band. Behaviour on 0-2kHz to be confirmed.

## Critical interrupts
- Reserved for active hi/low inputs that need to be monitored before I²C bus initialisation or require more aggressive timing control/debouncing.

## Power architecture
- The main operating voltage of the MCU is 3V3, and in such fashion most sub-circuits and chips should be capable to operate at this level.
- Two 12V->5V stages need to be implemented to feed each display (including their backlighting circuits, which usually work best >3V3).
- General power-on is happening when the Active Hi on Ignition pin is set high. When the cluster is off, leakage through the switching circuitry and protection sub-circuit should be kept at a minimum.

## CANBus layout
- One of the termination resistors (120Ohm) has to be on the interface board (not pictured)
- The displays have available GPIOs but no CAN transceiver on them. In order to avoid stacking small PCBs everywhere, the transceiver for each display must be on the interface board, and each transceiver receives a CAN_RX/CAN_TX pair from each display (normal board to board wires, short distance).
