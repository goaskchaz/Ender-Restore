# Ender Restore — Project Specification
Revision 0.7 — planning draft, 2026-12-17

## Scope
Restore the existing Creality Ender 3 FDM printer, modernize its controller and establish network printing. Prioritize compactness, reuse, open-source software and serviceability.

## Engineering requirements
| Area | Baseline requirements |
|---|---|
| Structural | Retain original V-slot frame; inspect, square and align. Consider gussets, reinforced or cubic frame only after baseline testing. |
| Mechanical | Inspect XYZ gantry, wheels, belts, pulleys, lead screw, extruder, hotend and bed. Selected upgrade: dual Z, subject to compatibility verification. Future alternatives: linear rails, direct drive. |
| Electrical | Verify existing 24 V PSU, protective earth, fusing, wire ratings, connectors, strain relief and heater protection. |
| Electronics | SKR Mini E3 V3.0, STM32G0B1RET6, four TMC2209 drivers; retain compatible motors, endstops, thermistors, heaters and fans. |
| Software | Marlin, VS Code and PlatformIO; record exact firmware version and configuration; retain thermal runaway protection. |
| HMI | Reuse existing compatible display and cable after pinout verification. |
| Diagnostics | Arduino Uno and existing stepper shields for separate bench tests only; verify ratings. Use Pronterface for manual diagnostics. |
| Systems | Document interfaces, risks, calibration, configuration backups and acceptance results. |
| CAD/CAM | FreeCAD to STL/3MF to Cura to G-code; local SD printing supported. |
| Network | Raspberry Pi 3 B+ with OctoPi/OctoPrint, USB serial, local authenticated network, separate 5 V supply initially; safe shutdown and no public port forwarding. |

## Dual Z-axis upgrade (ER-MEC-001)
Selected: Creality official Ender 3/Pro/V2 dual Z-axis kit with second stepper motor, lead screw and metal PSU holder. Verify exact printer model, screw lead, motor ratings, pinout and PSU clearance before purchase. Connect original and added motors to ZAM and ZBM respectively using compatible individual cables. Both ports share one TMC2209 driver; five physical motors, four drivers. Retain one logical Z driver in Marlin; verify current and thermal limits, direction, steps/mm and travel. Independent G34 alignment is not supported. Square gantry manually and test full travel for binding and synchronization before printing. Optional mechanical synchronization belt is future work. Disconnect power before motor wiring.

## Documentation and BOM
Use original Creality assembly manual, BOM, drawings and STEP models as references, and BTT manual, schematic and pinout for controller integration. Verify printer revision before applying documentation. Maintain one master component register with original, inventory, restoration, engineering and procurement views. Link upstream resources rather than copying them; record versions and licenses.

## Restoration sequence
1. Identify printer/HMI revisions and inventory components.
2. Inspect and restore frame and motion components.
3. Verify electrical safety and component ratings; qualified assistance for mains work.
4. Install controller and verify wiring before power-up.
5. Configure Marlin and test endstops, motion, temperature sensing and thermal safety.
6. Calibrate and complete supervised local test print.
7. Integrate Raspberry Pi and verify network printing.
8. Record acceptance results, backups and future improvements.

## Open decisions
Exact printer and HMI revisions, component ratings, dimensions, costs, firmware versions and licensing remain unverified. No hardware tests have been performed.

See [external references](../References.md) and [BOM guidance](../BOM/README.md).
