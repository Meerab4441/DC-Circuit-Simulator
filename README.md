# DC-Circuit-Simulator
# DC Circuit Simulator

A DC circuit simulator that runs in your web browser. Draw a circuit on a grid, press **Run**, and see every node voltage and branch current, with animated current flowing through the wires.

Built with plain HTML, CSS and JavaScript (a single `index.html` file, no libraries) as a semester project, using an AI coding assistant to write the code and hand calculations to check every result.

**Live demo:** https://github.com/Meerab4441/DC-Circuit-Simulator

## Features

- **Schematic editor:** place a DC voltage source, resistors, bulbs, wires and ground on a grid, and set their values.
- **Nodal analysis solver:** uses Modified Nodal Analysis (G·V = I) to find all node voltages and branch currents, and shows them in a results panel.
- **Clear error messages:** missing source, missing ground, floating resistor, shorted source, conflicting sources and invalid values are reported in plain words.
- **Current animation:** after **Run**, moving dots show the direction of conventional current. Bigger currents move faster and use larger dots.
- **Glowing bulb:** a bulb gets brighter as the power through it increases.
- **Live readouts:** each part shows its name and value, and after a run its current and voltage. Hover over or select a part to see its full readout (V, I and P).
- **Named nodes:** click a node dot (where parts join) to give it a name such as `Vout`. The name shows on the grid and in the results.
- **Smart wiring:** a part or wire touching the middle of a wire joins it (T-junctions). All ground symbols count as the same 0 V reference.
- **Scissors tool:** delete a single part without clearing the whole circuit.
- **Dark and light mode:** your choice is remembered.

## How to use

1. Open `index.html` in a browser (or the live demo link).
2. Pick a tool from the toolbar. For two-ended parts (source, resistor, bulb, wire) click one grid point, then another. For a source, click the **−** end first, then the **+** end. Ground takes a single click.
3. Right-click a part (or its value text) to type its value. Sources use volts and resistors and bulbs use ohms. You can type `470`, `4.7k`, `2.2M` or `500m`.
4. Press **Run** to solve the circuit.
5. Read the node voltages and branch currents in the **Results** panel and on the grid.

Parts connect only where their ends meet on the same grid point.

