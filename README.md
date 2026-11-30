# M3-CRETE Firmware

Firmware configuration references for the experimental M3-CRETE motion system.
This repository does not redistribute upstream firmware source.

> **Z commissioning ON HOLD — November 29, 2026.** Do not use these files or
> earlier instructions to energize, release, jog, tune or home the Z axes. A
> qualified controls reviewer must reconcile the installed hardware, firmware
> and commissioning plan before Z motion or homing commissioning. The
> [M3-CRETE hold record](https://github.com/sunnyday-technologies/M3-CRETE/commit/8fd1cc614f9e6c5746fef97081c7526c776ed25a)
> and [review requirements](https://github.com/sunnyday-technologies/M3-CRETE/blob/main/docs/z-commissioning-hold.md)
> apply. This documentation update does not release the hold or approve a
> controls configuration.

## Design intent and current status

- **Bottom Z homing remains the design intent**, using StallGuard motor-load
  sensing, with no preliminary trip to the top. A more sensitive homing probe
  may be needed; the installed sensing arrangement remains subject to review.
- Independent stall stops do not establish gantry coplanarity, level, a
  repeatable home datum or ground height. These need separate evidence.
- The default **M3-2 nominal design envelope is X 2000 × Y 1000 × Z 1000 mm**.
  It is not measured usable travel, a verified working volume or permission to
  copy those dimensions into software limits.
- Ground-height mapping is a separate future capability. It does not replace
  the fixed machine home datum or establish that a nozzle can act as a probe.

## Reference artifacts — review only

| Artifact | Status |
|---|---|
| [`klipper/README.md`](klipper/README.md) | Stage 1 Z commissioning on hold; configuration evidence and outstanding review requirements. |
| [`klipper/printer.cfg`](klipper/printer.cfg) | Unapproved Stage 1 development configuration; X/Y are placeholders. Existing comments and macro success messages are not validation. |
| [`klipper/estop.cfg`](klipper/estop.cfg) and [`klipper/moonraker.conf`](klipper/moonraker.conf) | Unapproved software references; no evidence of a validated protective system or installed power-control behavior. |
| [`install.sh`](install.sh) | Existing installer replaces configuration files and restarts services. Do not run it on the machine as part of this documentation reconciliation. |
| [`marlin/README.md`](marlin/README.md) | Placeholder; no commissioned M3 configuration is provided. |

The hold is a documented restriction, **not a software interlock**. The existing
configuration and installer remain unchanged and can still affect hardware.
Earlier install, flashing, tuning and motion recipes are withdrawn from these
READMEs pending qualified review. An upstream update or a Klipper `Ready`
message does not establish machine readiness.

Any future commissioning authorization requires a recorded owner decision,
applicable qualified controls/electrical/safety review, and a separately
reviewed machine-specific configuration and test plan. No such authorization
is supplied here.

## Related documentation

- [M3-CRETE mechanical design and documentation](https://github.com/sunnyday-technologies/M3-CRETE)
- [Build-guide commissioning hold](https://bom.m3-crete.com/build-guide/#z-homing-hold)
- [Qualified-user software reference](https://bom.m3-crete.com/build-guide/software/#z-homing-hold)

## License

All files in this repository are licensed under GNU GPL v3.0,
consistent with the upstream firmware projects.
