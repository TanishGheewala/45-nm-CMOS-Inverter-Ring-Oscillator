# 45 nm CMOS Inverter and Five-Stage Ring Oscillator

I designed a CMOS inverter in Cadence Virtuoso using GPDK045, then connected five instances in a ring to measure how layout parasitics affect oscillation frequency.

At 1.0 V, the inverter’s extracted resistance and capacitance increased fan-out-of-four (FO4) delay by 47.3% and reduced oscillation frequency by 34.3%. Propagation delay, rise time, and fall time all stayed below 50 ps.

## Simulation results

| Spectre measurement | Schematic | With inverter RC | Change |
| :--- | ---: | ---: | ---: |
| Inverter propagation delay (FO4) | 14.71 ps | 21.67 ps | +47.3% |
| Output rise time (10–90%) | 29.43 ps | 42.82 ps | +45.5% |
| Output fall time (90–10%) | 30.79 ps | 45.41 ps | +47.5% |
| Ring oscillator period | 101.703 ps | 154.687 ps | +52.1% |
| Ring oscillator frequency | 9.833 GHz | 6.465 GHz | −34.3% |

Both comparisons use the RC network that Quantus extracted from the INVX1 layout. The ring simulation excludes parasitics from wiring between stages.

## CMOS inverter (INVX1)

Increasing the NMOS width from 120 to 150 nm moved the switching point from 510.9 to 505.2 mV, closer to half the supply voltage. The PMOS width stayed at 240 nm, and both devices used a 45 nm channel length.

| Transistor schematic | Physical layout |
| :---: | :---: |
| <img src="figures/invx1-schematic.png" alt="INVX1 with a 240 nm PMOS and a 150 nm NMOS" width="285"> | <img src="figures/invx1-layout.png" alt="Inverter layout with shared gate input and joined drain output" width="312"> |

Pegasus reported zero DRC violations and LVS match between the inverter layout and schematic.

## Five-stage ring oscillator (RO5)

Five INVX1 stages form a feedback loop. Each stage drives one inverter input, so its delay differs from the four-load measurement above.

![Five inverters in series with the last output fed back to the first input](figures/ro5-schematic.png)

| Schematic: 9.833 GHz | With inverter RC: 6.465 GHz |
| :---: | :---: |
| ![Schematic ring oscillator output over 5 ns](figures/ro5-transient.png) | ![Ring oscillator output over 5 ns with extracted inverter parasitics](figures/ro5-transient-rc.png) |

I averaged three periods between rising edges at 0.5 V. Each cycle spans ten stage delays, so dividing the period by ten gives 10.17 ps per stage in the schematic and 15.47 ps with inverter RC.
