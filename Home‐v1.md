## Quickstart Guide


1. Open a new document (Ctrl + N) in FreeCAD:  
   <img width="218" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/76993396/b7f42c17-0c3d-41cf-80d3-b917ff01af9b">  

   > If you do not open a new document (Ctrl + N) in FreeCAD, then FreeCAD will have no where to put the model it creates from your script...
   > It will look like 'nothing is happening'.

2. Once you have a new document open, then Navigate to "Macro" > "Macros ..."  
   <img width="206" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/c89f2e84-e3f1-493b-bf53-f65630b40073">

3. Select the location of your script in the "User macros location:" bar  
   <img width="437" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/44872b2f-5568-49f5-a5fd-f2c80116e775">

4. Now select your script in the list and hit "Execute"!  
   <img width="491" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/731ee8da-2c4d-4d9a-a31a-9bfad642ba94">

Once you've run your script once it will then also appear in the "Macro" > "Recent macros" drop down list  
Or you can re-run your last macro with Ctrl-Shift-1

### PyOpticL Components and Terminology

#### Baseplate
A baseplate is the base object you build designs on. It represents a physical plate, and all objects placed onto it are positioned relative to the baseplate.

A baseplate also provides the helper functions used to build layouts:
- Adding beam paths
- Placing elements at fixed coordinates
- Placing elements *along the beam* (so you don’t have to hand-calculate positions)

#### Component
A component is any optical or mechanical element you place onto a baseplate: mirrors, waveplates, fiberports, mounts, adapters, and so on.

#### Component Class
A component class is the “definition” of a part in the library. This is a Python class that describes:
- what parameters the user can adjust (drilling on/off, sizes, options, etc.)
- how the 3D geometry is created when FreeCAD recomputes
- what drilling geometry (if any) should be applied to the baseplate

#### Beam Path
A beam path is an object that allow geometric simulation of an optical beam as it travels through the layout.

### PyOpticL Usage Basics

At the top of most designs you will create a **baseplate**, then add one or more **beam paths**, then place components either at fixed coordinates or along a beam.

#### 1) Create a baseplate
A design usually starts by defining a baseplate (often inside a function so it can be imported into other files):

```python
baseplate = layout.baseplate(...)
```

#### 2) Add a beam path
Once you have a baseplate, add a beam path:

```python
beam = baseplate.add_beam_path(x=..., y=..., angle=...)
```

#### 3) Place components at fixed coordinates
To place a component at a specific x/y coordinate on the baseplate, use `baseplate.place_element(...)`. You provide:
- a name (label in the tree)
- the component class (usually from `optomech`)
- x/y coordinates
- an angle

Example:

```python
baseplate.place_element("Input Fiberport", optomech.fiberport_mount_hca3,
                        x=..., y=..., angle=...)
```

#### 4) Place components along the beam path
To place components *along the beam*, use `place_element_along_beam(...)`. Unlike fixed components, the position of an inline component is defined by one of the following:
- the distance from the last component in the beam path
- a absolute x or y coordinate
By placing components along the beam path, designs can be created such that they can dynamically adjust to any changes made.

Example:

```python
baseplate.place_element_along_beam("Beam Splitter", optomech.cube_splitter, beam,
                                   beam_index=0b1, distance=40, angle=...)
```

# How-to create a macro script to generate a simple example baseplate:

<img height="350" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/91bd888c-445e-4395-8226-3a4cbce72092">
<img height="350" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/0735455e-8161-4ce9-9bf4-3346da3bd8be">

**The general format for a baseplate script is as follows:**

```python
from PyOpticL import layout, optomech

# define baseplate constants, calculate parameters, etc.

# define the baseplate as a function so it can be imported into other files
def example_baseplate(x=0, y=0, angle=0):

    # define baseplate and beam
    # add components

# draw the baseplate if the file is run as a macro
if __name__ == "__main__":
    example_baseplate()
    layout.redraw()
```

