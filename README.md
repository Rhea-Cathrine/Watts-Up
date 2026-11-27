# BITS & VOLTS – DAC Design and LTspice Simulation

This repository documents the Q1 and Q2 Digital-to-Analog Converter (DAC) tasks from the BITS & VOLTS, Round 1 activity.

## Project contents

```text
Bits-and-Volts-DAC-GitHub/
├── README.md
├── Q1_4bit_DAC_problem_statement.pdf
├── Q2_6bit_bipolar_DAC_problem_statement.pdf
└── assets/
    ├── Q1_4bit_DAC_waveforms.jpeg
    └── Q2_6bit_bipolar_DAC_waveforms.jpeg
```

## Q1 – 4-bit DAC

- Input bits: D3–D0; logic levels 0 V and 3.2 V
- Codes: 0 to 15
- Target transfer function: `OUT = code × 0.2 V`
- Target output range: 0 V to 3.0 V
- Load: 10 kΩ
- Op-amp supply labels: VCC = +5 V, VEE = −5 V
- Allowed parts: E24 resistors and up to two UniversalOpamp2 op-amps

Waveform: [Q1 4-bit DAC simulation](assets/Q1_4bit_DAC_waveforms.jpeg)

## Q2 – 6-bit bipolar DAC

- Input bits: D5–D0; logic levels 0 V and 3.2 V
- Codes: 0 to 63, each held for 25 µs
- Reference: VREF = 3.2 V
- Target transfer function: `OUT = (code − 32) × 0.05 V`
- Target output range: −1.60 V to +1.55 V
- Code 32 target: 0 V
- Output step: 50 mV
- Load: 10 kΩ
- Op-amp supply labels: VCC = +5 V, VEE = −5 V
- Allowed parts: E24 resistors and up to three UniversalOpamp2 op-amps

Waveform: [Q2 6-bit bipolar DAC simulation](assets/Q2_6bit_bipolar_DAC_waveforms.jpeg)

## How to view and reproduce

1. Install LTspice (XVII or later).
2. Open the corresponding LTspice schematic (`.asc`) for Q1 or Q2.
3. Do not alter the supplied test-bench sources, load, power-supply labels, or measurement/transient directives.
4. Run the transient simulation.
5. Click the `OUT` net to view the output staircase.
6. Open the SPICE Error Log (`Ctrl+L`) to inspect measured output values.

## Validation targets

| Task | Code | Expected output |
|---|---:|---:|
| Q1 | 0 | 0.00 V |
| Q1 | 15 | 3.00 V |
| Q2 | 0 | −1.60 V |
| Q2 | 32 | 0.00 V |
| Q2 | 63 | +1.55 V |

For Q2, check all 64 measurements. The output must increase at every code transition. The specification also evaluates accuracy and precision under resistor variations.

## LTspice source files not included yet

This package contains the problem statements and waveform screenshots. The completed LTspice schematic files (`.asc`) were not provided for this package.

For a reproducible repository, add your verified completed schematics, for example:
- `Q1_4bit_DAC.asc`
- `Q2_6bit_Bipolar_DAC.asc`

Only add schematics that you have personally checked and run successfully. Screenshots do not replace editable LTspice source files.

## Attribution

The problem statements are included as reference material for this activity. Follow the event organizer's rules for redistribution and attribution before making the repository public.
