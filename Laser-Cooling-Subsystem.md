The **Laser Cooling Subsystem** is designed for cooling ions. It employs **Saturation Absorption Spectroscopy (SAS)** to stabilize the laser frequency and uses a **Double Pass** system to modulate the frequency. The main components of this system are:

- **Source Box** to model a commercial the laser, which is close to topica laser box.
- **Periscope** for beam alignment.
- **Telescope** for focusing the laser.
- **Rb SAS** for stabilizing the laser frequency using Saturation Absorption Spectroscopy.
The is also part of our self-designed modules.

- **Double Pass F50** for modulating the laser frequency.
![image](https://github.com/user-attachments/assets/9c5b24f4-8405-4923-9e79-1108acc526e0)

**Function**
```python
def laser_cooling_subsystem(x=0, y=0, angle=0, thumbscrews=True):
    sourcebox(x=20 + x, y=2 + y, angle=0 + angle)
    layout.place_element_on_table("Periscope", optomech.periscope, x=22.5 + x, y=14 + y, z=0, angle=layout.cardinal['up'] + angle, mirror_args=dict(mount_type=optomech.mirror_mount_k05s1))
    telescope(x=24 + x, y=16 + y, angle=90 + angle)
    Rb_SAS(x=10 + x, y=20 + y, thumbscrews=thumbscrews)
    doublepass_f50(x=17 + x, y=26.5 + y, thumbscrews=thumbscrews)