**The first thing to do is define our baseplate parameters and other constants**  
For most files, this will look something like this:
```python
# baseplate sizing
base_dx = 4*layout.inch
base_dy = 4*layout.inch
base_dz = layout.inch
gap = layout.inch/8

# x-y coordinates of mount holes (in inches)
mount_holes = [(0, 0), (0, 3), (3, 0), (3, 3)]

# y coordinate of beam input
input_y = 1.5*layout.inch
```
The footprint of a given baseplate is defined by the **dx** and **dy** parameters with a **gap** distance removed from all sides. Because of this, the **dx** and **dy** parameters more so define the space allotted to the baseplate rather than its physical size. The **gap** defines the tolerance around the baseplate such that two can be mounted directly next to one another without issue.  

**Next we can start building our layout**  
Everything we add to our layout should be defined inside of a function so it can be imported into other files.
```python
def example_baseplate(x=0, y=0, angle=0):

    # define and place baseplate object
    baseplate = layout.baseplate(base_dx, base_dy, base_dz, x=x, y=y, angle=angle,
                                 gap=gap, mount_holes=mount_holes)
```
It's important to save the baseplate instance here as it will be used to place all the components.

---
# Metric vs. Imperial 

**For users working with a metric optical table:** pass ```metric=True``` to the layout.baseplate function to switch from using a 1-inch grid with 1/4-20 bolts for baseplate mounting to using a 25mm grid with M6 bolts instead.

The default is currently imperial with a 1-inch grid and 1/4-20, so it is not necessary to explicitly set metric to false.

---


