# Overview
The following document shows the experiments and calculations run to determine current draw for the safety systems. Code for the calculation is located at [[scripts/relay_calc.py]].

# Experimental Results
### Experiment A: Current draw from 1 Relay
This experiment determines the current required to activate a single ice cube Relay. The relay's coil was connected to a power supply at an input voltage representing Vbatt, and the power supply current limit was increased until the relay audibly clicked shut. The relay used had a coil resistance of 90 ohms.

| Vbatt (V) | Imin (mA) | Irest (mA) |
|-----------|-----------|------------|
| 11.5      | 90        | 120        |
| 12.0      | 80        | 130        |
| 12.5      | 90        | 130        |
| 13.0      | 90        | 130        |

### Calculation B: Current draw from 2 Relays in Series
This calculation demonstrates the calculated current drawn through two relays in series, as compared to the lowest current limit indicated in Experiment A.

[[images/200127_gravl_relay-series-current-plot.png]]

### Experiment B: Current draw from 2 Relays in Series
This experiment verifies Calculation B. Two relay coils in series were connected to a power supply at an input voltage representing Vbatt, and the power supply current limit was increased until both relays audibly clicked. The experiment validates the calculations shown above.

_The following image displays the circuit diagram:_

[[images/200127_gravl_relay-series-diagram.png]]

| Vbatt (V) | Imin (mA) | Irest (mA) |
|-----------|-----------|------------|
| 11.5      | ~         | 70         |
| 12.0      | ~         | 70         |
| 12.5      | ~         | 80         |
| 13.0      | ~         | 80         |

### Calculation C: Current draw from 2 Relays in Parallel
This calculation demonstrates the calculated current drawn through two relays in parallel, as compared to the lowest current limit indicated in Experiment A.

[[images/200127_gravl_relay-parallel-current-plot.png]]

### Experiment C: Current draw from 2 Relays in Parallel
This experiment verifies Calculation C. Two relay coils in parallel were connected to a power supply at an input voltage representing Vbatt, and the power supply current limit was increased until both relays audibly clicked. The experiment demonstrates that the total predicted current draw shown in Calculation C is higher than the experimental values, but the margins by which the individual relay currents are higher than the activation minumum of 80 - 90mA are significant enough to ignore this difference.

_The following image displays the circuit diagram:_

[[images/200127_gravl_relay-parallel-diagram.png]]

| Vbatt (V) | Imin (mA) | Irest (mA) |
|-----------|-----------|------------|
| 11.5      | 200       | 260        |
| 12.0      | 200       | 260        |
| 12.5      | 200       | 270        |
| 13.0      | 200       | 280        |

### Calculation D: Current draw from 2 Relays in Parallel
For Calculation D, the resistance of both relays was increased to 90 ohms to represent a worst case scenario. It was determined that adding 20 Ohms of resistance in series with the parallel pair of relays will keep the current in each relay above the minimum switching current. The resistance of the estop circuit should be beneath this threshold, preferably by a large factor of safety.

[[images/200127_gravl_relay-parallel-current-plot2.png]]

- [ ] Calculate the actual resistance of the other things in the tractor's circuit
- [ ] Update the graph above to represent it, and change the resistance of the relays to the 90/78 value
- [ ] Explain where the relay calculation script is