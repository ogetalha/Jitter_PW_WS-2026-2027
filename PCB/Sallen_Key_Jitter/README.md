# Plant PCB: Sallen-Key low-pass with switchable damping (v1.0)

Analogue plant board for the Project Work *"What timing jitter actually costs a control loop"* (HSHL, WS 2026/27).
Author: Talha Khan. Supervisors: Prof. Dr.-Ing. Ali Hayek, Dr.-Ing. Samer Telawi.

**Status (24.11.2026):** schematic and layout finished, DRC 0 violations, fabrication package in [`fab/v1.0/`](fab/v1.0/), independently verified (see below). JLCPCB order prepared (5 boards, fully assembled), not placed yet.

![PCB top view](docs/images/pcb_top_2d.png)

---

## Quick review without Altium

| What | File |
|---|---|
| Schematic + PCB print | [`docs/Sallen_Key_Jitter_schematic_and_pcb.pdf`](docs/Sallen_Key_Jitter_schematic_and_pcb.pdf) |
| 3D view | [`docs/images/pcb_3d.png`](docs/images/pcb_3d.png) |
| Independent render of the Gerbers (not Altium/JLCPCB) | [`docs/images/gerber_independent_render.png`](docs/images/gerber_independent_render.png) |
| Gerbers + drill (as sent to JLCPCB) | [`fab/v1.0/Sallen_Key_Jitter_gerbers_drill.zip`](fab/v1.0/Sallen_Key_Jitter_gerbers_drill.zip) |
| BOM with LCSC part numbers | [`fab/v1.0/BOM_Sallen_Key_Jitter.csv`](fab/v1.0/BOM_Sallen_Key_Jitter.csv) |
| Pick-and-place (JLCPCB format) | [`fab/v1.0/CPL_Sallen_Key_Jitter_JLCPCB.csv`](fab/v1.0/CPL_Sallen_Key_Jitter_JLCPCB.csv) |
| DRC report (0 violations) | [`fab/v1.0/DRC_report.html`](fab/v1.0/DRC_report.html) |

## What the board is

| | |
|---|---|
| Circuit | 2nd-order Sallen-Key low-pass with gain K, one op-amp (MCP6002, second half tied off as a mid-supply follower) |
| Natural frequency | f_n ≈ 50.4 Hz (R1 = R2 = 31.6 kΩ, C1 = C2 = 100 nF C0G ±2 %) |
| Setting A | K = 2.0, ζ = 0.5, overshoot ≈ 16.3 %, 2 % settling ≈ 25.5 ms |
| Setting B | K = 2.4, ζ = 0.3, overshoot ≈ 37.2 %, 2 % settling ≈ 35.5 ms |
| Transfer function | H(s) = K / (R1R2C1C2·s² + [R1C2 + R2C2 + R1C1(1 − K)]·s + 1); equal parts: ω_n = 1/(RC), ζ = (3 − K)/2 |
| Supply | 3.3 V (same supply as the controller); 1.8–5 V possible |
| Drive input | DAC → J2.1 (IN), **R9 = 10 kΩ pull-down to GND** (see below), R4 = 0 Ω in series |
| Sense output | op-amp output → J2.2 (OUT) → ADC; no conditioning stage (gain 1, bandwidth set by the plant) |
| PCB | 2 layers, 1.6 mm FR-4, 49.8 × 35.7 mm, all parts and routing on top, bottom = solid GND plane |
| Assembly | JLCPCB Economic PCBA (SMD + THT headers), LeadFree HASL |

Requirements covered (Student Project Guide §7): **R-01** (plant of at least second order, transfer function derivable from component values), **R-02** (drive input and sense output for the controller, conditioning documented above), **R-03** (test points).

### Why R9 (10 kΩ pull-down on the input)

The AVR DB DAC output buffer can source 1 mA but sink only 1 µA (AVR DB datasheet, DAC characteristics). The plant pushes current back into its input through R1 (about ±9.5 µA for a 0.3 V step, up to ±19 µA under a random control signal). In simulation, the unloaded DAC turned the 37 % overshoot of setting B into 0 % on rising steps. With R9 the DAC always sources (23–130 µA) and the responses are identical to an ideal source. Microchip recommends exactly this: a resistor from the DAC pin to ground.

## Connectors

| Header | Pin | Signal |
|---|---|---|
| J1 (bottom right) | 1 (square, top) | VDD |
| | 2 | GND |
| J2 (left edge) | 1 (square, bottom) | IN: control input u(t), from the DAC |
| | 2 | OUT: plant output y(t), to the ADC |
| | 3 (top) | GND |
| J3 (test points, top edge) | 1 / 2 / 3 / 4 / 5 | IN_F / X / OUT / GND / GND |
| JP1 (damping jumper) | right pair (pins 1–2) | **Setting A, ζ = 0.5** (R7 = 10 kΩ) |
| | left pair (pins 2–3) | **Setting B, ζ = 0.3** (R8 = 14 kΩ) |