Now we can begin placing beams and components  
First we'll place a beam and an input fiberport:
```python
    # add beam
    beam = baseplate.add_beam_path(x=gap, y=input_y, angle=layout.cardinal['right'])

    # add input fiberport, defined at the same coordinates as beam
    baseplate.place_element("Input Fiberport", optomech.fiberport_mount_hca3,
                            x=gap, y=input_y, angle=layout.cardinal['right'])
```
The first two arguments of any component placement function are:  
* The name for the component
* The object class for the type of component desired  
All available object classes can be found under the [Optomech section of the docs](https://github.com/UMassIonTrappers/PyOptic/tree/main/docs#optomech)  

How you define the position of the part can vary.  
Both the beam and input fiberport are placed using an x, y coordinate and angle.  
The rest of the parts will be defined along the beam instead:
```python
    # add splitter component along beam, 40 mm from beam input
    baseplate.place_element_along_beam("Beam Splitter Cube", optomech.cube_splitter, beam,
                                       beam_index=0b1, distance=40, angle=layout.cardinal['right'],
                                       mount_type=optomech.skate_mount)

    # add waveplate along the transmitted beam, 35 mm from the splitter cube, mounted in a rotation stage
    baseplate.place_element_along_beam("Rotation Stage", optomech.waveplate, beam,
                                       beam_index=0b10, distance=25, angle=layout.cardinal['right'],
                                       mount_type=optomech.rotation_stage_rsp05)

    # add mirror along the reflected beam, 1 inch from the splitter cube, mounted in a polaris mount
    baseplate.place_element_along_beam("Mirror", optomech.circular_mirror, beam,
                                       beam_index=0b11, distance=layout.inch, angle=layout.turn['up-right'],
                                       mount_type=optomech.mirror_mount_k05s1)

    # add output fiberport along the beam, defined by settings it's x position to the edge of the baseplate
    baseplate.place_element_along_beam("Output Fiberport", optomech.fiberport_mount_hca3, beam,
                                       beam_index=0b11, x=base_dx-gap, angle=layout.cardinal['left'])
```
There are 4 necessary arguments for placing a component along the beam:
* The beam path object
* The beam index
* The component angle
* One placement defining argument, this can be the distance from the last component, an x coordinate, or a y coordinate. 

The beam index is what allows for placement along complex beam paths involving splits and diffractions.  
You should think of the beam index as a binary string, with each 1 and 0 representing what path the beam took at each junction.  
Every beam starts at beam index 0b1 (while you could write this as an integer, taking advantage of python's binary literals makes for much better readability).  
Whenever a beam splits, a zero is added to the index of the transmitted beam and a 1 is added to the index of the reflected/diffracted beam.  
This image should help demostrate the structure:  
<img width="446" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/680ccded-473d-490b-96a3-f2527fd114df">

The ability to define different placement conditions can also be very helpful for both dynamic baseplate designs and specific components.  
As can be seen in the example script, something like a fiberport can be defined by an x coordinate rather than a distance to ensure it is always placed at the edge of the baseplate.

One last thing to note is the use of the layout.turn dictionary for mirror angles.  
The declaration is quite verbose, layout.turn['down-right'] will place a mirror which would take a downwards beam and reflect it to the right, ie placing the mirror at 45 degrees.

**Now that we have our script, we're ready to run it in FreeCAD!**  
To recap, we should now have something like this:
```python
from PyOpticL import layout, optomech

# baseplate constants
base_dx = 4*layout.inch
base_dy = 4*layout.inch
base_dz = layout.inch
gap = layout.inch/8

# x-y coordinates of mount holes (in inches)
mount_holes = [(0, 0), (0, 3), (3, 0), (3, 3)]

# y coordinate of beam input
input_y = 1.5*layout.inch

# function so baseplate can be added to other layouts
def example_baseplate(x=0, y=0, angle=0):

    # define and place baseplate object
    baseplate = layout.baseplate(base_dx, base_dy, base_dz, x=x, y=y, angle=angle,
                                 gap=gap, mount_holes=mount_holes)

    # add beam
    beam = baseplate.add_beam_path(x=gap, y=input_y, angle=layout.cardinal['right'])

    # add input fiberport, defined at the same coordinates as beam
    baseplate.place_element("Input Fiberport", optomech.fiberport_mount_hca3,
                            x=gap, y=input_y, angle=layout.cardinal['right'])

    # add splitter component along beam, 40 mm from beam input
    baseplate.place_element_along_beam("Beam Splitter Cube", optomech.cube_splitter, beam,
                                       beam_index=0b1, distance=40, angle=layout.cardinal['right'],
                                       mount_type=optomech.skate_mount)

    # add waveplate along the transmitted beam, 35 mm from the splitter cube, mounted in a rotation stage
    baseplate.place_element_along_beam("Rotation Stage", optomech.waveplate, beam,
                                       beam_index=0b10, distance=25, angle=layout.cardinal['right'],
                                       mount_type=optomech.rotation_stage_rsp05)

    # add mirror along the reflected beam, 1 inch from the splitter cube, mounted in a polaris mount
    baseplate.place_element_along_beam("Mirror", optomech.circular_mirror, beam,
                                       beam_index=0b11, distance=layout.inch, angle=layout.turn['up-right'],
                                       mount_type=optomech.mirror_mount_k05s1)

    # add output fiberport along the beam, defined by settings it's x position to the edge of the baseplate
    baseplate.place_element_along_beam("Output Fiberport", optomech.fiberport_mount_hca3, beam,
                                       beam_index=0b11, x=base_dx-gap, angle=layout.cardinal['left'])

# this allows the file to be run as a macro or imported into other files
if __name__ == "__main__":
    example_baseplate()
    layout.redraw()
```

1. Launch FreeCAD 
2. Open a new document (Ctrl + N):  
   <img width="218" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/76993396/b7f42c17-0c3d-41cf-80d3-b917ff01af9b">  

3. Navigate to "Macro" > "Macros ..."  
   <img width="206" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/c89f2e84-e3f1-493b-bf53-f65630b40073">

4. Select the location of your script in the "User macros location:" bar  
   <img width="437" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/44872b2f-5568-49f5-a5fd-f2c80116e775">

5. Now select your script in the list and hit "Execute"!  
   <img width="491" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/731ee8da-2c4d-4d9a-a31a-9bfad642ba94">

Once you've run your script once it will then also appear in the "Macro" > "Recent macros" drop down list  
Or you can re-run your last macro with Ctrl-Shift-1

Lastly, you can use the **Export Cart** function to prepare an order list of parts for the design and the **Export STLs** function to export all baseplates and adapters for fabrication.

**Congratulations! You're ready to start making your own layouts in PyOpticL, so get making!**


## Workbench Functions:
* **Re-Run Last Macro** - Clears and re-draws last baseplate, great for quickly checking changes
* **Recalculate Beam Path** - Useful to check beam paths when applying in-editor modifications
* **Toggle Component Visibility** - Easily hide all beams and components
* **Toggle Draw Style** - Toggle wire-frame draw style to easily check for hidden issues
* **Export STLs** - Export all baseplates and adapter components to STL for fabrication
* **Export Cart** - Export all parts to both a spreadsheet and a csv compatible with Thorlabs upload-a-cart system
* **Reload Modules** - Reload all PyOpticL modules, great for debugging new parts
* **Get Orientation** - Automatic orientation and importing of new components from STEP files
* **Get Position** - Measure offsets and mount locations from oriented STEP file

(These functions can also be scripted into macros if desired)


## Model Import Guide

**For this guide we'll be importing the Polaris mirror mount model K05S1:**  
<img width="300" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/6730be2a-073a-4921-9e2c-d618a65865f0">  

**We'll start by getting the model for our component into FreeCAD**  
First, download the STEP file for the component from the Thorlabs website:  
https://www.thorlabs.com/thorproduct.cfm?partnumber=POLARIS-K05S1  

Ensure the name of the STEP file is clear and not augmented as this will be used for stl naming automatically.  
For example, our file is named "POLARIS-K05S1-Step.step", so ensure it's not "POLARIS-K05S1-Step(2).step" or similar.  

Now in FreeCAD, go to File > Open and select the STEP file.  

**We're now ready to start orienting the component**  
There are two factors used to get orientation, a selection around the optical center or mount point and the camera facing.  

The first step should be defining the center point.  
This can be done in several ways depending on the geometry, however the general idea is to select edges or points that frame the optical center.  
Different kinds of selections provide different information about the center location.
* If you select a point it will use the coordinates of the point
* If you select a straight edge it will use the center of the edge
* If you select a circular edge it will use the center of the circle it outlines

If you select multiple edges or points, it will take all the positions acquired from the rules above and average them.  
If this doesn't seem clear yet don't worry, the guide will cover examples of the different selection options.  

For any optical component, the center should be defined as the optical center.  
For mounts and other components, centering it on a mounting region is usually best.  

For our case, we're dealing with a mirror mount, so we want to define the center as the center of the backplane the mirror will rest against.  
To do this, we'll select the circular edges around this backplane:  
<img width="300" alt="Untitled picture" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/cc3e64f1-1b4f-4650-9186-1fb630e545ef">  
Make sure to keep these edges selected until after the orientation is complete.  

Our next task is to define the correct rotation of the part.  
All you need to do is orient the FreeCAD viewer such that the "front" of the component is facing you.  
In general, this means with the normal of the optic facing you and the post mounting facing down:  
<img width="300" alt="Untitled picture" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/ec2e2021-4710-4dda-a5cd-5667e8b0a10e">  
This facing needs to be exact, so once you've got it close you should click the appropriate face on the FreeCAD camera orientation cube to align perfectly to that face:  
<img width="100" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/72b766ba-cf0b-4bd1-a1fb-782b6f479d71">  

Once this is all done you can go to the PyOpticL toolbar and run the "Get Orientation" function:  
<img width="191" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/76993396/7d8125ad-1fec-47c6-a68b-d80c2eb2f07f">
<img width="400" alt="Untitled picture" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/fb5acc6a-cd2a-4907-a28b-4c5574e0e486">  

You should now see the model re-orient itself according to your specifications.  
The "front" of the model should now be on the right face as defined in FreeCAD.  
By enabling the origin crossing in View > Toggle axis cross, you can check if the center is where you expect.  
<img width="350" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/aee1fdd1-b3ba-4a52-b49e-b4df57c07134">


You should also notice an output like this in the FreeCAD console:  
```_import_stl("POLARIS-K05S1-Step.stl", (90, 0, -90), (-4.514, 0.254, -0.254))"```   
This is the command you'll use when adding this model into a PyOpticL component.  
For convenience, the STL for the model is automatically exported to the library when the orientation function is run.  
Note that for something like mirrors there may need to be an additional offset based on the mirror thickness which should be handled in your component function.  

**Now that the component is oriented, we can check the mounting positions**

In this case, the mirror mount has one bolt hole and two alignment pins which need to be measured.  

The selection rules here are exactly the same as those for getting the center earlier.  
Let's start with the bolt hole.  
As you can see, the hole is recessed a bit so we can't use it's edges directly:  
<img width="400" alt="Untitled picture" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/7cf7f288-02e0-42bb-8722-9f7dfd0b7335">

Instead, we can select the two lines on the bottom which perfectly frame this hole:  
<img width="400" alt="Untitled picture" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/e5775dc5-20c2-43e7-90c4-f3b18eed9dcd">  
This selection will give us the half-way point between the centers of the two lines, which also corresponds to the mount location.  

You can then run the "Get Position" function in the PyOpticL toolbar:  
<img width="400" alt="Untitled picture" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/c91c39c1-cbbd-4faf-9c0b-3202372bc615">  

You should see an output in the console like this:  
```(-8.017, 0, -12.7)```  
This represents the x, y, and z offset between the mount hole and the center we defined earlier.  
So this translation can be used directly in the drilling positions for the part in PyOpticL.  

This process can be repeated for the two alignment pins.  
However, the left pin gives us a good example of how we can define the same position using different selections:  
<img height="200" alt="Untitled picture" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/9e279000-a227-4f79-a062-cf434c22a47f">
<img height="200" alt="Untitled picture" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/95184794-a794-4b79-be58-9a786ca3885a">  
These two selections both output the same center point of the pin slot.  


**Congratulations! You can now import new models into PyOpticL. Check out the [optomech library](https://github.com/UMassIonTrappers/PyOptic/blob/main/PyOptic/optomech.py) for examples on how to create full PyOpticL components.**

### How to Create a Component Class

General conventions:
* Component naming should follow a clear convention. In the case of an off-the-shelf component, the name should follow:
  type_of_component_partnumber, e.g. `mirror_mount_km01`
  For custom components try to use highly descriptive names such as `isomet_aom_bracket_for_km100`.
* Transparency in calculations. Always try to make it clear where positions or values are derived from. If possible, define important positions as named constants and reference them as needed. Hand-calculating values from measurements and hardcoding them directly is typically discouraged.

A component class is a Python class that controls both the parameters and the geometry of a part.

#### Class Variables (optional)
Pre-defined constants such as:
* colors used for display
* bolt standards used for mounting
* important dimensions or offsets used in geometry and drilling

#### `__init__()`
The init function is where you define all user-adjustable parameters. In practice this means adding properties that appear in the FreeCAD property panel, such as:
* `Drill` (whether the part should generate drilling)
* sizes (lengths, diameters, thicknesses)
* optional configuration toggles
These properties need to be loaded as FreeCAD properties as such:
obj.addProperty('App::PropertyLength', 'Width').Width = width
This is also where any optical properties are defined. The available optical properties are:
* transmission: Whether the beam continues through the component
* reflection_angle: Angle used for reflected/pick-off beam direction
* diffraction_angle: Angle used for diffracted beam direction
* diffraction_dir: Which way diffraction goes (forward/backward directions)
* focal_length: Effective focal length for lens-like components
* max_angle: Maximum supported beam incidence/placement angle
* max_width: Maximum supported beam width/aperture
* block_width: Width of region treated as blocking/clipping the beam
* optical_axis_offset: Offset between mechanical center and optical axis


#### `execute()`
This is where the geometry is created (or updated) when FreeCAD recomputes. During this function the following should be defined:
* obj.Shape: the objects geometry represented as a FreeCAD Part object
* obj.DrillPart the drilling for the component (if applicable) also as a FreeCAD Part object
For more info on defining FreeCAD Part objects in python, see the FreeCAD documentation


## Video Guide for Importing and Drawing
**Importing Demo**

<p align="center">
  <a href="https://drive.google.com/file/d/1EsDn975QtS3RbcAuYvVXQFTkRPD-vQxq/view?usp=drive_link">
    <img src="https://github.com/UMassIonTrappers/PyOpticL/blob/red_stone/import%20testing%20icon.png" width="450"/>
  </a>
</p>

**Create Drawing Demo**
<p align="center">
  <a href="https://drive.google.com/file/d/1BhiUFSxeToMtY0VA3zvfTcdjwO41GlLA/view?usp=drive_link">
    <img src="https://github.com/UMassIonTrappers/PyOpticL/blob/red_stone/create%20drawing%20icon.png" width="450"/>
  </a>
</p>