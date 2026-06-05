# 4x4 Matrix Keypad PCB Design

## Project Overview

This project presents the design and development of a 4x4 Matrix Keypad PCB using Cadence Allegro. The keypad is designed using a row-column scanning method to efficiently interface 16 input keys with minimal GPIO usage.

## Design Concept

The keypad consists of 16 tactile switches (SW) arranged in a 4x4 matrix configuration. Each key is formed by the intersection of a row and column, enabling efficient scanning using microcontrollers.

## Design Flow

### 1. Schematic Design

* Designed a 4x4 matrix keypad using 16 push button switches (SW / tactile switches).
* Defined ROW (R1–R4) and COLUMN (C1–C4) net connections.
* Implemented proper matrix wiring for efficient key scanning.

### 2. PCB Layout Design

* Arranged switches in a 4x4 grid format for keypad structure.
* Maintained equal spacing for proper alignment and usability.
* Ensured clean footprint placement for all switches.

### 3. PCB Routing

* Routed ROW signals horizontally and COLUMN signals vertically.
* Maintained proper trace connections without short or open circuits.
* Followed standard PCB routing practices.

### 4. Design Rule Check (DRC)

* Performed DRC to verify electrical and layout correctness.
* Resolved all layout violations before finalization.

### 5. Manufacturing Outputs

* Generated Gerber files for PCB fabrication.
* Generated NC Drill files for drilling information.

### 6. Final Verification

* Verified Gerber and NC Drill files using ViewMate.
* Checked layer alignment, routing accuracy, and drill positions.

## Tools Used

* Cadence Allegro PCB Designer
* ViewMate

## Skills Demonstrated

* Schematic Design
* Matrix Keypad Design
* PCB Layout Design
* Component Placement
* PCB Routing
* Design Rule Check (DRC)
* Gerber Generation
* NC Drill File Generation
* PCB Verification

## Project Outputs

* 4x4 Matrix Keypad Schematic
* PCB Layout Design
* Gerber Files
* NC Drill Files
* ViewMate Verification

## Author

ECE Student | PCB Design Enthusiast
