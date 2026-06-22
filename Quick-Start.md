## Quick baseplate
```python
from PyOpticL.beam_path import BeamPath
from PyOpticL.layout import Component # Base class for all physical components
from PyOpticL.library import Baseplate # Library of general-purpose baseplate component definition class
from PyOpticL.utils import Dimension as dim # Unit handling system for distance quantities
from PyOpticL.utils import cardinal_angle, fix_relative_imports, turn_angle # Dictionaries of angles for standard cardinal directions
fix_relative_imports()
from modules.half_inch_library import beamsplitter_cube, mirror, waveplate # Default component definitions (1/2 inch optics from Thorlabs)

#Create the baseplate
quick_baseplate = Component(label="Example Baseplate", 
    definition=Baseplate(dimensions=(dim(100, "mm"), dim(100, "mm"), dim(1, "in")), optical_height=dim(0.5, "in"),),)

#Add the laser beam
beam = quick_baseplate.add(BeamPath(label="422nm Laser", wavelength=422), position=(0, dim(50, "mm"), 0), rotation=cardinal_angle["right"],)

#Place optics along the beampath
beam.add(beamsplitter_cube(),   beam_index=0b1, distance=dim(50, "mm"),rotation=cardinal_angle["right"],)
beam.add(waveplate(),           beam_index=0b10,distance=dim(30, "mm"),rotation=cardinal_angle["right"],)
beam.add(mirror(),              beam_index=0b11,distance=dim(30, "mm"),rotation=turn_angle["up-right"],)

quick_baseplate.recompute()
```

<img width="300" src="https://github.com/user-attachments/assets/e574a665-78a3-4ac8-ba59-cdb25a40d86b" />

## 0. Install FreeCAD and add PyOpticL as an Addon (see [Getting started](https://github.com/UMassIonTrappers/PyOpticL/tree/main#getting-setup))

i. Install FreeCAD, Python, and Git

ii. Add PyOpticL as a custom addon repository in FreeCAD

iii. Under Edit>Preferences>Addon Manager>Custom Repositories, click the plus icon and enter the following information:
 * Repository URL: https://github.com/UMassIonTrappers/PyOpticL.git
 * Branch: main
 * Press OK to save settings

iv. Install the PyOpticL library In the Addon Manager (Tools>Addon Manager), search for "PyOpticL" and click install.
>Note: if you get an error related to git, try disabling it - Edit>Preferences>Addon Manager>Disable git


## 1. Create a new FreeCAD Macro

PyOpticL designs are Python scripts that run inside FreeCAD as 'macros'. 

1.1 Open FreeCAD, and navigate to "Macro" > "Macros ..."   in the top bar  
   <img width="206" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/c89f2e84-e3f1-493b-bf53-f65630b40073">

1.1 Change the "Users Macro Location" to the PyOpticL Designs folder

```
C:/Users/USERNAME/AppData/Roaming/FreeCAD/v1-1/Mod/PyOpticL/Designs/
```

>All the predesigned modular layouts are in this folder after installation.


1.2 Create a new macro with filetype '.py'

```python
quick_baseplate.py
```

<img width="483" height="386" alt="image" src="https://github.com/user-attachments/assets/a63551a5-da24-4384-b565-7986593bfad6" />

### 1.1 Imports
```python
from PyOpticL.beam_path import BeamPath
from PyOpticL.layout import Component # Base class for all physical components
from PyOpticL.library import Baseplate # Library of general-purpose baseplate component definition class
from PyOpticL.utils import Dimension as dim # Unit handling system for distance quantities
from PyOpticL.utils import cardinal_angle, fix_relative_imports, turn_angle # Dictionaries of angles for standard cardinal directions

fix_relative_imports()

from modules.half_inch_library import beamsplitter_cube, mirror, waveplate # Default component definitions (1/2 inch optics from Thorlabs)
```

### 1.2 Global parameters

