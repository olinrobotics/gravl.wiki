# Overview
The following document shows the experiments and calculations run to determine current draw for the safety systems. Code for the calculation is located at [[scripts/relay_calc.py]].

# Experimental Results
### Experiment A: Current draw from 1 Relay
Ice Cube Relay coil was connected to a power supply at a given voltage, and current limit was increased until the relay audibly clicked.

| Vbatt (V) | Imin (mA) | Irest (mA) |
|-----------|-----------|------------|
| 11.5      | 90        | 120        |
| 12.0      | 80        | 130        |
| 12.5      | 90        | 130        |
| 13.0      | 90        | 130        |

### Experiment B: Current draw from 2 Relays in Series
Ice Cube Relay coils in series was connected to a power supply at a given voltage, and current limit was increased until both relays audibly clicked.

__The following image displays the circuit diagram:__

[[images/200127_gravl_relay-series-diagram.png]]

| Vbatt (V) | Imin (mA) | Irest (mA) |
|-----------|-----------|------------|
| 11.5      | ~         | 70         |
| 12.0      | ~         | 70         |
| 12.5      | ~         | 80         |
| 13.0      | ~         | 80         |

### Calculation B: Current draw from 2 Relays in Series
[[images/200127_gravl_relay-series-current-plot.png]]

### Experiment C: Current draw from 2 Relays in Parallel
Ice Cube Relay coils in parallel were connected to a power supply at a given voltage, and current limit was increased until both relays audibly clicked.

__The following image displays the circuit diagram:__

[[images/200127_gravl_relay-parallel-diagram.png]]

| Vbatt (V) | Imin (mA) | Irest (mA) |
|-----------|-----------|------------|
| 11.5      | 200       | 260        |
| 12.0      | 200       | 260        |
| 12.5      | 200       | 270        |
| 13.0      | 200       | 280        |


### Calculation C: Current draw from 2 Relays in Parallel
[[images/200127_gravl_relay-parallel-current-plot.png]]

### Calculation D: Current draw from 2 Relays in Parallel
For Calculation D, the resistance of both relays was increased to 90 ohms to represent a worst case scenario. It was determined that adding 20 Ohms of resistance in series with the parallel pair of relays will keep the current in each relay above the minimum switching current. The resistance of the estop circuit should be beneath this threshold, preferably by a large factor of safety.
[[images/200127_gravl_relay-parallel-current-plot2.png]]