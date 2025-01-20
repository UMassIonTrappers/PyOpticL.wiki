A **Double Pass AOM** (Acousto-Optic Modulator) modular design, referred to as **doublepass** here, is an optical device that utilizes the acousto-optic effect to modulate a laser beam twice. This is achieved by using a retro mirror to send the modulated light back through the AOM for a second modulation. The angle shift introduced by the first pass is canceled, and the modulation frequency range is effectively doubled. This configuration is commonly used in Atomic, Molecular, and Optical (AMO) physics experiments.

The CAD design includes the following components:
- A pair of input mirrors.
- A half-wave plate combined with a polarizing beam splitter for power control.
- A lens placed between the AOM and the retro mirror to control the beam diameter.
- A quarter-wave plate to alter the polarization of the light, allowing it to pass through the AOM.
- An iris to block the zeroth-order light.
- A retro mirror and a pair of output mirrors.
- Fiber ports for both the input and output of the system (optional).
<p align="center">
<img src="https://github.com/user-attachments/assets/da429156-af38-42de-a8d9-111353d788fd" alt="doublepass_f50_real" width="55%" />
</p>

### Key Placement Details
- The lens should be positioned between the AOM and the retro mirror, with its focal length determining the distance.
- The quarter-wave plate should be placed between the retro mirror and the lens to minimize reflections from the lens surface, which could cause unwanted light leakage when the beam needs to be turned off.
- The iris should be carefully positioned to completely block the zeroth-order light, ensuring that only the diffracted light is transmitted.
<p align="center">
  <img src="https://github.com/user-attachments/assets/4db755da-78c1-4075-a13f-e4dd1079dff7" alt="doublepass_f50_real" width="35%" />
  <img src="https://github.com/user-attachments/assets/5d332f5a-defc-4eb4-8ca6-a720dad9cfe6" alt="doublepass_f50_f100" width="55%" />
</p>