The jumper cap is not assembled by JLCPCB (loose parts can't be shipped with a PCBA order); push one on by hand.

## Operating limits and firmware constraints

- **Peak output below ~3.2 V at 3.3 V supply** (MCP6002 output swing VSS + 25 mV to VDD − 25 mV). Larger steps clip and corrupt overshoot and settling.
- **ADC reference = VDD.** At the proposed operating point the output peaks around 2.6 V; an internal 2.5 V reference would clip.
- **Keep the DAC output ≥ ~0.3 V** so R9's current always exceeds the plant's return current.
- **Probe X with ×10 only** (predicted effect: −0.32 % DC gain, −0.15 points overshoot in setting B; ×1 would be −3.1 %). IN_F and OUT are low impedance.
- 2 % settling time is discontinuous at ζ ≈ 0.3 (jumps ~7 ms for a 1 % change in ζ); report overshoot plus an integral criterion.

## Bill of materials (per board)

| Ref | Value | Part | LCSC |
|---|---|---|---|
| U1 | dual op-amp | MCP6002T-I/SN (SOIC-8) | C7377 |
| R1, R2 | 31.6 kΩ 1 % | CR0805-FX-3162ELF | C204406 |
| R3, R7, R9 | 10.0 kΩ 1 % | 0805W8F1002T5E | C17414 |
| R8 | 14.0 kΩ 1 % | 0805W8F1402T5E | C17464 |
| R4 | 0 Ω | 0805W8F0000T5E | C17477 |
| R5, R6 | 100 kΩ 1 % | 0805W8F1003T5E | C149504 |
| C1, C2 | 100 nF C0G ±2 % (1206) | GRM3195C1H104GA05D | C907944 |
| C3 | 100 nF X7R (decoupling) | CC0805KRX7R9BB104 | C49678 |
| C4 | 10 µF X5R 25 V (bulk) | CL21A106KAYNNNE | C15850 |
| J1 | 1×2 header 2.54 mm | B-2100S02P-A110 | C124375 |
| J2, JP1 | 1×3 header 2.54 mm | B-2100S03P-A110 | C124376 |
| J3 | 1×5 header 2.54 mm | B-2100S05P-A110 | C124379 |

C1/C2 set ζ and f_n, hence C0G ±2 % (Monte Carlo, setting B: ζ middle 90 % = 0.275–0.325).

## Design rules (Altium, checked by DRC)

Clearance 0.25 mm · track width 0.3 mm signal / 0.5 mm VDD+GND · via 0.3/0.6 mm · hole size 0.3–6.35 mm · hole-to-hole 0.5 mm · solder-mask expansion 0.05 mm · mask sliver 0.1 mm · silk-to-mask 0.1 mm · silk-to-silk 0.15 mm · copper to board edge 0.4 mm. All based on JLCPCB's published capabilities, with margin.

## Independent verification of the fabrication package (24.11.2026)

The Gerber and drill files in `fab/v1.0/` were parsed with gerbonara/shapely (independent of Altium and JLCPCB), and the physical copper connectivity was rebuilt and compared with the schematic netlist.

| Check | Result |
|---|---|
| Nets in copper vs schematic | 12/12 nets match, no shorts, no opens, no floating copper; bottom = one GND plane; all 7 vias on GND |
| Min clearance between nets | 0.25 mm (bottom pour), 0.31 mm (top) |
| Tracks | 0.3 mm and 0.5 mm only |
| Annular ring | THT 0.30 mm, vias 0.15 mm (JLCPCB min 0.13 mm) |
| Holes | 13 × 1.1 mm (headers, 0.64 mm square pins), 7 × 0.3 mm (vias); min spacing 1.44 mm |
| Copper to board edge | ≥ 0.41 mm |
| Solder mask | 0.05 mm expansion on every pad; min dam 0.225 mm |
| Paste | 34 openings = 34 SMD pads, none on THT pads or vias |
| Silkscreen | 0.2 mm strokes, nothing on pads |
| Pick-and-place | all 18 positions equal the pad centres; rotations consistent; U1 pin 1 top left; no body overlaps |
| BOM ↔ CPL | same 18 designators, LCSC numbers as listed above |

## Manufacturing notes

- Gerbers in mm (4:4); drill in inch (2:5), **referenced to the relative origin** (bottom-left board corner), same as the Gerbers and the CPL.
- **U1 needs rotation 270 in the CPL**: JLCPCB's SOIC-8 model is rotated 90° against the Altium footprint. Already set; always check pin 1 in JLCPCB's placement preview.
- Economic PCBA needs HASL or ENIG; with OSP JLCPCB only offers Standard PCBA.

## Quote (24.11.2026, before R9)

PCB $5.10 + Economic PCBA incl. parts $31.85 + DHL $23.40 − coupon $10.00 = **$50.35**, plus VAT and import duty (≈ €55–58 total). R9 is the same part as R3/R7 (Basic), so it adds only a fraction of a cent per board and no loading fee.

## Repository layout

| Path | Content |
|---|---|
| `altium/` | Altium Designer 26.12.2 project (`Sallen_Key_Jitter.PrjPcb`, `SallenKey.SchDoc`, `Sallen_Key_Jitter.PcbDoc`, OutJob). Components are managed in an Altium 365 workspace. |
| `fab/v1.0/` | Exactly what goes to JLCPCB |
| `docs/` | Schematic/PCB PDF, 2D/3D views, independent Gerber render |

## Changelog

- **v1.0 (24.11.2026):** first release for fabrication. Added R9 (10 kΩ input pull-down) and 0.05 mm solder-mask expansion after the independent review.
