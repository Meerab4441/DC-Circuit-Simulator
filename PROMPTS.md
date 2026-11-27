# PROMPTS.md

## Prompt 1: First version

**Prompt:**
Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid
where I can place a DC voltage source, resistors, a ground and wires, connect
them, and set their values. Add a Run button that solves the circuit with
nodal analysis and prints every node voltage and branch current. Start with
the simplest version that works for one source and two resistors in series,
and explain the code structure before writing it.

**Worked?** (yes)

**What I checked:**
Tested 12 V with two 1 kΩ resistors in series. Hand calculation: 6 mA, middle node 6 V. The app showed: (It showed middle voltage 6V  and current which was 6mA leaving the source and resistors current was also shown 6mA as it was a series circuit.)

**Problems found:** (none)
