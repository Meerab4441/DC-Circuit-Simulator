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


