**Modular Double Pass AOM** (Acousto-Optic Modulator), (aka **doublepass**), uses an acousto-optical modulator to diffract a laser beam twice. This is achieved by using a retroreflection mirror to send the modulated light back through the AOM for a second modulation. The angle shift introduced by the first pass is canceled, and the modulation frequency range is effectively doubled. This configuration is commonly used in Atomic, Molecular, and Optical (AMO) physics experiments.

The CAD design includes the following components:
1. Pair of input mirrors.
1. Half-wave plate (to control power to plate)
1. Polarizing Beam Splitter (PBS) cube 
1. Acousto-Optical Modulator with metal adapter to dissipate heat
1. Lens (focal length from AOM)
1. Quarter-wave plate to rotate the polarization of the light 1/4 once on each pass, allowing it to pass through the PBS.
1. Iris to block zeroth-order light
1. Retro-reflection mirror (focal length from lens, 2 focal lengths from AOM)
1. Pair of output mirrors
1. Fiber port output to system.

<p align="center">
<img src="https://github.com/user-attachments/assets/da429156-af38-42de-a8d9-111353d788fd" alt="doublepass_f50_real" width="55%" />
</p>

# Key Placement Details
- The lens should be positioned between the AOM and the retro mirror, a focal length from each.
- The quarter-wave plate should be placed between the retro mirror and the lens to minimize reflections from the lens surface, which could cause unwanted light leakage when the beam needs to be turned off.
- The iris should be carefully positioned to completely block the zeroth-order light, ensuring that only diffracted light is transmitted.
- The AOM must be mounted on a metal adapter to ensure proper heat dissipation. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/757cac1f-a153-4f19-8167-e627c591e1ea" alt="doublepass_f50_real" width="45%" />
  <img src="https://github.com/user-attachments/assets/5d332f5a-defc-4eb4-8ca6-a720dad9cfe6" alt="doublepass_f50_f100" width="45%" />
</p>



# Files and Drawings
[modular_doublepass.py](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Design/Module/modular_doublepass.py)


## 50mm focal length
* [Doublepass_f50_topview.pdf](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Design/Module/3DModel/Doublepass_Baseplate/drawing_f50/Doublepass_f50_topview.pdf)

* [Doublepass_f50.stl](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Design/Module/3DModel/Doublepass_Baseplate/Doublepass_f50.stl)

* [Doublepass_f50.step](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Design/Module/3DModel/Doublepass_Baseplate/Doublepass_f50.step)

<img src="https://github.com/user-attachments/assets/1675a950-a1d9-447c-986e-cadd65448385" alt="doublepass_f50_drawing" width="50%" />

## 100mm focal length
* [Doublepass_f100_topview.pdf](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Design/Module/3DModel/Doublepass_Baseplate/drawing_f100/Doublepass_f100_topview.pdf)

* [Doublepass_f100.stl](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Design/Module/3DModel/Doublepass_Baseplate/Doublepass_f100.stl)

* [Doublepass_f100.step](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Design/Module/3DModel/Doublepass_Baseplate/Doublepass_f100.step)

<img src="https://github.com/user-attachments/assets/000ca010-1938-455d-a431-3024eef88f75" alt="doublepass_f100_drawing" width="50%" />


