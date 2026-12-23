# xor-hardware
Documentation for a personal project building XOR gates, summarizing hardware, schematic analysis, and testing skills learned across ECE coursework in 2026. 

### XOR Logic Gate Hardware Build - Overview

## 1.1 Objective

XOR gates allow a high output only when at least one input differs. This project was meant to compare XOR gates built from BJT (bipolar junction transistors) and MOSFET (metal oxide semiconductor field effect transistors) to observe differing operation effects and hardware component necessities. 

## 1.2 Applications

In electronics and digital logic, XOR gates are used to compute binary math, flip bits, and check for errors in sequences - lighting up if even one bit is an unexpected value. Hence XOR gates are often used with inverters. For example, detecting the sequence "10101" (decimal value 21) could invert all the 1 bits, and allow a 5-input XOR gate to detect if all inputs are zero/low. More advanced applications include encryption and adders. 

## 1.3 Features

This project was built with 2-inputs taken from an Analog Discovery 2 (AD2) waveform generator power source. Further schematics are included for 2-input, 3-input, and 4-input models. 

2 breadboards (BJT and MOSFET) were built for a functional XOR gate, and a narrated video demonstration. Furthermore, a color-coded legend is provided alongside each board to explain the purpose of each wire. 

The legend and write-up are meant for beginner-friendly educational purposes and future replication. 

### Hardware Components

**BJT XOR Circuit**: 
6 2N2222A NPN BJTs
Analog Discovery 2 and Waveform Generator Software
6 10k Ohm resistors
4 1k Ohm resistors
1 Breadboard
Various wires, preferably color coded
LED indicatory light(s)

**MOSFET XOR Circuit**: 
4 ZVP4424A p-channel MOSFETs
4 2N7000 n-channel MOSFETs
2 74LS04 Inverter gates (or 1 hex inverter IC chip and use two inverters)
Analog Discovery 2 and Waveform Generator Software
1 Breadboard
Various wires, preferably color coded
LED indicator light(s)

**Optional but helpful**: 
Logic analyzer probe or multimeter
Load connected to the output row, with a voltage amplifier if necessary 

### Software and Skills
[
Digilent Waveform Generator ](https://digilent.com/reference/test-and-measurement/guides/waveforms-waveform-generator?srsltid=AY6E963NndgkbXmsbadudmt6UunhoSM0km2ucidmJPwWtZlLuFYkVYuj)was used in this demonstration and can be used to create an array of blinking or alternating lights. However, a manual breadboard power source such as probes can also be used. 

This project is beginner friendly but builds upon: 
- Schematic analysis
- Schematic drawing and expansion to more inputs/outputs
- Neat electronic diagrams
- Breadboarding
- Logic probing and analysis for errors
- Debugging hardware
- Noise detection in signal
- Hardware component research and selection 
- Calculating resistor values

### Challenges and Constraints

## Breadboard Organization

Color coordination, cutting wires and labeling resistors to an exact length proved the critical step in debugging a partially-functional version. Initially, inputs often floated, or only 2-3 of the 4 possible input states yielded the correct output. An oscilloscope and test wire were utilized to test if the problem was in the indicator LED or the logic calculation wiring. 

## Varying component layouts

Hex inverters, BJTs, and MOSFETs come in a variety of formats and physical dimensions. Online data sheets were often ambiguous in indicating gate/source/drain (MOSFET) and collector/emitter/base (BJT). Differences between ends of the chip and editions such as 2222A and 2222 were difficult to understand. Careful matching of all visual details and testing of logic after each chip was wired yielded the best results for distinguishing terminals.

## Constraints

The breadboarded version only allows two inputs at 0-5V. For higher voltage or current sources, a potentiometer would be necessary to vary resistance values above threshold and below dangerous levels. 

### Logic Table and Test Cases

Both breadboards were tested with all 4 input states with 2-inputs. Schematics for 3-input and 4-input XOR gates were only validated by collaborators.

| Input Wire 1 | Input Wire 2 | Indicator Light State |
| :--- | :--- | :--- |
| 0 | 0 | Off |
| 5V | 0 | On |
| 0 | 5V | On |
| 5V | 5V | Off |

### Advice for Replication and Takeaways

1. Test each BJT in multimeter diode mode, to ensure the base and emitter have a drop of ~0.6V. 
2. Ensure touching multimeter ends to any BJT terminal combination except base/emitter results in OL (open loop). 
3. Label resistors by number on schematic (i.e. counting six 10k, three 1k resistors) to detect excess or missing resistors on the breadboard.
4. Validate placement of components, wires, and resistors after each iteration (6 iterations for BJT and 8 for MOSFET) to prevent shorting or miswiring. 
5. Bend wires in a manner to replicate drawing a diagram - no bending, minimize crossing each other. 
6. Use visually distinguishable colors of wire. 
7. Use BJTs and MOSFETs from the same manufacturer and component "family" to minimize differences in threshold voltage/forward active region. 
8. One clean iteration beats several hours of debugging a messy breadboard. 

### Contributors

## Athena Tian

- Northwestern Electrical Engineering '28, _(Emory Data Science/Biology '24-25)_
- KPMG Machine Learning/Sustainability Analytics, Break Through Tech Fellow '25-26
- Interests: biotech, neural engineering, computer vision, data science, education/mentorship, organizational leadership, global health
- linkedin.com/in/athenatian06

## Sarah E

- Northwestern Electrical Engineering '28
- Interests: power and energy systems, high-voltage engineering, systems engineering, hardware electronics
- linkedin.com/in/e

## Marah T

- Northwestern Electrical Engineering '28
- Interests: spintronic devices, magnetics, supercomputing, nanotechnology for computing
- linkedin.com/in/m

This project has been completed before, we do not claim it to be novel. This is solely a documentation of a journey in hardware circuitry and schematic analysis. 

