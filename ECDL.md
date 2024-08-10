![image](https://github.com/user-attachments/assets/e32fcc74-2284-4642-9b2f-93eaa7f31c96)



\subsection{Extended Cavity Diode Laser}

Homemade extended cavity diode lasers at near-IR wavelengths were an enabling tool for pioneering AMO labs\cite{arnold1998simple} which needed many narrow linewidth lasers for various atomic transitions and operations such as laser cooling and atomic state preparation and/or repumping. Not only were they completely customizable but were often an order of magnitude cheaper than commercial lasers (if commercial options existed at all). Also, the performance of these homemade ECDLs, including specifications such as linewidth and stability were often sufficient for these niche applications, which often do not require broad mode-hop-free scan ranges. However, these designs often require machining of multiple custom components \cite{arnold1998simple, hawthorn2001littrow,cook2012high, dutta2012mode, doret2018simple, chang2023low, schkolnik2019extended, daffurn2021simple, kurbis2020extended}, and are static designs for a single wavelength.
% Most designs were also only tested at near-IR wavelengths, as direct diodes for blue and violet wavelengths that are commercially available is a relatively new technological development.

Here we focus on designing an extremely simple ECDL with only a single custom part, a dynamic 3D printed mount for the diffraction grating. All other parts are off-the-shelf from commercial vendors with no modification or machining at all. The 3D printed grating mount attaches directly to the ubiquitous KM100PM Thorlabs mount without modification. As a test case we demonstrate laser operation in the violet, specifically 421.6 nm which is useful for strontium trapped ions and also neutral rubidium for Rydberg applications. Until relatively recently, second-harmonic generation was required to achieve these wavelengths with sufficient power for various AMO applications like laser cooling.

\subsubsection{Laser Diode}
The laser diode is made by TopGaN and lases directly in the blue without second harmonic generation. It is not AR coated and is mounted in 1/2 inch optics, S05LM56 and LMR05. As shown in Figure \ref{fig:ECDL}, the light is collimated with a C110TMD-A lens (focal length f=6.2mm) mounted within a 1/2 inch lens tube (SM05L05) threaded to the front of the LMR05. The LMR05 is mounted to a KM100PM which is then mounted onto a small aluminum block, which does not require any machining and can be cut to an arbitrary size by hand from 1/4 inch thick aluminum stock with a single drilled and threaded hole to mount the KM100PM. This aluminum block is epoxied to a TEC (TECH4), which is then epoxied onto a slightly larger 1/4 inch thick aluminum block (which also does not require machining). The TEC is controlled with a temperature controller (Thorlabs TED200C). Finally, the bottom plate can be mounted directly to the optical table for thermal sinking and directly match the height of the baseplates. Alternatively, the bottom plate can be placed on a sorbothane sheet for vibration isolation. The full mount is then enclosed in two 3D printed boxes for thermal isolation and stability as well as some acoustic shielding (with additional layers improving the isolation).

\subsubsection{Dynamic grating mount}
The feedback for the extended cavity diode laser is provided by a diffraction grating (GH13-36U) mounted on a parameterized custom 3D printed mount. The Littrow angle of the grating in the mount is set within the code by inputting the wavelength and the diffraction grating pitch, allowing the design to be dynamically reconfigured for arbitrary wavelengths (and AR vs. non-AR diodes etc.). The diffraction grating is paired with a parallel mirror (ME05S-P01) to offset any angles during adjustment and mounted to the front of the KM100PM also holding the laser diode. A PZT element (PA4HKW) is placed behind the grating for precise tuning. While more sophisticated mounts are possible which only tune the angle of the grating through careful placement of the pivot point, they are not readily machined from aluminum. We anticipate the investigation of the stability of sophisticated 3D printed mounts with different materials for these applications to be an interesting direction of future research. However, we have simplified this design to minimize the amount of machining necessary. This mount can be milled from aluminum with a single set angle of milling, and drilling of two holes (with counter sinking). We do note that the 3D printed mount shows remarkable stability.

%size of drilled holes?

\subsubsection{Temperature control}

Laser diodes are never at the exact wavelength required to address a specific atomic transition, and pre-selection of diodes to within a nanometer can easily quadruple their cost. Therefore, it is advantageous to be able to widely tune the laser diode wavelength by more than a nm.
Coarse adjustment of the angle of the diffraction grating can broadly tune the laser diode frequency hundreds of GHz. However, tuning the temperature of the laser diode can tune the frequency multiple THz, especially if the diode can be heated. Tuning via cooling is limited due to risk of condensation but laser diodes can often be heated more than 30 degrees, to above 50C, at the cost of decreased optical power from the increased current threshold for lasing. 

We tested multiple laser diodes and in one case were able to tune a laser diode which had a free running wavelength of 418.9 nm up to 421.6 nm (-4.6 THz) by heating the mount up to 60 C. Even at these high temperatures, the thermal stability of the laser diode was within 100MHz over the course of hours measured by a MOGLabs Fizeau wavemeter and verified with saturated absorption spectroscopy (as detailed below).

%It may be interesting to note to the reader that were not able to obtain a diode within a nanometer of our desired transition. At room temperature the free running diode wavelength is 419 nm, but the rubidium transitions are near 421.6nm. This meant that the temperature of the diode had to be raised to nearly 60C. The design is not necessarily optimized for this thermal load, but nonetheless succeeded in bringing the free running diode mode within 100 GHz of the desired Rb transitions, at which point feedback from the diffraction grating tuned the wavelength to resonance wat 421.6nm (~710.962 THz, CHECK). 

\subsubsection{Optical isolator and cylindrical telescope}
Next two mirrors are used to align the laser through an optical isolator (IO-3D-405-PBS). 
% The footprint of the isolator in PyopticL is dynamic so that larger isolators can easily be accommodated.
The efficiency of the transmission through the optical isolator is limited by the ellipticity of the laser beam, which causes clipping.
Therefore, we implement a cylindrical telescope (LJ1821L1-A and LK1085L1-A) to obtain a circular beam shape. Each lens was mounted in a custom 3D printed mount. Alternatively, anamorphic prism pairs could be custom mounted within a 3D printed mount to set the required relative angle. 



```
from PyOptic import layout, optomech
from datetime import datetime
import numpy as np

name = "ECDL"
date_time = datetime.now().strftime("%m/%d/%Y")
label = name + " " + date_time

wavelength = 422e-6 #wavelength in mm
grating_pitch_d = 1/3600
littrow_angle = np.arcsin(wavelength/(2*grating_pitch_d))*180/np.pi

print(littrow_angle)

base_dx = 6*layout.inch
base_dy = 5*layout.inch
base_dz = layout.inch
gap = layout.inch/8

input_x = 38
input_y = 32

mount_holes=[[2,0],[2,4],[5,0],[4,4]]

def ECDL(x=0, y=0, angle=0, mirror=optomech.mirror_mount_km05):

    baseplate = layout.baseplate(base_dx, base_dy, base_dz, x=x, y=y, angle=angle,
                                 gap=gap, mount_holes=mount_holes, name=name, label=label)

    beam = baseplate.add_beam_path(x=input_x, y=input_y, angle=layout.cardinal['right'])

    baseplate.place_element("Laser_diode_LT230P-B", optomech.km05_50mm_laser,
                            x=input_x, y=input_y, angle=layout.cardinal['right'])

    baseplate.place_element_along_beam("Grating Mount", optomech.grating_mount_on_km05pm, beam,
                                       beam_index=0b1, distance=40, angle=layout.cardinal['right'],
                                       littrow_angle=littrow_angle, mount_args=dict(thumbscrews=True))

    baseplate.place_element_along_beam("Input_Mirror_1", optomech.circular_mirror, beam,
                                       beam_index=0b1, x=5.5*layout.inch, angle=layout.turn['right-up'],
                                       mount_type=mirror, mount_args=dict(thumbscrews=True))
    baseplate.place_element_along_beam("Input_Mirror_2", optomech.circular_mirror, beam,
                                       beam_index=0b1, y=3.5*layout.inch, angle=layout.turn['up-left'],
                                       mount_type=mirror, mount_args=dict(thumbscrews=True))
    
    baseplate.place_element_along_beam("Optical_Isolator", optomech.isolator_405, beam,
                                       beam_index=0b1, distance=45, angle=layout.cardinal['left'])

    baseplate.place_element_along_beam("Fiber Coupler", optomech.fiberport_mount_ks1t, beam,
                                       beam_index=0b1, x=1.25*layout.inch, angle=layout.cardinal['right'])

if __name__ == "__main__":
    ECDL()
    layout.redraw()
```

## Testing  
3D printed version in use  
<img width="900" alt="image" src="https://github.com/user-attachments/assets/9e985c60-2e8f-4944-be1b-108e026c36a4">
