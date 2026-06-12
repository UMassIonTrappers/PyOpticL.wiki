## Quick Start

Create a baseplate using PyOpticL.

## 1. Create a new FreeCAD document *AND* Macro

PyOpticL designs are Python scripts that run inside FreeCAD as 'macros' which run on documents. 

1.1 First create a new document (CTRL + N)

1.2 Second create a new macro. (Macro > Macros > Create )

```python
example_baseplate.py
```

<img width="485" height="386" alt="image" src="https://github.com/user-attachments/assets/e62f1270-847b-4ac6-ab91-a5187c54bb8e" />


### 1.1 Imports
```python
from PyOpticL.beam_path import BeamPath
from PyOpticL.layout import Component # Base class for all physical components
from PyOpticL.library import baseplate # Library of general-purpose baseplate component definition class
from PyOpticL.utils import Dimension as dim # Unit handling system for distance quantities
from PyOpticL.utils import cardinal_angle, fix_relative_imports, turn_angle # Dictionaries of angles for standard cardinal directions

fix_relative_imports()

from half_inch_library import beamsplitter_cube, mirror, waveplate # Default component definitions (1/2 inch optics from Thorlabs)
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
example_baseplate = Component(
    label="Example Baseplate",
    definition=baseplate(
        dimensions=(dim(100, "mm"), dim(100, "mm"), dim(1, "in")),
        optical_height=dim(0.5, "in"),
    ),
)

#Very last step -> Recompute the CAD
if __name__ == "__main__":
    example_baseplate.recompute()
```

### 2.2 Add the laser beam to the baseplate 

> Make sure 'recompute' stays at the end of the macro

```python
beam = example_baseplate.add(
    BeamPath(label="422nm Laser", wavelength=422),
    position=(0, dim(1, "in"), 0),
    rotation=cardinal_angle["right"],
)
```

<img width="877" height="578" alt="image" src="https://github.com/user-attachments/assets/e32dfec6-d6e6-48ce-aa5a-056e688909d1" />

>'Execute' the macro to see your intermediate results (you can then use "CTRL+SHIFT+R" as you make edits).


The rotation parameter here can be given either as a single angle (which will be applied as a rotation about the z-axis), or as a tuple of three angles (which will be applied as rotations about the x, y, and z axes, in that order). The starting direction for all rotations is the positive x direction.

**cardinal_angle** and **turn_angle** are dictionaries of convenient angles for layout creation. **Cardinal angle** contains standard top-down cardinal directions (left, right, up, down, ne, se, nw, sw) where "right" is 0 degrees, "up" is 90 degrees, etc. **Turn angle** is quite verbose. It represents the angle of a mirror needed to redirect a beam in the format "\<incoming direction>-\<outgoing direction>". 
> e.g. If a beam is coming from the right and you would like it to go up, you would use turn_angle["right-up"].

### 2.3 Add optics along the laser beam path

While it is possible to define all components using absolute positions as we have done for the beam object, it is much simpler to instead place component along the beam path. To facilitate this, the _add_ function of the beam path object behaves slightly differently.
```python
beam.add(
    beamsplitter_cube(),
    beam_index=0b1,
    distance=dim(30, "mm"),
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
    beam_index=0b10,
    distance=dim(30, "mm"),
    rotation=cardinal_angle["right"],
)

beam.add(
    mirror(),
    beam_index=0b11,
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
    baseplate.recompute()
```

This leaves us with the final macro for our example baseplate design:
```python
from PyOpticL.beam_path import BeamPath
from PyOpticL.layout import Component # Base class for all physical components
from PyOpticL.library import baseplate # Library of general-purpose baseplate component definition class
from PyOpticL.utils import Dimension as dim # Unit handling system for distance quantities
from PyOpticL.utils import cardinal_angle, fix_relative_imports, turn_angle # Dictionaries of angles for standard cardinal directions

fix_relative_imports()

from half_inch_library import beamsplitter_cube, mirror, waveplate # Default component definitions (1/2 inch optics from Thorlabs)

from PyOpticL import settings

settings.set_measurement_system("metric")

# define and place the baseplate object
example_baseplate = Component(
    label="Example Baseplate",
    definition=baseplate(
        dimensions=(dim(100, "mm"), dim(100, "mm"), dim(1, "in")),
        optical_height=dim(0.5, "in"),
    ),
)

beam = example_baseplate.add(
    BeamPath(label="422nm Laser", wavelength=422),
    position=(0, dim(1, "in"), 0),
    rotation=cardinal_angle["right"],
)

beam.add(
    beamsplitter_cube(),
    beam_index=0b1,
    distance=dim(30, "mm"),
    rotation=cardinal_angle["right"],
)

beam.add(
    waveplate(),
    beam_index=0b10,
    distance=dim(30, "mm"),
    rotation=cardinal_angle["right"],
)

beam.add(
    mirror(),
    beam_index=0b11,
    distance=dim(30, "mm"),
    rotation=turn_angle["up-right"],
)

if __name__ == "__main__":
    example_baseplate.recompute()
```

## 4. Run the macro

1. Open FreeCAD, and navigate to "Macro" > "Macros ..."   in the top bar  
   <img width="206" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/c89f2e84-e3f1-493b-bf53-f65630b40073">

2. Select the location of your script in the "User macros location:" bar  
   <img width="437" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/44872b2f-5568-49f5-a5fd-f2c80116e775">

3. Now select your script in the list and hit "Execute"!  
   <img width="491" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/731ee8da-2c4d-4d9a-a31a-9bfad642ba94">

