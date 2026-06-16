# PLL Frequency Multiplier Circuit Design

Multisim 14 simulation project for a phase-locked loop (PLL) frequency multiplier. The circuit is designed around the competition task requirements: a 1 kHz square-wave reference input, a TL084-based VCO, phase comparison, lead-lag loop filtering, and feedback division for 2x and 4x frequency multiplication.

## Project File

- `circuits/pll_frequency_multiplier_multisim14.ms14` - NI Multisim 14 circuit simulation project.

## Design Target

The project is organized against the full-score test items in the provided PLL frequency multiplier specification.

| Module | Full-score target |
| --- | --- |
| VCO | 50% duty-cycle square wave, logic-level output, 0.5 V to 4.5 V control range, frequency coverage for 1 kHz to 9 kHz operation |
| Divider | Correct divide-by-2 and divide-by-4 outputs |
| 2x PLL mode | With divide-by-2 feedback, 1 kHz reference locks VCO output to 2 kHz |
| 4x PLL mode | With divide-by-4 feedback, 1 kHz reference locks VCO output to 4 kHz |
| Testability | Clearly separated reference input, VCO control/output, divide-by-2 output, and divide-by-4 output test nodes |

## Scoring Checklist

The simulation is intended to support the 80-point hardware test flow:

- VCO test: square-wave output, 48% to 52% duty cycle, `VOL <= 0.5 V`, `VOH >= 4.5 V`, valid low/high control-voltage frequency limits.
- Divider test: 1 kHz input produces 500 Hz at `divide-by-2` and 250 Hz at `divide-by-4`.
- 2x lock test: closed-loop output is a stable square wave from 1950 Hz to 2050 Hz.
- 4x lock test: closed-loop output is a stable square wave from 3950 Hz to 4050 Hz.
- Implementation quality: clean wiring, decoupling capacitors, and consistent power/ground conventions for the physical build.

According to the scoring note, if the closed-loop 2x and 4x functions are both completed, the recommended full-score test path is:

1. 2x closed-loop lock test.
2. 4x closed-loop lock test.
3. VCO standalone test.
4. Physical implementation and decoupling check.

## How to Open

1. Install NI Multisim 14 or a compatible version.
2. Open `circuits/pll_frequency_multiplier_multisim14.ms14`.
3. Verify the test nodes before running each simulation mode.
4. Record the VCO frequency range, divider outputs, 2x lock output, and 4x lock output.

## Notes

- The `.ms14` file is a binary Multisim project, so GitHub cannot show schematic-level diffs.
- For future revisions, add exported screenshots, waveform captures, measured frequency tables, and the final report PDF.
- Simulation results should still be verified on hardware before claiming final competition score.

## License

This project is released under the MIT License. See `LICENSE`.