Before defining the layout, we can set any global PyOpticL parameters we need. For example, if we want to switch all applicable hardware to metric versions as well as set the "grid" units of the Dimension class to a 25mm grid, we can do so as follows:
```python
from PyOpticL import settings

settings.set_measurement_system("metric")
```

>For a full list of global parameters see [Global Parameters](https://github.com/UMassIonTrappers/PyOpticL/wiki/Global-Parameters).


## 2. Build the layout

By creating an instance of the _Component_ class using one of our definitions, we can place an object in our layout. 

### 2.1 Define and create an instance of the baseplate.
```python
# define and place the baseplate object
quick_baseplate = Component(
    label="Example Baseplate",
    definition=Baseplate(
        dimensions=(dim(100, "mm"), dim(100, "mm"), dim(1, "in")),
        optical_height=dim(0.5, "in"),
    ),
)

#Very last step -> Recompute the CAD
if __name__ == "__main__":
    quick_baseplate.recompute()
```

### 2.2 Add the laser beam to the baseplate 

> Make sure 'recompute' stays at the end of the macro

```python
beam = quick_baseplate.add(
    BeamPath(label="422nm Laser", wavelength=422),
    position=(0, dim(50, "mm"), 0),
    rotation=cardinal_angle["right"],
)
```

<img width="877" height="578" alt="image" src="https://github.com/user-attachments/assets/e32dfec6-d6e6-48ce-aa5a-056e688909d1" />

>'Execute' the macro (CTRL + F6) to see your results so far (you can then use "CTRL+SHIFT+R" as you make edits).

The rotation parameter here can be given either as a single angle (which will be applied as a rotation about the z-axis), or as a tuple of three angles (which will be applied as rotations about the x, y, and z axes, in that order). The starting direction for all rotations is the positive x direction.

**cardinal_angle** and **turn_angle** are dictionaries of convenient angles for layout creation. **Cardinal angle** contains standard top-down cardinal directions (left, right, up, down, ne, se, nw, sw) where "right" is 0 degrees, "up" is 90 degrees, etc. **Turn angle** is quite verbose. It represents the angle of a mirror needed to redirect a beam in the format "\<incoming direction>-\<outgoing direction>". 
> e.g. If a beam is coming from the right and you would like it to go up, you would use turn_angle["right-up"].

### 2.3 Add optics along the laser beam path

While it is possible to define all components using absolute positions as we have done for the beam object, it is much simpler to instead place component along the beam path. To facilitate this, the _add_ function of the beam path object behaves slightly differently.
```python
beam.add(
    beamsplitter_cube(),
    beam_index=0b1,
    distance=dim(50, "mm"),
    rotation=cardinal_angle["right"],
)
```
<img width="398" height="341" alt="image" src="https://github.com/user-attachments/assets/3beb90b0-aef2-420d-be9c-861dae25993c" />


There are 3 necessary arguments for placing a component along the beam:
* The beam index
* One position constraint (distance from the last component, an x coordinate, or a y coordinate)
* The component rotation

### Beam index (binary branching)

The beam index is what allows for placement along branching beam paths.  
Every beam starts at beam index 0b1 (while you could write this as an integer, taking advantage of python's binary literals makes for much better readability).  
Whenever a beam splits, a zero is added to the index of the transmitted beam and a 1 is added to the index of the reflected/diffracted beam.  


<img width="446" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/680ccded-473d-490b-96a3-f2527fd114df">

### 2.4 Place the rest of the components
```python
beam.add(
    waveplate(),
    beam_index=0b10, #Transmitted beam
    distance=dim(30, "mm"),
    rotation=cardinal_angle["right"],
)

beam.add(
    mirror(),
    beam_index=0b11, #Reflected beam
    distance=dim(30, "mm"),
    rotation=turn_angle["up-right"],
)
```
<img width="486" height="355" alt="image" src="https://github.com/user-attachments/assets/1a822c70-799f-442c-9678-97c0d06673ea" />

## 3. Finalize the macro and recompute

At the end of our macro we have been calling __baseplate.recompute()__ to generate the layout. It should always be the last step.

Also, in order to allow us to import this design for use in larger subsystems, we add the conditional check that this function is only called when running the macro directly, not when part of larger subsystem.
```python
if __name__ == "__main__":
    quick_baseplate.recompute()
```

This leaves us with the final macro for our example baseplate design:
```python
from PyOpticL.beam_path import BeamPath
from PyOpticL.layout import Component # Base class for all physical components
from PyOpticL.library import Baseplate # Library of general-purpose baseplate component definition class
from PyOpticL.utils import Dimension as dim # Unit handling system for distance quantities
from PyOpticL.utils import cardinal_angle, fix_relative_imports, turn_angle # Dictionaries of angles for standard cardinal directions
fix_relative_imports()
from modules.half_inch_library import beamsplitter_cube, mirror, waveplate # Default component definitions (1/2 inch optics from Thorlabs)

quick_baseplate = Component(label="Example Baseplate", 
    definition=Baseplate(dimensions=(dim(100, "mm"), dim(100, "mm"), dim(1, "in")), optical_height=dim(0.5, "in"),),)

beam = quick_baseplate.add(BeamPath(label="422nm Laser", wavelength=422), position=(0, dim(50, "mm"), 0), rotation=cardinal_angle["right"],)

beam.add(beamsplitter_cube(),   beam_index=0b1, distance=dim(50, "mm"),rotation=cardinal_angle["right"],)
beam.add(waveplate(),           beam_index=0b10,distance=dim(30, "mm"),rotation=cardinal_angle["right"],)
beam.add(mirror(),              beam_index=0b11,distance=dim(30, "mm"),rotation=turn_angle["up-right"],)

quick_baseplate.recompute()
```

## 4. Run the macro

> You can press CTRL+F6  or hit the green play button ▶ if you are editing the macro or ...

1. Open FreeCAD, and navigate to "Macro" > "Macros ..."   in the top bar  
   <img width="206" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/c89f2e84-e3f1-493b-bf53-f65630b40073">

2. Ensure your macro is in the "User macros location:"  
   <img width="386" height="50" alt="image" src="https://github.com/user-attachments/assets/5c717c15-79b1-416c-92f1-aa801a8cb1ac" />

3. Now select your script in the list and hit "Execute"!  
   <img width="479" height="211" alt="image" src="https://github.com/user-attachments/assets/c158553e-d0ce-49b4-a3c0-068e2faa1ad6" />

## 5. Export the CAD files 

<img width="350"  src="https://github.com/user-attachments/assets/07ec9227-44f1-463d-9e40-a7d67690890c" />

<br>

<img width="100" src="https://github.com/user-attachments/assets/c21cd9eb-720a-4c82-9f2b-3db434d366e1" />

<br>

<img width="206" height="31" alt="image" src="https://github.com/user-attachments/assets/f1e84322-7369-4b25-bde1-99e2f465b2a1" />

Use the PyOpticL workbench to export the CAD files as '.stl'. The CAD for the baseplate and all of the adapters are automatically placed in your downloads folder. 

<img width="350" src="https://github.com/user-attachments/assets/e22e5ad5-2bb9-4a77-bdab-6f5c67b17c20" />

<br>

<img width="350" src="https://github.com/user-attachments/assets/74304fc8-b015-4356-a1a7-b804879eb884" />


## 6. Manufacture your parts (CNC or 3D print)

We recommend having your baseplates CNC'd out of aluminum for the best stability (see our publication in Quantum for details).
We have found that 3D printing the adapters is sufficient. We use resin printing (again see our publication for details). 

However, if you just want to prototype your baseplate and the adapters, it is very fast to 3D print the baseplate to ensure everything 'fits'. 


## That's it! 

Try running other designs in the [macros folder](https://github.com/UMassIonTrappers/PyOpticL/tree/main/Designs/modules) to see more sophisticated layouts.

