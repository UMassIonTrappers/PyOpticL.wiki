![image](https://github.com/user-attachments/assets/e32fcc74-2284-4642-9b2f-93eaa7f31c96)


# Extended Cavity Diode Laser
Extended Cavity Diode Lasers (ECDL) use feedback from an external diffraction grating to form an external cavity, narrowing and controlling the laser wavelength by adjusting the relative diffraction angle back to the diode. 

ECDL components (with part names we use):
1. Laser diode. (made by TopGaN or Nichia)
1. Collimation lens assembly (C610TMG-A lens f = 4mm, S05TM09 adapter, SM05L05 1/2inch lens tube, LMR05)
1. Diffraction grating (Littrow angle parametrized in code, GH13-36U)
1. PZT for tuning the length of the external cavity (and angle) controlling the wavelength. (PA4HKW)
1. mirror (for parallel output, ME05S-P01)
1. TEC for temperature control (TECH4 with Thorlabs TED200C temperature controller)
1. 3D printed enclosure (check optomech.laser_box for detailed design)
1. Brewster window to create 'air-tight' enclosure (BW2002 window and BW20M window mount)

The Thorlabs **KM100PM** is used to align the diffraction grating feedback and coarse wavelength tuning.
The custom and dynamic 3D printed cover box is required for stable operation. 

Optical Isolator baseplate (with part number):
- Input Mirrors: A pair of mirrors used for alignment of the beam. (BB05-E02)
- Cylindrical Lenses: A pair of cylindrical lenses for proper collimation of the beam. (LJ1821L1-A and LK1085L1-A)
- Optical Isolator: An isolator placed in the output path for optical isolation, preventing back-reflections into the ECDL. (IO-3D-405-PBS)

This design ensures that the laser beam is properly aligned, collimated, and isolated to maintain laser stability.

# Implementation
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

Stability improvement with 'air-tight' cover using Brewster window:
<p align="center">
 <img src="https://github.com/user-attachments/assets/c1b6585e-aa0d-474e-8374-31bba714daea" alt="ECDL air-tight stability" width="90%" />
</p>
