<p align="center">
<img src="https://github.com/user-attachments/assets/027600fa-0a0e-4a70-8e01-04e5190328b3" alt="Rb SAS Real" width="75%" />

</p>

**Rb SAS**
To demonstrate stable single-mode operation of the **ECDL**, we use it for **saturated absorption spectroscopy (SAS)**, a common technique for locking and stabilizing lasers via atomic transitions.

The entire SAS setup is built using PyOpticL in a 1/2 mounted optics standard. The layout includes the following components:

- **Input Alignment**:
  - Two optional input mirrors for downstream alignment.
  - A half-wave plate to branch off power via a polarizing beam splitter (PBS).

- **Probe Beam**:
  - A beam sampler reflects a portion of the light to traverse the **Rb cell** as the 'probe' beam.
  - A half-wave plate rotates the vertical polarization to horizontal, allowing the probe beam to pass through the PBS and be detected by the photodiode.

- **Pump Beam**:
  - The rest of the light passes through the beam sampler as the 'pump' beam, with two mirrors for alignment.
  - A PBS allows counter propagation of the pump beam.
  - The pump beam excites vapor atoms at zero velocity, enabling Doppler-free spectroscopy.

- **Optional Features**:
  - The pump power can be reused by fiber coupling to a wavemeter.

**Frequency Tuning**:
  - A high voltage (up to 150V) is applied to the **PZT** for mode-hop free tuning over 1 GHz.
  - Synchronous ramping with the current controller can allow broader mode-hop free tuning.
  - This setup enables tuning to the resonance of rubidium, capturing Doppler-free peaks.
<p align="center">
  <img src="https://github.com/user-attachments/assets/43fca633-3408-452d-a7b8-549ef08fcf6a" alt="Rb SAS" width="45%" />
  <img src="https://github.com/user-attachments/assets/85683e17-ceca-4ea5-bbe9-b74c17f2f9ef" alt="Rb SAS Real" width="45%" />
</p>

**Modular Saturated Absorption Spectroscopy Baseplates compiled at different scales**
![image](https://github.com/user-attachments/assets/5340ac9b-0a6f-4758-803f-e5a5f15b18a3)

