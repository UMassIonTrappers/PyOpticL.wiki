## Laser Cooling and Detection Subsystem:
1. **ECDL** - Extended Cavity Diode laser
1. **Isolator** - Optical isolator and cylindrical lens pair
1. **Telescope** - reduces laser beam waist
1. **Rb SAS** - stabilizes the laser frequency using Saturation Absorption Spectroscopy
1. **Double Pass (focal length 50mm)** - modulates laser intensity and frequency
1. **Fiber coupler** - monitor wavelength with wavemeter 

![image](https://github.com/user-attachments/assets/9c5b24f4-8405-4923-9e79-1108acc526e0)

**Function**
```python
def laser_cooling_subsystem(x=0, y=0, angle=0, thumbscrews=True, littrow_angle = littrow_angle):
    ECDL(x=21.3 + x,y=4 + y, angle=90+angle, littrow_angle = littrow_angle)
    ECDL_isolator_baseplate(x=24 + x, y= 9 + y, angle=layout.cardinal['up']+angle)
    telescope(x=24 + x, y=16 + y, angle=90+angle)
    Rb_SAS(x=10 + x, y=20 + y, thumbscrews=thumbscrews)
    doublepass_f50(x=17 + x, y=26.5 + y, thumbscrews=thumbscrews)