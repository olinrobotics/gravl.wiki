# Overview
The following document shows the experiments and calculations run to determine current draw for the safety systems. Code for the calculation is located at [[scripts/relay_calc.py]].

# Calculation Results
### Calculation 1: Current draw from 2 Relays in Series
[[images/200127_gravl_relay-series-current-plot.png]]

### Calculation 2: Current draw from 2 Relays in Series
[[images/200127_gravl_relay_parallel-current-plot.png]]

# Experimental Results
### Experiment 1: Current draw from 1 Relay
Ice Cube Relay coil was connected to a power supply at a given voltage, and current limit was increased until the relay audibly clicked.

| Vbatt (V) | Imin (mA) | Irest (mA) |
|-----------|-----------|------------|
| 11.5      | 90        | 120        |
| 12.0      | 80        | 130        |
| 12.5      | 90        | 130        |
| 13.0      | 90        | 130        |

### Experiment 2: Current draw from 2 Relays in Series
Ice Cube Relay coils in series was connected to a power supply at a given voltage, and current limit was increased until both relays audibly clicked.

| Vbatt (V) | Imin (mA) | Irest (mA) |
|-----------|-----------|------------|
| 11.5      | ~         | 70         |
| 12.0      | ~         | 70         |
| 12.5      | ~         | 80         |
| 13.0      | ~         | 80         |

### Experiment 3: Current draw from 2 Relays in Parallel
Ice Cube Relay coils in parallel were connected to a power supply at a given voltage, and current limit was increased until both relays audibly clicked.

| Vbatt (V) | Imin (mA) | Irest (mA) |
|-----------|-----------|------------|
| 11.5      | 200       | 260        |
| 12.0      | 200       | 260        |
| 12.5      | 200       | 270        |
| 13.0      | 200       | 280        |

### Calculation 3: Current draw from 2 Relays in Series
[[images/200127_gravl_relay_parallel-current-plot2.png]]