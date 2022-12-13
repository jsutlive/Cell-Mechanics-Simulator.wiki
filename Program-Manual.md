# Morphogenesis Simulator Program Manual

Check links here for instructions on how to use the most recent version of the morphogenesis simulator GUI program

# Contents

## Getting Started
To run the program, double-click the launcher .jar file in the explorer. Make sure you have at least Java 8 installed to be able to run the program.

## Managing Objects
[Grouping Objects](https://github.com/jsutlive/MorphogenesisSimulationV2/wiki/Grouping-Objects)
You can easily group objects to more easily change physics. Each physics object can only be assigned to one group.
To create a group, first click and drag around physics objects (such as the hexagonal cells in this image). The inspector on the left-hand side will indicate multiple entities have been selected. Click the "G" button at the top of the inspector pane to group the cells.
<p align="center">
<img src="https://github.com/jsutlive/MorphogenesisSimulationV2/blob/master/assets/reference/tutorial_grouping.png"
     alt="Select and group cells with the group button"
     width="750"
     style="float: left; margin-right: 10px;" />
</p>
When the objects are grouped, you should notice the group settings pane appear. Additionally, you should notice a new group icon appear on the right side of the window in the object pane.
<p align="center">
<img src="https://github.com/jsutlive/MorphogenesisSimulationV2/blob/master/assets/reference/tutorial_grouping_p2.png"
     alt="Groups appear in object pane and show the group settings pane"
     width="750"
     style="float: left; margin-right: 10px;" />
</p>
When the settings are changed in the group settings pane, we can see that the name has changed the label on the object pane, and the color has changed to that of the assigned color. Notice this also changes the default color in our renderer for these objects to make them easier to identify by their groups. If we want to override this color change to the physics objects, we can do so by editing the default color of the mesh renderer component in the inspector.
<p align="center">
<img src="https://github.com/jsutlive/MorphogenesisSimulationV2/blob/master/assets/reference/tutorial_grouping_p3.png"
     alt="Alter parameters in the group settings pane"
     width="750"
     style="float: left; margin-right: 10px;" />
</p>
Removing groups can be done by clicking the "U" ungroup button in the inspector. You must select a group via the object pane or have not changed selection after creating a group in order for this option to be available. Note that after ungrouping, changes made to the objects while grouped will persist.
<p align="center">
<img src="https://github.com/jsutlive/MorphogenesisSimulationV2/blob/master/assets/reference/tutorial_grouping_p4.png"
     alt="Alter parameters in the group settings pane"
     width="750"
     style="float: left; margin-right: 10px;" />
</p>
## Exporting Data and Images
Images can be exported from the simulation. To take a picture go to "File" -> "Export Image". An explorer/finder window will pop up, and you can export an image to that file location.
