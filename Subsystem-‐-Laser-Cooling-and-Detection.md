## Laser Cooling and Detection Subsystem:
1. **ECDL** - Extended Cavity Diode laser
1. **Isolator** - Optical isolator and cylindrical lens pair
1. **Telescope** - reduces laser beam waist
1. **Rb SAS** - stabilizes the laser frequency using Saturation Absorption Spectroscopy
1. **Double Pass (focal length 50mm)** - modulates laser intensity and frequency
1. **Fiber coupler** - monitor wavelength with wavemeter 

<p align="center">
  <img src="https://github.com/user-attachments/assets/dc8160a5-611e-435b-b4a2-1aa3252fd33f" width="900"/>
</p>

[v2.0 laser_cooling_subsystem](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Designs/laser_cooling_subsystem.py)

[v1.0 laser_cooling_subsystem](https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Subsystem/laser_cooling_subsystem.py)

**Function**
```python

from PyOpticL.layout import Layout
from PyOpticL.utils import Dimension as dim
from PyOpticL.utils import fix_relative_imports

fix_relative_imports()

from doublepass import doublepass
from ecdl.ecdl import ecdl
from scalable_rb_sas.scalable_rb_sas import rb_sas
from singlepass import singlepass

laser_cooling_subsystem = Layout("Laser Cooling Subsystem")

laser_cooling_subsystem.add(ecdl, position=(0, 0, 0), rotation=180)
laser_cooling_subsystem.add(rb_sas, position=(dim(-6, "grid"), dim(-17, "grid"), 0), rotation=90)
laser_cooling_subsystem.add(singlepass, position=(dim(-14, "grid"), dim(-6, "grid"), 0), rotation=90)
laser_cooling_subsystem.add(doublepass, position=(dim(-20, "grid"), dim(-5, "grid"), 0), rotation=90)

if __name__ == "__main__":
    laser_cooling_subsystem.recompute()

```
<p align="center">
  <img src="https://github.com/user-attachments/assets/8b7048bb-2b03-4ea6-8725-5f7bbc925676" width="500"/>
</p>


