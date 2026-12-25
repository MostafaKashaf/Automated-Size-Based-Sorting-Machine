# Automated Size-Based Sorting Machine

An electro-pneumatic machine that feeds wooden blocks one at a time, measures whether each is **short or tall**, and drops it into the matching compartment. The sequence is controlled entirely by **hard-wired relay logic**, with no PLC or microcontroller.

The control circuit was designed and simulated in FluidSIM, the mechanical parts were modelled in SOLIDWORKS, and the machine was then built in wood and wired to a relay control panel.

![Front view of the sorting machine](Final%20Product/IMG-20250518-WA0007.jpg)

## How it works

Three pneumatic cylinders each do one job:

| Cylinder | Job | Position between cycles |
|---|---|---|
| **A – Feeder** | Pushes a block from the magazine to the measuring station | Retracted |
| **B – Gate** | Covers the hole in the table under the measuring station | Extended (closed) |
| **C – Selector** | Slides a two-compartment box beneath the hole | Stays where the last block left it |

One sorting cycle:

1. **Detect:** a sensor at the magazine (S1) sees a block.
2. **Feed:** cylinder A extends and pushes the block onto the closed gate, against the back wall.
3. **Measure:** two sensors, one above the other, read its height. If only the lower one sees the block, it is short. If both do, it is tall.
4. **Select:** cylinder C retracts for a short block or extends for a tall one, placing the correct compartment under the hole.
5. **Drop:** once C is confirmed in position, cylinder B retracts, the gate opens and the block falls through.
6. **Reset:** the gate closes, the feeder retracts and the machine is ready for the next block.

## Control logic

![FluidSIM pneumatic and relay circuit](Software/IMG-20250313-WA0002.jpg)

The 24 V circuit uses nine relays:

| Relays | Purpose |
|---|---|
| K1–K6 | Remember which end position each cylinder last reached, using two reed switches per cylinder |
| K7 | Block detected, cycle running |
| K8 | Block is short |
| K9 | Block is tall |

Three details make the sequence reliable:

- **The measurement is stored.** K7, K8 and K9 latch themselves on, so the result is kept until the block has been dropped.
- **Tall overrides short.** A tall block triggers both height sensors, so K9 switches K8 off and only one result remains.
- **The gate waits for the box.** B can only open when the feeder has reached its end position and C has reached the side that matches the measurement.

When the gate is fully open, K3 clears K7–K9, which starts the reset.

## Hardware

- 3 pneumatic cylinders (16 × 100)
- 3 solenoid-operated 5/2-way valves, with flow control valves to adjust cylinder speed
- 6 reed switches for cylinder end positions
- 3 object sensors: 1 at the magazine, 2 for height
- 24 V relays, terminal blocks and power supply
- Wooden frame, magazine, gate and sorting box

![Relay control panel](Final%20Product/IMG-20250518-WA0011.jpg)

## Repository contents

| Path | Contents |
|---|---|
| `Software/FinalSimulation.ct` | FluidSIM simulation (open with FluidSIM Pneumatics) |
| `Software/IMG-20250313-WA0002.jpg` | Circuit diagram, viewable without FluidSIM |
| `Software/Simulation Documentation.pdf` | Project report with CAD views, dimensioned drawings and component list |
| `Final Product/` | Photos and videos of the finished machine |

The report describes the original design. The circuit diagram and photos show the final version, which added the magazine sensor.

## Context

Built by **Mostafa Kashaf** and **Omar Ashraf Fetouh** for the Mechatronics Lab course (MCTR704) at the German University in Cairo, Winter 2021.
