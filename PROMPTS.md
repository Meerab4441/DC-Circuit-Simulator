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

## Prompt 2:Second version

**Prompt:**
Now change the code and when there is a floating resistor give an error saying a floating resistor and also the load example button is there remove that button. Create an option of rotating the components when the user select a component by clicking control +R button rotate it by 180 degrees.Also when the user  right clicks the value of source or other components a terminal will pop up asking for the required value  and it can be any value, for source keep it in voltages and for resistors keep it in ohms.Also add a dark and light mode option.Show the current animation.

**Worked?** Partially

**What i checked?**
I checked that now it can change the values of source and resistor.A floating resistor gives an error.The current animation is working but it only shows in the rectangular circuit.The dark and light mode is working perfectly.

**Problems found?**
The changing value terminal is created separatly that works fine but the right click gives you the terminal but its ok button does not work.Secondly the animation works only for the outer loop of circuit.Also it should run the circuit without ground also but it does'nt.

## Prompt 3:Third version
**Prompt:** the right click pop up shows the terminal for changing values but its ok button is not working make it work and secondly when the user opens the web page it shows the default circuit which is wrong.The web page should not show the default circuit it should only show the schematics.Create an option for deleting a component because the clear button removes all the circuit.It can be a button or when user clicks the delete button on keyboard a scissor should appear which will delete the component where the user takes that scissor.Create an option for naming the nodes in the circuit and be clear the node is the one where two components join do not create two dots between two resistors.

**Worked?** partially

**What i checked?** I checked that the changing value terminal works properly now.Secondly the deleting option also works fine.I checked a circuit where i connected the resistor's terminal to the middle of the wire segment rather than the endpoint.

**Problems found?**
Currently, when a component terminal (such as R4) connects to the middle of a wire segment rather than its endpoint, the node-merging logic fails to split/merge the wire into the same electrical node. This causes valid connected components to be falsely flagged as "floating."

**Prompt 4:Fourth version**
Fix the circuit netlist connectivity and MNA (Modified Nodal Analysis) ground-reference solver bugs in this web app:

1. Wire Junctions & T-Connections (Fix False "Floating Component" Errors): Currently, when a component terminal  connects to the middle of a wire segment rather than its endpoint, the node-merging logic fails to split/merge the wire into the same electrical node. This causes valid connected components to be falsely flagged as "floating."
   * Required Fix: Update the graph/node builder so that any terminal or wire endpoint touching any point along an existing wire segment (including T-junctions and mid-segment intersections) splits or merges into a single shared electrical node ID.
2. Ground Reference Assignment (Fix Incorrect `0 V` Node Pinning): When a single Ground symbol is placed on a wire, the solver is failing to propagate `0 V` to the entire connected wire net and is instead arbitrarily defaulting another node (e.g., `N3`) to `0 V` or misassigning node potentials.
   * Required Fix: Ensure the Ground component acts strictly as a zero-potential reference (`V = 0 V`) for the entire connected wire net it touches, and remove that ground node's row/column from the MNA conductance matrix before solving. Never assign `0 V` arbitrarily to non-grounded nodes unless they are directly connected to the ground net or solved to `0 V` through KCL/KVL.
3. Multiple Ground Symbols: Treat all Ground symbols placed anywhere on the canvas as belonging to the same global `0 V` reference node (standard SPICE behavior), rather than creating conflicting or floating ground nets.
Fix component auto-numbering / ID assignment when components are deleted or cut in this circuit simulator:

1. Problem: When a user places a component (such as `R2` after `R1`) and then deletes/cuts it, placing a new resistor next assigns `R3` instead of reusing `R2` (or skips numbers because the counter only increments without accounting for removed components or compacting labels).
2. Required Behavior:
   * Option A — Fill Lowest Available Index (Recommended): When creating a new component of a given type (e.g., Resistor `R`), find the smallest positive integer `n >= 1` not currently used by any existing component of that type on the canvas (e.g., if `R1` and `R3` exist and `R2` was deleted, the next resistor gets `R2`).
   * Option B — Re-index or Clean IDs on Delete: Ensure deleted components are completely removed from active component registries/ID maps so they don't leave ghost entries or force skipped numbers.
3. Edge Cases to Handle:
   * Deleting `R1` when `R1` and `R2` exist should allow the next resistor added to take `R1` (or cleanly re-number if configured that way), without duplicate IDs (`R1` and `R1`).
   * Clearing the canvas (`Clear`) should reset component counters back to `1` (`R1`, `V1`, etc.).
   * Keep labels/readouts (`R1`, `R2`, `R3`, ...) and netlist/MNA references synchronized whenever a component is added, deleted, or renamed.

Fix simulation readout / label overlap and clipping so component values never cover the circuit or get hidden after running:

1. Problem: When the simulation runs, value/voltage/current readouts are drawn directly on top of the circuit lines or other labels, or get clipped/hidden.
2. Required Behavior:
   * Smart Non-Overlapping Placement: Position each component's label and simulation readout (resistance, voltage, current) cleanly offset from the component body and wire segments—for instance, to the left/right of vertical components and above/below horizontal components and check against nearby labels/wires to shift automatically if an overlap would occur.
   * Readable Badge Styling: Give simulation readouts a subtle, high-contrast background pill/box with clear padding and consistent font sizing, while keeping wire/component strokes distinct and ensuring nothing clips outside the canvas or gets hidden behind adjacent elements.
   * Toggle / Hover / Compact Option: Ensure all active component values remain visible during `Run` without blocking adjacent pins or branches, and optionally allow clicking/hovering a component to highlight or inspect its full readout if the circuit gets dense.

**Worked?** Yes

**Problems found:** None



