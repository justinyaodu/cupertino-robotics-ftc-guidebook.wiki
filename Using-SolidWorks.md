_Describes how to build and manipulate CAD parts in SolidWorks._

SolidWorks contains many features; the official tutorial for how to use them can be found at http://www.solidworks.com/sw/resources/solidworks-tutorials.htm. Here is a summary of the important features.

## Using Given Parts in Assemblies

This is probably the function that will be used the most. An assembly is a project that allows you to combine already made parts into one large assembly of those parts through SolidWorks mates. When you start an assembly, you begin by adding parts into the “workspace” by clicking “Insert Components.”

![SolidWorks: Insert components](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/cad/using-solidworks/Using-SW-1.png)

From there you browse for the part you want, and hit open. That adds the part.

![SolidWorks: Insert components](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/cad/using-solidworks/Using-SW-4.png)

Here are the mates you can use when assembling parts:

* Standard Mates
   * Coincident: makes two faces come together
   * Parallel: makes two faces/edges parallel
   * Perpendicular: makes two faces/edges perpendicular
   * Tangent: makes a round face/edge and a flat face/edge tangent to each other
   * Concentric: makes two circular faces/edges have the same center

* Advanced Mates
   * Width: moves an object to the middle of the selected faces (position can be specified)

* Mechanical Mates
   * Gear: mates gears and allows them to move together as if they were in real life

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ![SolidWorks: Gears](https://github.com/justinyaodu/cupertino-robotics-ftc-guidebook/blob/master/images/cad/using-solidworks/Using-SW-5.png)

## Creating Custom Parts

This is the function that allows you to make custom new parts. If there is a part that isn’t in the REV Robotics repository, then we will use this. Below are the functions used for creating a new part:

* Sketch: draws a 2D view of a piece
   * Offset on Surface: makes a 2D proportionally shrunken outline of the selected figure
   * Mirror Entities: reflects sketch over selected line
   * Smart Dimension: dimensions a selected sketch

* Features
   * Extrude Boss Base: stretches a sketch out to make it 3D
   * Extruded Cut: makes holes in the shape of the sketch (works better than a reverse extrusion)
   * Swept Cut: cuts lines in the shape of a sketch
   * Hole Wizard: makes holes for specific purposes such as screwing and tapping
   * Draft: makes the sides of 3D objects slant inward from the bottom by X degrees
   * Fillet: rounds out selected face/edge
   * Instant 3D: moves the 3D object/shape around but doesn’t move the holes/features on it
   * Shell: cuts out the center of the 3D object until it is a certain thickness
   * Color: Select certain part, edit appearance.


* Evaluate:
   * Measure : tells distance between selected entities

## Keyboard Commands

* Ctrl-
   * S : save (only works while not using tools such as Extrude; close the tool's dialog to use Ctrl-S)
   * W : close SolidWorks tab
   * T : opens all sub files on the left side of the screen
   * O : open a file
   * P : print
   * A : select all
   * F : find
   * Z : undo past actions (if functions/tools were use,d all of the changes by the function/tool are undone at once)
   * B : rebuild
   * N : new file, assembly, drawing
   * 1-7 for views
      * 1 = front 
      * 2 = back 
      * 3 = left
      * 4 = right
      * 5 = top
      * 6 = bottom
      * 7 = isometric

* F() - check the bottom of the screen
   * F1 opens help
   * F3 opens snaps
   * F5 opens filters
   * F7 opens spellcheck
   * F9 hides the side panels
   * F10 hides everything but the model
   * F11 enlarges screen
