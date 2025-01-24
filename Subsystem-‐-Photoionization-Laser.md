The **Photoionization Laser Subsystem** is originally designed for experiments with **88Sr+**. It supports wavelengths of **405 nm** or **461 nm** for **88Sr+** ionization. The system includes several baseplates, such as:

- **Source Box** for simulating a commercial laser, which is close to topica laser box 
- **Periscope**
- **Single Pass** to function as a switch
- **Beam Pickoff**

The system operates as a laser monitored by a wavemeter, with a real-time switch provided by the **Single Pass** component.
![image](https://github.com/user-attachments/assets/31a40cea-9fa8-42eb-a671-a6b3d31e18bd)

**Function**

```python
def PI_subsystem(x=0, y=0, angle=0, thumbscrews=True):
    sourcebox(x=3 + x, y=-6 + y, angle=0 + angle)
    layout.place_element_on_table("Periscope", optomech.periscope, x=5.5 + x, y=6 + y, z=0, angle=layout.cardinal['up'], mirror_args=dict(mount_type=optomech.mirror_mount_k05s1))
    singlepass(x=0 + x, y=8 + y, angle=0 + angle, thumbscrews=thumbscrews)
    Beam_pickoff(x=7.5 + x, y=13 + y, angle=90 + angle, thumbscrews=thumbscrews)