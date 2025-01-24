The **Raman Subsystem** is designed for experiments requiring a Raman laser setup. The system includes several key components:

- **ECDL** (External Cavity Diode Laser) for generating the Raman laser.
- **ECDL Isolator Baseplate** for optical isolation.
- **Two Single Passes** for generating the detuned two beams from one laser.
- **Beam Pickoff** for monitoring the frequency of the laser.
![image](https://github.com/user-attachments/assets/9e6107f1-1550-4617-845a-162440e9b035)

**Function**

```python
def Raman_subsystem(x=0, y=0, angle=0, thumbscrews=True):
    # # #422 Raman
    ECDL(x=6.7 + x, y=26 + y, angle=270 + angle)    
    ECDL_isolator_baseplate(x=4 + x, y=20.5 + y, angle=270 + angle)
    singlepass(x=11 + x, y=14 + y, angle=180 + angle, thumbscrews=thumbscrews)
    singlepass(x=10 + x, y=9 + y, angle=180 + angle, thumbscrews=thumbscrews)
    Beam_pickoff(x=2.5 + x, y=3.5 + y, angle=-90 + angle, thumbscrews=thumbscrews)