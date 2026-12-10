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

