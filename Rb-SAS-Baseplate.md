<img width="900" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/76993396/0e27c6fc-ece2-4bf0-b7b0-84776b9fd8c1">
<img width="900" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/76993396/ffd96be9-1727-477e-8255-c3d994a81d3a">



## Saturated Absorption Spectroscopy

To demonstrate stable single mode operation of the ECDL we use it to observe saturated absorption spectroscopy (SAS). SAS is commonly used to lock and stablize lasers using an atomic transition. We note that _many_ other examples of small SAS setups exist\cite{knappe2007microfabricated, kurbis2020extended, madkhaly2021performance, christ2024additive} and are commercially available \cite{sas_thorlabs,sas_vescent}.

Here we create the entire saturated absorption spectroscopy (SAS) layout using PyOpticL, and build the 1/2 mounted optics plate. 
Similar to other baseplates, two optional input mirrors allow downstream alignment and a half waveplate allows power to be branched off with a polarizing beam splitter. A beam sampler then reflects a small amount of light to traverse the Rb cell as a 'probe' beam. A half waveplate rotates the vertical polarization to horizontal so it can transmit through the final PBS and be detected by the photodiode. The rest of the optical power transmits the beam sampler as the 'pump' beam, with two mirrors for alignment and a PBS to allow counter propagation. The pump beam saturates the excitation of the vapor atoms at zero velocity relative to the pump for Doppler free spectroscopy. The pump power can optionally be reused by fiber coupling to a wavemeter.

The frequency was tuned by applying a high voltage (up to 150V) to the PZT and enabled mode hop free tuning over 1 GHz. Synchronous ramping with the current controller could allow broader mode hop free tuning\cite{dutta2012mode}. This allowed the laser to be tuned to the resonance of rubidium and enabled capture of Doppler free peaks. 

```
from PyOptic import layout, optomech
from datetime import datetime

name = "Rb SAS"
date_time = datetime.now().strftime("%m/%d/%Y")
label = name + " " +  date_time

base_dx = 14*layout.inch
base_dy = 4*layout.inch
base_dz = layout.inch
gap = layout.inch/8

mount_holes = [(0,0), (6, 0), (1, 3), (7, 1), (13, 0), (13, 3)]

def Rb_SAS(x=0, y=0, angle=0, mirror=optomech.mirror_mount_km05, x_split=0, thumbscrews=False):

    baseplate = layout.baseplate(base_dx, base_dy, base_dz, x=x, y=y, angle=angle,
                                 gap=gap, name=name, label=label, mount_holes=mount_holes, x_split=x_split)

    beam = baseplate.add_beam_path(x=base_dx-2.5*layout.inch, y=0, angle=90)

    baseplate.place_element_along_beam("input_mirror_1", mirror, beam,
                                       beam_index=0b1, distance=1.25*layout.inch, angle=layout.turn['up-right'],
                                       thumbscrews=thumbscrews) 
    baseplate.place_element_along_beam("input_mirror_2", mirror, beam,
                                       beam_index=0b1, distance=1*layout.inch, angle=layout.turn['right-up'],
                                       thumbscrews=thumbscrews) 

    baseplate.place_element_along_beam("Half_waveplate_1", optomech.rotation_stage_rsp05, beam,
                                       beam_index=0b1, distance=1*layout.inch, angle=layout.cardinal['up'])
    baseplate.place_element_along_beam("Beam_Splitter_1", optomech.pbs_on_skate_mount, beam,
                                       beam_index=0b1, distance=0.75*layout.inch, angle=layout.cardinal['up'])

    baseplate.place_element_along_beam("probe_mirror_1", mirror, beam,
                                       beam_index=0b11, distance=3*layout.inch, angle=layout.turn['left-down'],
                                       thumbscrews=thumbscrews) 
    baseplate.place_element_along_beam("probe_mirror_2", mirror, beam,
                                       beam_index=0b11, distance=2*layout.inch, angle=layout.turn['down-left'],
                                       thumbscrews=thumbscrews) 
    baseplate.place_element_along_beam("Half_waveplate_probe", optomech.rotation_stage_rsp05, beam,
                                       beam_index=0b11, distance=1*layout.inch, angle=layout.cardinal['left'])

    baseplate.place_element_along_beam("splitter", optomech.splitter_mount_b05g, beam,
                                       beam_index=0b11, distance=1*layout.inch, angle=layout.turn['left-up'])

    baseplate.place_element_along_beam("probe_mirror_3", mirror, beam,
                                       beam_index=0b111, distance=1.5*layout.inch, angle=layout.turn['up-left'],
                                       thumbscrews=thumbscrews)    

    baseplate.place_element_along_beam("Rb_gas_cell", optomech.rb_cell, beam,
                                       beam_index=0b111, distance=2.75*layout.inch, angle=layout.cardinal['right'])

    baseplate.place_element_along_beam("Beam_Splitter_2", optomech.pbs_on_skate_mount, beam,
                                       beam_index=0b111, distance=2.75*layout.inch, angle=layout.cardinal['left'],
                                       invert=False)

    baseplate.place_element_along_beam("Photodetector", optomech.photodetector_pda10a2, beam,
                                       beam_index=0b1110, distance=1*layout.inch, angle=layout.cardinal['right'])


    baseplate.place_element_along_beam("Half_waveplate_pump", optomech.rotation_stage_rsp05, beam,
                                       beam_index=0b110, distance=2.75*layout.inch, angle=layout.cardinal['left'],
                                       invert=True)
    
    baseplate.place_element_along_beam("pump_mirror_1", mirror, beam,
                                       beam_index=0b110, distance=2.75*layout.inch, angle=layout.turn['left-up'],
                                       thumbscrews=thumbscrews) 

if __name__ == "__main__":
    Rb_SAS()
    layout.redraw()
```