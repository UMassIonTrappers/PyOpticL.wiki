![image](https://github.com/user-attachments/assets/e32fcc74-2284-4642-9b2f-93eaa7f31c96)


## Extended Cavity Diode Laser
An **Extended Cavity Diode Laser** is a type of diode laser in which a laser diode is placed with a reflective optical diffraction grating. The diode itself and the grating form the optical cavity for coherent lasing.

In the FreeCAD design, we modeled the following components:
- The laser diode.
- Collimation lens parts.
- A mirror.
- A grating with a parametrized Littrow angle placement.
- A Peltier device at the bottom for temperature control.

The tuning mechanism in space is ensured by a Thorlabs mount part **KM100PM**. The cover box also plays a critical role in laser stability, based on practical operating experience.

The isolator baseplate is designed to place an **isolator** after the **Extended Cavity Diode Laser (ECDL)**. It is responsible for aligning and reshaping the beam spot.

**Design Features**:
- **Input Mirrors**: A pair of mirrors used for alignment of the beam.
- **Cylindrical Lenses**: A pair of cylindrical lenses for proper collimation of the beam.
- **Optical Isolator**: An isolator placed in the output path for optical isolation, preventing back-reflections into the ECDL.

This design ensures that the laser beam is properly aligned, collimated, and isolated to maintain laser stability.

## Implementation
3D printed version in use  
<p align="center">
  <img src="https://github.com/user-attachments/assets/607cfc06-ca3c-44e0-8c8b-bb8ccd6af363" alt="ECDL with a cover box" width="45%" />
  <img src="https://github.com/user-attachments/assets/05b6e40f-4e1c-49e1-8b16-b2e5b1c689b1" alt="ECDL with a cover box read" width="45%" />
</p>
ECDL isolator baseplate
<p align="center">
  <img src="https://github.com/user-attachments/assets/7a1148ab-49c5-432b-a93e-67ead30a8be2" alt="ECDL isolator plate real" width="45%" />
  <img src="https://github.com/user-attachments/assets/ce8df5a8-6592-4abd-b9a6-fdb6f2b36b08" alt="ECDL isolator plate" width="45%" />
</p>

