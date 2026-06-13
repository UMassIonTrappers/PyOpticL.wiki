## SCALABLE OPTICAL DESIGN
Script-based optical design enables new paradigms of scalable optical layout through inheritance of the scalable nature of code. To showcase this, we used PyOpticL to roughly recreate the layout from an optical interferometry experiment ([https://arxiv.org/abs/2012.01625](https://arxiv.org/abs/2012.01625)) designed to demonstrate quantum supremacy through Boson Sampling. The experiment used custom vertical arrays ( 6 × 6 ) of optical elements and input layouts of sets of 50 optical elements. We hope that this example inspires more creative applications of PyOpticL with sophisticated 3D routing between
modular baseplates.



3D layouts from PyOpticL (rendered in Blender):

![redstone_prelim_render](https://github.com/user-attachments/assets/979d482c-05e8-4e63-ae86-492a952fd7cc)

Full ['redstone'](https://minecraft.fandom.com/wiki/Tutorials/Redstone_computers) quantum computer layout made in PyOpticL (rendered in Blender):

![image](https://github.com/user-attachments/assets/d044d69e-76b9-4974-b5bb-9df68bdedbdc)

Minimal working example of a grid:

<img width="560" height="485" alt="image" src="https://github.com/user-attachments/assets/4ea6af1e-b97c-4db2-a023-72dc3a52d5aa" />


```python
import math
from PyOpticL.beam_path import BeamPath
from PyOpticL.layout import Component
from PyOpticL.library import baseplate, optics, thorlabs
from PyOpticL.utils import Dimension as dim
from PyOpticL.utils import fix_relative_imports
fix_relative_imports()
from components import grid_optics_mount, km05t_laser

redstone = Component(
    label="Baseplate",
    definition=baseplate(
        dimensions=(dim(60, "in"), dim(30, "in"), dim(1, "in")),
        optical_height=0,
    ),
)

n_grid = 6

grid = redstone.add(
    Component(
        label="Mirror Grid",
        definition=grid_optics_mount(
            n_grid=n_grid,
            component_definition=km05t_laser(),
            optical_height=abs(thorlabs.kinematic_mount_km05t.mount_position[2]),
        ),
        recompute_priority=-1,
    ),
    position=(dim(20, "in"), dim(15, "in"), 0),
    rotation=(0, 0, -45),
)

for obj in grid.get_object().Children:
    obj.Proxy.add(
        BeamPath(
            label="Beam",
            bound_parent=redstone,
            final_distance=dim(20, "in"),
        ),
        position=(0, 0, 0),
        rotation=(0, 0, 0),
    )

if __name__ == "__main__":
    redstone.recompute()
```

# Full Source Code:

https://github.com/UMassIonTrappers/PyOpticL/blob/main/Designs/project_redstone/project_redstone.py

>Note that the full layout takes time to render due to many optics.

Rendered in FreeCAD:

<img width="676" height="381" alt="image" src="https://github.com/user-attachments/assets/0eada4cf-8cb4-4ac6-9d12-39f5c68e936c" />



