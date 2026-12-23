<img width="815" height="1135" alt="circuit" src="https://github.com/user-attachments/assets/5aa9ab2d-6209-488a-94d1-5cb8b7a26bdb" /># Password Lock using CD4017 and 555 Timer

A digital logic design project: a password lock built on breadboards with logic ICs, with no microcontroller or code.

![Circuit on breadboard](circuit.jpg)

## Main components
- 5 × CD4017BE decade counter
- 1 × CD4081 quad 2-input AND gate
- 1 × 555 timer
- 7 × push buttons
- LEDs, resistors, diodes, capacitors
- Breadboards and jumper wires

## About the parts
| Part | What it does in general |
|---|---|
| CD4017BE | Counts clock pulses and drives one of ten outputs HIGH at a time |
| CD4081 | Four AND gates: each output is HIGH only when both inputs are HIGH |
| 555 timer | Produces timed pulses or delays, depending on how it is wired |

## Why hardware only?
The circuit uses counters, gates and a timer instead of a microcontroller. There is no firmware: its behaviour is set entirely by the wiring.

**Note:** This circuit is not my own design. I built it on breadboards from youtube channel [FriendlyWire](https://youtu.be/8aS2f4dCmBI?si=eHXksMoUCOh4INuP).
