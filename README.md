# RailScan360 — Motion Control & Electronics Architecture

Lead electrical engineer on a two-semester production studio prototype: a rail-mounted 360° scanning system. I owned the motion control and electronics architecture from concept through motor bring-up.

**Course:** PDS300/PDS400 Production Studio · **Tools:** KiCad (hierarchical schematics), draw.io, RP2040-Zero, stepper drivers, perfboard assembly

**Demo:** [Motor bring-up on YouTube](https://youtu.be/mPXQS6beEjI)

## Degree Objective

**Objective 5 — Model, analyze, and design systems or processes that integrate hardware and software to control autonomous mechanical systems.**

This project is system design at the architecture level: functional flow, block diagrams, schematic capture, component selection, and firmware-driven motion — the modeling and analysis work that has to be right before anything gets built.

## What I Owned

- **System architecture:** high-level block diagram defining every subsystem and interface, plus a Functional Flow Diagram (FFD) capturing process flow from power-up through scan.
- **Electrical design:** a 7-page hierarchical KiCad schematic covering power distribution, motor drive, and controller interconnects.
- **BOM and sourcing:** led component selection and purchasing for the full electronics stack.
- **Build and bring-up:** soldered the perfboard assemblies and brought up both stepper motors on their drivers under RP2040-Zero control — verified coordinated motion on real hardware.

## Project Status

The accelerated studio schedule ended before the Raspberry Pi 5 supervisory logic layer was integrated. The delivered state — validated architecture, complete electrical design, and working motor control — is documented accurately here; the Pi 5 integration is defined in the architecture as the next phase.

## System Architecture

Top-level block diagram: 12 V supply into a power distribution unit (breaker, switch, 12 V→5 V buck, split motor/logic rails), feeding the TMC2209 stepper drivers, the motion-control MCU, the Raspberry Pi imaging controller, and the lighting system:

![RailScan360 system architecture block diagram](railscan360_architecture.png)

## Functional Flow

State machine from power-on through scan: IDLE → HOMING → SCANNING → SCAN COMPLETE, with PAUSED, ABORT, ERROR, and a hardware E-STOP path that cuts motor power from any state:

![RailScan360 functional flow diagram](railscan360_ffd.png)

## Electrical Design

Top sheet of the 7-page hierarchical KiCad schematic — power input, 5 V regulation, motion control, Pi 5 compute, HMI, and lighting as separate sheets with defined interconnects. Full detail in [railscan360_schematic.pdf](railscan360_schematic.pdf):

![KiCad hierarchical schematic top sheet](railscan360_schematic_p1.png)

## Prototype Hardware

Bring-up bench: soldered perfboard with the RP2040-Zero and both TMC2209 drivers (heatsinked, with bulk electrolytics on the motor rails), a second perfboard carrying the 12 V→5 V buck converter, DIN-rail terminal distribution with circuit breakers, and a NEMA 17 stepper under test:

![Prototype electronics and motor bring-up](railscan360_build.jpeg)

## Files

- `railscan360_schematic.pdf` — 7-page hierarchical KiCad schematic
- `railscan360_schematic_p1.png` — schematic top sheet
- `railscan360_architecture.png` — system block diagram
- `railscan360_ffd.png` — functional flow diagram
- `railscan360_build.jpeg` — prototype hardware

## Links

- Motor bring-up demo: https://youtu.be/mPXQS6beEjI
- Portfolio: https://www.garciarobotics.com/
