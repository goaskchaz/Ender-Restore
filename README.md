# Ender Restore (ER)

Restoration and modernization of a Creality Ender 3 FDM printer using a BIGTREETECH SKR Mini E3 V3.0 controller, Marlin firmware, existing compatible HMI and Raspberry Pi 3 Model B+ as an OctoPrint host.

## Engineering areas
- Structural and mechanical engineering: frame, Cartesian XYZ gantry, motion components and alternative V-slot structures.
- Electrical and electronic engineering: controller, 24 V power, wiring, motors, sensors, heaters and safety.
- Software and control engineering: Marlin, slicer, Raspberry Pi host and diagnostics.
- Systems integration and testing: inspection, assembly, calibration, thermal safety and print validation.

## Manufacturer references
- [BIGTREETECH SKR Mini E3 repository](https://github.com/bigtreetech/BIGTREETECH-SKR-mini-E3/tree/master)
- [BIGTREETECH technical wiki](https://global.bttwiki.com/SKR%20MINI%20E3.html)
- [Creality Ender-3 original engineering repository](https://github.com/Creality3DPrinting/Ender-3)
- [Marlin firmware](https://github.com/MarlinFirmware/Marlin)
- [Marlin configurations](https://github.com/MarlinFirmware/Configurations)
- [OctoPrint](https://octoprint.org/)

## Documentation and restoration recommendations
Use the original Creality assembly manual, BOM, dimensioned drawings and STEP assembly as the mechanical baseline. Maintain references to the SKR Mini E3 V3.0 manual, schematic, pinout and mounting drawings. Verify exact printer and HMI revisions before purchasing or wiring. Retain original geometry initially; investigate reinforced or alternative structures after baseline testing. Verify thermal protection and electrical safety before printing.

Maintain original, inventory, restoration, engineering and procurement BOM views from a common master parts register. Record source URLs, revisions, licenses, quantities, condition, compatibility and procurement status. Prefer external links over duplicating third-party documentation; pin source revisions when establishing a tested baseline. Check licensing before redistributing files.

## Project navigation
- [Project specification](Docs/Project-Specification.md)
- [External references](References.md)
- [Master BOM guidance](BOM/README.md)
- [Revision history](CHANGELOG.md)

## Directory structure
- Docs/ — requirements
- BOM/ — single master component register
- Hardware/Structural/, Mechanical/, Electrical/, Electronics/ — engineering files
- Software/Marlin/, RaspberryPi/ — configurations and original code
- CAD/ — original project models
- Diagnostics/ — component tests
- Testing/ — verification and calibration
- Images/ — project photographs

Create directories as content becomes available. Store original project work and link to upstream resources. Project status: planning; exact printer and HMI revisions pending.

## Selected mechanical upgrade
Creality official dual Z-axis kit, subject to printer compatibility verification. Both Z motors share the SKR Mini E3 V3.0 Z driver. See [project specification](Docs/Project-Specification.md) for integration requirements.
