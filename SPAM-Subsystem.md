The **SPAM Subsystem** is designed for **state preparation and measurement** (SPAM) of **Zeeman qubits**. This setup is used for precise prepare and measure the zeemann qubit states. 

In **88Sr**, the system utilizes a **674 nm laser** and includes several optical components, such as:

- **ECDL Isolator Baseplate** for optical isolation.
- **Two Double Pass F50s** for laser frequency modulation and laser frequency stabilization 
- **Beam Pickoff** for monitoring the laser frequency.

![image](https://github.com/user-attachments/assets/39db2a59-d932-48b7-b68c-3c60af851a70)
**Function**

```python
def subsystem_674(x=0, y=0, angle=0, mirror=optomech.mirror_mount_km05, x_split=False, thumbscrews=True):
    
    layout.place_element_on_table("test", optomech.laser_mount_km100pm, 6.7 + x, 32 + y, 270 + angle, z=0)
    ECDL_isolator_baseplate(x=4 + x, y=26.5 + y, angle=270 + angle)
    doublepass_f50(x=12 + x, y=20 + y, angle=180 + angle, thumbscrews=True)
    doublepass_f50(x=11 + x, y=14 + y, angle=180 + angle, thumbscrews=True)
    Beam_pickoff(x=2.5 + x, y=8.5 + y, angle=-90 + angle, thumbscrews=True)