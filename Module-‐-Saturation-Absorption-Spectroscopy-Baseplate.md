<p align="center">
  <img src="https://github.com/user-attachments/assets/027600fa-0a0e-4a70-8e01-04e5190328b3" alt="Rb SAS layout" width="55%" />
  <img src="https://github.com/user-attachments/assets/dbedeab7-eeaf-436b-8296-87225bdaa831" alt="Rb SAS" width="35%" />
</p>

**Saturated absorption spectroscopy (SAS)** is a common technique for locking and stabilizing lasers via atomic transitions.

However, setups vary depending on the wavelength of the laser etc. For instance, SAS at 420nm using Rb often requires heating the cell to increase the signal for locking, while often SAS at 780nm with Rb does not.

SAS library:
 - <a href="#420Rb">420nm Rb SAS with heater</a>
 - <a href="#780Rb">780nm Rb SAS</a>

<div id="420Rb"></div>

## 420nm Rb SAS:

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

To lock we use both Toptica software as well as the open source [Linien Locking Tool](https://content.redpitaya.com/blog/linien-locking-tool) running on a Red Pitaya.

<p align="center">
  <img src="https://github.com/user-attachments/assets/43fca633-3408-452d-a7b8-549ef08fcf6a" alt="420 Rb SAS" width="45%" />
  <img src="https://github.com/user-attachments/assets/85683e17-ceca-4ea5-bbe9-b74c17f2f9ef" alt="420 Rb SAS Real" width="45%" />
</p>

<div id="780Rb"></div>

## 780nm Rb SAS (layout by Jaffe Lab at MSU):

<p align="center">
<img src="https://github.com/user-attachments/assets/8504632f-9028-431c-83f6-9062b6e3ff9b" alt="780 Rb SAS" width="65%" />
</p>

Details of layout:

Instructions for setup:

## **Modular Saturated Absorption Spectroscopy Baseplates compiled at different scales**

These layouts can be recompiled at arbitrary scales by calling different dictionaries for components. For example, this shows the same SAS code being compiled with 1 inch, 1/2 inch and miniature optics etc. 

![image](https://github.com/user-attachments/assets/5340ac9b-0a6f-4758-803f-e5a5f15b18a3)

# Files and Drawings

[420nm_Rb_Saturation_Absorption_Spetroscopy.step](https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Module/3DModel/Saturation_Absorption_Spectroscopy/Saturation_Absorption_Spetroscopy.step)

[420nm_Rb_Saturation_Absorption_Spetroscopy_topview.pdf](https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Module/3DModel/Saturation_Absorption_Spectroscopy/drawing/Saturation_Absorption_Spetroscopy_topview.pdf)

<img src="https://github.com/user-attachments/assets/bdbc0813-8cec-49aa-8661-d742cda1f36b" alt="Rb SAS drawing" width="50%" />


### Vapor cell enclosure for heating

To increase the signal to noise of the Rb spectrum, we heat the vapor cell to over 100C. Insulating the cell make it easier to heat, so we use a 3D printed enclosure to hold the Rb vapor cell made from 'High temperature' SIRAYA Tech Professional UV Resin.

* [rb_cell_holder_base.stl](https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Module/3DModel/Saturation_Absorption_Spectroscopy/rb_cell_holder_base.stl)

* [rb_cell_holder_top.stl](https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Module/3DModel/Saturation_Absorption_Spectroscopy/rb_cell_holder_top.stl)
