## Photoionization Laser Subsystem:
1. **Laser** ECDL
1. **Periscope** (to lower laser to height of baseplates)
1. **Single Pass** for very fast switching and frequency control
1. **Beam Pickoff** to monitor wavelength

The photoionization laser system can be very simple  as the requirements for photoionization lasers are quite low. 
AOM modulation is not required if isotope specific photoionization is not needed or if another means of shuttering the laser light (including manual shuttering with index cards) is sufficient, assuming that the ion trap lifetime is many hours. 
For a <sup>88</sup>Sr<sup>+</sup> trapped ion apparatus two subsystems are required for photoionization, one at 405 nm and one at 461 nm.
At UMass Amherst an automatic shutter is used that is just a small motor controlled by TTL.

![image](https://github.com/user-attachments/assets/31a40cea-9fa8-42eb-a671-a6b3d31e18bd)

**Function**

```python
def PI_subsystem(x=0, y=0, angle=0, thumbscrews=True):
    sourcebox(x=3 + x, y=-6 + y, angle=0 + angle)
    layout.place_element_on_table("Periscope", optomech.periscope, x=5.5 + x, y=6 + y, z=0, angle=layout.cardinal['up'], mirror_args=dict(mount_type=optomech.mirror_mount_k05s1))
    singlepass(x=0 + x, y=8 + y, angle=0 + angle, thumbscrews=thumbscrews)
    Beam_pickoff(x=7.5 + x, y=13 + y, angle=90 + angle, thumbscrews=thumbscrews)