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
- TCA95XX 16bit expanders are already supported in the ESP framework, and appear easy to source.

## Opto-isolator arrays
- Some active highs and lows on the car seem to be monitored by other ECUs (e.g. ABS telltale) for open-circuit conditions or short circuit conditions. It might be best to emulate an actual LED/bulb "by hardware" using opto-isolators, with sufficient CTR to get clean hi/lo level snapping with short transients. 
**- TODO : refresh the selection of opto-isolator in the BOM, this unit might be a bit "aged".** New Diodes Inc DPC817 series, cheap and good stock.

## CMOS buffer (CD74HC4050)
- For pulse trains and PWM signals, fast transmit characteristics and high noise immunity are desirable.
- Testing seems to indicate that this type of CMOS is perfectly capable of doing the level shifting and de-noising (with the help of a couple decoupling capacitors) for stable frequency measurements and PWM duty cycle measurements in the 0-1kHz band. Behaviour on 0-2kHz to be confirmed.

## Critical interrupts
- Reserved for active hi/low inputs that need to be monitored before I²C bus initialisation or require more aggressive timing control/debouncing