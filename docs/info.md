## How it works

An 8-bit differential successive-approximation (SAR) ADC for 1 MS/s at a 10 MHz clock, built on
GF180MCU 3.3 V devices in a 1x2 analog tile. The architecture follows Liu et al., JSSC 2010
(monotonic capacitor switching), with synchronous SAR logic instead of Liu's asynchronous loop.

- **Sample and hold:** two bootstrapped switches (Abo and Gray) sample VINP/VINN onto the top plates
  of the two capacitor DACs (top-plate sampling). The bootstrap devices use 6 V transistors, so every
  terminal pair stays inside its rating while the gate rises to about Vin + VDD.
- **Capacitor DAC:** a binary array per side (64, 32, ..., 1 unit plus one dummy unit), made of
  10.66 fF metal-finger (MoM) unit capacitors in Metal1 to Metal4, laid out common-centroid.
  Monotonic switching moves only one side per decision, always downward (Vref -> GND), so the
  common mode falls from Vref/2 toward 0 during a conversion. A tapered inverter chain drives each
  bottom-plate switch. A 2 pF MOS capacitor decouples Vref on chip.
- **Comparator:** a p-input StrongARM latch, because the input common mode falls toward ground.
  An on-chip beta-multiplier current reference biases its tail device, as in Liu's Mb. This limits
  the CM-dependent dynamic offset. An SR latch holds the decision while the comparator resets.
- **SAR logic:** synthesized Verilog hardened as a standard-cell macro. One conversion takes 10
  clock cycles: one cycle of tracking, eight comparisons (the comparator fires on each rising edge,
  and the DAC switches on the following falling edge), then end of conversion.
- 50 pF of MOS decoupling on VDD, because logic, drivers and comparator share the single 3.3 V supply.

Simulated (transistor level, end to end, 10 MHz clock, -1 dBFS input, 5 process/temperature
corners): SNDR 48.6 to 50 dB before layout, and 48.8 to 49.3 dB (about 7.8 ENOB) on the extracted
full-chip layout (capacitance only). Mismatch and noise are not included in those numbers;
see the repository's results for the Monte Carlo estimate.

## How to test

1. Supply VREF (ua[2]) from a low-noise reference, 3.0 to 3.3 V. Full scale is +-VREF differential.
2. Drive VINP (ua[0]) and VINN (ua[1]) differentially around a common mode of VREF/2.
   The pins see the sampling capacitance (about 1.4 pF per side) through the pad: use a source
   that settles in one clock period (100 ns at 10 MHz).
3. Clock at 10 MHz (or slower). Hold rst_n low for a few cycles, then release it. Set ui[0] (EN)
   high to convert continuously (EN low parks the ADC in track).
4. Every 10 clock cycles, EOC (uio[0]) goes high for one cycle. The code on uo[7:0] is valid from
   then until the next EOC. Mid-scale (about 128) is VINP = VINN; higher codes mean VINP > VINN.

## External hardware

A precision voltage reference (3.0 to 3.3 V), a differential signal source (e.g. a fully
differential amplifier driven by a low-distortion generator), and a logic analyzer or MCU to
capture uo[7:0] on EOC.
