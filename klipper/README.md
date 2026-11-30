# M3-CRETE — Klipper firmware reference

> **Stage 1 Z commissioning ON HOLD — November 29, 2026.** Do not use this
> reference to energize, release, jog, tune or home the Z axes. A qualified
> controls reviewer must reconcile the installed hardware, firmware and
> commissioning plan. This documentation update preserves the hold; it does
> not approve motion or change the configuration.

The status follows the
[M3-CRETE hold record](https://github.com/sunnyday-technologies/M3-CRETE/commit/8fd1cc614f9e6c5746fef97081c7526c776ed25a)
and [qualified review requirements](https://github.com/sunnyday-technologies/M3-CRETE/blob/main/docs/z-commissioning-hold.md).
The earlier commissioning recipes are withdrawn. Source comments, historical
hardware observations and console success messages do not override the hold.

## Stage status

| Stage | Artifact / scope | Status |
|---|---|---|
| **1** | [`printer.cfg`](printer.cfg): four Z drives, Tr8×2 lead screws, bottom sensorless homing intent | **ON HOLD — unapproved development reference.** |
| 2 | X and dual-Y motion | Planned; current X/Y sections are placeholders, not commissioned axes. |
| 3 | Material delivery interfaces | Future, separately engineered scope; no pump-control integration is approved here. |
| 4 | Input shaping and print macros | Planned; not a commissioned or enabled capability. |

The reference targets a BIGTREETECH Kraken v1.0 and Raspberry Pi 5. Its
`[tmc5160]` sections and S1–S4 Z allocation describe the source configuration,
not a verified inventory of the installed board, driver silicon or wiring.
The reviewer must establish the actual hardware and applicable manufacturer
and Klipper requirements.

## Bottom homing, geometry and ground height

**Bottom Z homing remains the design intent, with no preliminary trip to the
top.** StallGuard estimates motor load; it does not measure corner height,
gantry geometry or the print surface. Klipper supports independent stopping
with separate endstops on the additional Z steppers. The four virtual-endstop
entries in this reference express that intent; the installed signal routing
and behavior still require verification.

Four independent stop events alone do **not** establish coplanarity or level.
That claim needs a measured common reference, the geometry of the four stops
and gantry, and repeatability evidence under the relevant loads and operating
conditions. A successful homing message is not that evidence. Controls review
must determine whether StallGuard has adequate sensitivity and repeatability
at all four corners or whether a more sensitive homing probe is required.
[Klipper documents limitations of sensorless Z homing](https://www.klipper3d.org/TMC_Drivers.html#limitations).

Machine homing establishes a fixed machine-coordinate datum. Gantry alignment
and future XY-grid ground-height mapping are separate measurement tasks.
Ground mapping would describe the print surface relative to that datum; it
does not redefine home. A rugged printhead is not a height sensor, and this
reference does not authorize nozzle contact with the ground.

## Nominal envelope, CAD stroke and usable travel

| Quantity | Meaning and evidence status |
|---|---|
| M3-2: X 2000 × Y 1000 × Z 1000 mm | Nominal design envelope only; not a verified working volume or exterior footprint. |
| Historical CAD Z stroke: 728.87 mm | Geometry calculation cited in the source comments; not an installed-machine travel measurement. |
| Current Z `position_min: 0`, `position_endstop: 0`, `position_max: 718` | Existing development values. The comments derive 718 from the CAD stroke and an assumed allowance with a zero placeholder datum; neither the datum nor the limit is commissioned. |
| Current X/Y `position_max: 2000` / `1000` | Placeholder values in non-commissioned axis sections; not measured travel limits. |
| Installed usable travel | Unverified here. Needs documented datum, physical limits, clearances and allowances for the assembled carriage, printhead and services. |

Do not derive operating limits directly from the nominal envelope, substitute
1000 mm for the Z limit, or adopt the historical CAD calculation as an approved
travel setting. Selecting and validating machine-specific limits belongs to
the qualified review and a separately approved controls change.

## Unchanged artifacts that require review

The hold is **not a software interlock**. These files remain unchanged and
contain operations capable of affecting hardware:

| Artifact | Review significance |
|---|---|
| [`printer.cfg`](printer.cfg) | Contains force-move support and `ZHOLD`, `ZRELEASE`, `ZJOG` and `HOME_Z` macros. `HOME_Z` includes a downward home and subsequent lift. None is authorized for use by this README. |
| `HOME_Z` console message | The claim that corners are coplanar is a static message, not a measurement or validation result. It is superseded by this hold pending a separate controls patch. |
| X/Y placeholder sections | Must not be treated as a functioning XY system. Neither axis motion nor an unrestricted all-axis home is authorized. |
| `[include mainsail.cfg]` | Installed external includes, UI actions and macro overrides are part of the effective configuration and must be reviewed. Repository files alone do not establish installed behavior. |
| [`estop.cfg`](estop.cfg) | Its include is commented out in the reference. The file's software monitoring and power commands are not evidence of installed protective performance. Do not enable them as part of this documentation change. |
| [`moonraker.conf`](moonraker.conf) | Includes update-management references and commented power-control examples; their existence does not approve installation, restart or power behavior. |
| [`../install.sh`](../install.sh) | Copies configuration files, alters service configuration and restarts services. Its historical next-step instructions do not override the hold. |

## Required qualified controls review

The owner and qualified controls reviewer must record a machine-specific
review, with electrical and safety owners covering their applicable scope:

1. **Configuration identity:** machine identification, installed board/revision,
   driver and motor identities, transmission geometry, software revisions,
   effective includes, macros, UI/API command paths and update behavior.
   Resolve the documented motor discrepancy: this Stage 1 source names
   `23HS22-2804S`, while earlier BOM references name `23HS45-4204S1`.
2. **Sensing and homing behavior:** physical corner-to-driver mapping,
   signal routing and per-corner endstop semantics in the installed Klipper
   version. Assess missed and false detections, independent stopping and the
   resulting gantry racking/overtravel risk. Review current, speed, temperature
   and load effects without assuming existing tuning values are acceptable.
3. **Datum and geometry:** measured stop positions relative to a common
   reference; gantry geometry and an explicit alignment tolerance; homing
   repeatability requirements and the evidence needed to decide whether a
   separate probe is necessary. Do not equate independent stalls with tramming.
4. **Travel and clearances:** installed mechanical stroke, datum offsets,
   printhead and hose/cable clearances, obstruction cases, stopping allowances
   and justified software limits. Record X, Y and Z usable travel separately
   from the nominal envelope and CAD calculations.
5. **Protective behavior:** guarding/access, stop functions, driver or host
   faults, sensor faults, communication loss, loss of power and possible Z
   descent or racking, plus reset/restart and recovery without unintended
   motion. Software monitoring alone is not a safety-rated protective system.
   Public documentation does not supply a power-circuit design or approval.
6. **Controlled validation plan:** qualified personnel, test configuration,
   acceptance criteria, limits, observations, abort conditions, recovery and
   retained results. Define what requires correction before a test can be
   authorized; a plan is not evidence that the tests have passed.

The hold remains until the owner records the applicable qualified review and
explicit commissioning authorization for a defined machine/configuration,
with any required controls/configuration corrections reviewed separately.
Passing a documentation review, loading Klipper or completing one historical
stage does not provide that authorization.

## Sources for the review

- [M3-CRETE build-guide hold](https://bom.m3-crete.com/build-guide/#z-homing-hold)
- [Klipper sensorless homing limitations](https://www.klipper3d.org/TMC_Drivers.html#limitations)
- [Klipper additional stepper configuration](https://www.klipper3d.org/Config_Reference.html#stepper_z1)
- [BIGTREETECH Kraken reference documentation](https://global.bttwiki.com/Kraken.html)
