# Morphogenesis Simulator Program Manual

Check links here for instructions on how to use the most recent version of the morphogenesis simulator GUI program

# Contents

## Getting Started
To run the program, double-click the launcher .jar file in the explorer. Make sure you have at least Java 8 installed to be able to run the program.

## Grouping Objects
You can easily group objects to more easily change physics. Each physics object can only be assigned to one group.
To create a group, first click and drag around physics objects (such as the hexagonal cells in this image). The inspector on the left-hand side will indicate multiple entities have been selected.
![image of selecting objects](https://github.com/jsutlive/MorphogenesisSimulationV2/blob/master/assets/reference/tutorial_grouping.png)
While multiple objects are selected, you can edit common components. For this tutorial, I've changed the mesh renderer's default color to green. By clicking the "Group" button, the objects will be grouped. 
![image of altering parameters and grouping objects](https://github.com/jsutlive/MorphogenesisSimulationV2/blob/master/assets/reference/tutorial_grouping_p2.png)
When objects are grouped, the right-hand side of the UI will have a new icon with a "group" icon and a number. You can now click this button to re-select the group to observe changes in its properties or make group edits.
![image of grouped object in UI](https://github.com/jsutlive/MorphogenesisSimulationV2/blob/master/assets/reference/tutorial_grouping_p3.png)

## Exporting Data and Images
Images can be exported from the simulation. To take a picture go to "File" -> "Export Image". An explorer/finder window will pop up, and you can export an image to that file location.
