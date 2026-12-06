# 124EE0030_DIBYAJYOTI_PATRA_SHORT_CIRCUIT
# Arduino Traffic Light Controller (Tinkercad)

A traffic light controller built on an Arduino Uno and simulated in
Tinkercad Circuits. The project demonstrates timed state sequencing
using digital output pins and LEDs.

## Features
- Red, yellow and green LED sequencing with configurable timing
- Clean, commented Arduino (C/C++) code
- Fully simulated in Tinkercad, no physical hardware needed
- Easy to extend (pedestrian button, multi-lane intersection, sensors)

## Components
| Component        | Quantity | Purpose                       |
|------------------|----------|-------------------------------|
| Arduino Uno R3   | 1        | Microcontroller               |
| Red LED          | 1        | Stop signal                   |
| Yellow LED       | 1        | Caution signal                |
| Green LED        | 1        | Go signal                     |
| 220 Ω resistor   | 3        | Current limiting for LEDs     |
| Breadboard/wires | -        | Connections                   |

## Pin Configuration
| Signal | Arduino Pin |
|--------|-------------|
| Red    | D10         |
| Yellow | D9          |
| Green  | D8          |

## Signal Sequence
Green (5s) → Yellow (2s) → Red (5s) → repeat

## How to Run
1. Open the Tinkercad project link (add yours here).
2. Click **Start Simulation**.
3. Observe the LED sequence.

## Simulation
![Circuit screenshot](circuit.png)
