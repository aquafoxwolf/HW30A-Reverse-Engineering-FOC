# HW30A ESC Reverse Engineering & ESP32 Mod

> [!IMPORTANT]
> This schematic and modification apply specifically to HW30A boards that originally ship with a Nuvoton (`MS51FB9AE`) MCU. Other HW30A clones exist with different microcontrollers (For example Atmel) and PCB layouts.

Hardware reverse engineering of a generic HW30A 30A brushless ESC in KiCad, along with a hardware modification to bypass the stock MCU and drive the power stage directly from an ESP32.

This repository contains the KiCad schematic and a short bench test video. No firmware is included here.

## What was done

1. **PCB reverse engineering**  
   Traced the HW30A board in KiCad (`esc.kicad_sch`), including the 3-phase MOSFET bridge (`Q_NMOS_GSD` + `MMBT3904` gate drive stages), the onboard 5V regulators (`L78L05` / `LM1117-5.0`), and the stock Nuvoton `MS51FB9AE` pinout.

2. **MCU removal & ESP32 wiring**  
   - Removed the stock Nuvoton `MS51FB9AE` microcontroller from the PCB.
   - Soldered 6 control wires from an ESP32 directly onto the small SMD gate-drive resistors on the ESC board.
   - Powered the ESP32 from the ESC's onboard 5V BEC regulator.
   - Paired with a magnetic encoder on the motor shaft, this allows running custom firmware with SimpleFOC library on ESP32 instead of the stock trapezoidal firmware.

## Repository contents

- `esc.kicad_sch` — KiCad reverse-engineered schematic
- `demo.mp4` — Bench test of the modified HW30A + ESP32 with AS5600 magnetic encoder driving a brushless motor (A2217) with SimpleFOC library in torque mode

## Demo



https://github.com/user-attachments/assets/a4f8d256-a4e9-4caa-a155-bcf6845f083d




## Notes

- The power MOSFETs on my board are `0201NY`. Since there is no KiCad library symbol for that part, generic `Q_NMOS_GSD` symbols were used as placeholders in the schematic.
- Because the stock MCU is removed and the ESP32 drives the gate resistors directly, there is no hardware shoot-through protection left on the board. Dead-time and PWM configuration must be handled properly in whatever firmware you flash to the ESP32.
