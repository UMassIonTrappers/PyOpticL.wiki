**Laser Cooling and Detection Subsystem**
1. **ECDL** - Extended Cavity Diode laser
1. **Isolator** - Optical isolator and cylindrical lens pair
1. **Telescope** - reduces laser beam waist
1. **Rb SAS** - stabilizes the laser frequency using Saturation Absorption Spectroscopy
1. **Double Pass (focal length 50mm)** - modulates laser intensity and frequency
1. **Fiber coupler** - monitor wavelength with wavemeter 

![image](https://github.com/user-attachments/assets/9c5b24f4-8405-4923-9e79-1108acc526e0)

**Function**
```python
def laser_cooling_subsystem(x=0, y=0, angle=0, thumbscrews=True):
    sourcebox(x=20 + x, y=2 + y, angle=0 + angle)
    layout.place_element_on_table("Periscope", optomech.periscope, x=22.5 + x, y=14 + y, z=0, angle=layout.cardinal['up'] + angle, mirror_args=dict(mount_type=optomech.mirror_mount_k05s1))
    telescope(x=24 + x, y=16 + y, angle=90 + angle)
    Rb_SAS(x=10 + x, y=20 + y, thumbscrews=thumbscrews)
    doublepass_f50(x=17 + x, y=26.5 + y, thumbscrews=thumbscrews)