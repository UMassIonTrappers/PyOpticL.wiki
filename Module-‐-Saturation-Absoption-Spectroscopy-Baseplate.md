<p align="center">
<img src="https://github.com/user-attachments/assets/027600fa-0a0e-4a70-8e01-04e5190328b3" alt="Rb SAS Real" width="75%" />
</p>

**Saturated absorption spectroscopy (SAS)** is a common technique for locking and stabilizing lasers via atomic transitions.

The entire SAS setup is built using PyOpticL in a 1/2 mounted optics standard. The layout includes the following components:

- **Input Alignment**:
  - Two optional input mirrors for downstream alignment.
  - A half-wave plate to branch off power via a polarizing beam splitter (PBS).

- **Probe Beam**:
  - A beam sampler reflects a small fraction of the light to transmit through the **Rb cell** as the 'probe' beam.
  - A half-wave plate rotates the vertical polarization to horizontal, allowing the probe beam to pass through the PBS and be detected by the photodiode.

- **Pump Beam**:
  - The majority of the light transmits through the beam sampler becoming the 'pump' beam.
  - The vertically polarized pump beam then reflects off the PBS, counter propagating the pump beam.

- **Optional Features**:
  - The pump power can be reused by fiber coupling to a wavemeter.

<p align="center">
  <img src="https://github.com/user-attachments/assets/43fca633-3408-452d-a7b8-549ef08fcf6a" alt="Rb SAS" width="45%" />
  <img src="https://github.com/user-attachments/assets/85683e17-ceca-4ea5-bbe9-b74c17f2f9ef" alt="Rb SAS Real" width="45%" />
</p>

**Modular Saturated Absorption Spectroscopy Baseplates compiled at different scales**
![image](https://github.com/user-attachments/assets/5340ac9b-0a6f-4758-803f-e5a5f15b18a3)

# Files and Drawings

[Saturation_Absorption_Spetroscopy.step](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Design/Module/3DModel/Saturation_Absorption_Spectroscopy/Saturation_Absorption_Spetroscopy.step)

[Saturation_Absorption_Spetroscopy_topview.pdf](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Design/Module/3DModel/Saturation_Absorption_Spectroscopy/drawing/Saturation_Absorption_Spetroscopy_topview.pdf)

<img src="https://github.com/user-attachments/assets/bdbc0813-8cec-49aa-8661-d742cda1f36b" alt="Rb SAS drawing" width="50%" />


### Vapor cell enclosure for heating

To increase the signal to noise of the Rb spectrum, we heat the vapor cell to over 100C. Insulating the cell make it easier to heat, so we use a 3D printed enclosure to hold the Rb vapor cell made from 'High temperature' SIRAYA Tech Professional UV Resin.

* [rb_cell_holder_base.stl](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Design/Module/3DModel/Saturation_Absorption_Spectroscopy/rb_cell_holder_base.stl)

* [rb_cell_holder_top.stl](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Design/Module/3DModel/Saturation_Absorption_Spectroscopy/rb_cell_holder_top.stl)
