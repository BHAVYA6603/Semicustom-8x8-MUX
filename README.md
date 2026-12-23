# Semicustom 8×8 MUX

## Overview

This project describes an 8-to-1 multiplexer with an 8-bit data path. A 3-bit select signal chooses one of eight 8-bit inputs for the 8-bit output. The repository includes the synthesis report and an ASIC layout image.

The listed interface has 75 signals: 64 data inputs, 3 select inputs, and 8 outputs. The report calls this a 67-pin interface, which does not match its listed port widths.

## Synthesis Results (Cadence Genus, 90 nm)

The report gives results for a slow process corner at 0.9 V and 125 °C, with a 2.0 ns delay target.

| Metric | Reported result |
| --- | ---: |
| Standard cells | 53 |
| Total cell area | 286.865 µm² |
| Total power | 11.249 µW |
| Critical path delay | 1.092 ns |
| Setup slack | +908 ps |

## Physical Layout

![8×8 multiplexer ASIC layout](layout.png)

The report describes the synthesized netlist and SDC as suitable for downstream place-and-route in Cadence Innovus. It does not include GDSII output.

## Design Flow and Tools

- **Behavioral verification:** Cadence Xcelium, using select sweeps and walking-one data patterns, as described in the report.
- **Synthesis:** Cadence Genus targeting a 90 nm standard-cell library.
- **Physical design:** A layout image is included; the report discusses Innovus as a downstream place-and-route flow.

## Repository Contents

- [`power and area report.pdf`](power%20and%20area%20report.pdf) — RTL description, verification methodology, and reported synthesis, timing, and power results.
- [`layout.png`](layout.png) — ASIC layout image.
