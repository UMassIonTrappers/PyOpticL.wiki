<img width="900" alt="image" src="https://github.com/user-attachments/assets/21d5597b-a178-4575-a8d2-4c757ae87080">
<img width="900" alt="image" src="https://github.com/user-attachments/assets/2dbed2ff-03ed-4fd2-b572-4514e0f3aea5">


Double-pass AOM configurations are a common method for precise frequency and amplitude control over hundreds of MHz and are used in innumerable AMO experiments. Two optional input mirrors allow realignment of the input beam and a half waveplate allows precise control of how much power is sent into the baseplate from the PBS and how much transmits to subsequent base plates. Two input mirrors after the PBS, enable independent alignment into the AOM (Isomet). Unlike a single pass AOM configuration, a lens is placed a focal length away from the AOM so all diffracted beams are parallel to the input beam. Upon retro-reflection by a mirror, a 2nd 'pass' through the AOM then exactly cancels out the diffraction angle of the 1st pass so that the output laser beam counter-propagates with the original input beam, independent of the frequency sent to the AOM. This output beam now has precisely twice the frequency added from each pass through the AOM. The lens in the retro-reflection path also focuses the laser beamwaists, so the retro-reflection mirror must be placed a focal length away from the lens to ensure the output beam is collimated. 

To prevent undiffracted light from getting into the output beam, an iris blocks the zeroth order beam (and unwanted diffraction orders) just before the retro-reflection mirror, near where the beams focus but leaving space for a power meter probe.
For our application, the rubidium transition we're locking to is 440 MHz red detuned from the strontium ion transition, so the angle of the AOM and the iris are aligned to transmit the `+1' diffraction order (diffracted _away _from the RF input port). The design can also be reconfigured for the `-1' order by sliding the iris toward the AOM RF input port and optimizing the AOM angle. 
To enable spatial separation of the counter-propagating output beam, a quarter waveplate is inserted into the retro-reflection path to rotate the input vertical polarization to horizontal so that the output beam transmits the initial PBS. Last, two mirrors are used to couple light into the fiberport to send the trapped ion.

Code:

```
from PyOpticL import layout, optomech
from datetime import datetime

name = "Doublepass"
date_time = datetime.now().strftime("%m/%d/%Y")
label = name + " " +  date_time

base_dx = 12 * layout.inch
base_dy = 6 * layout.inch 
base_dz = layout.inch
gap = layout.inch/10
out_mirror_angle = 17
middle_mirror_angle = 45
in_mirror_angle = 70
input_x = 2.5 * layout.inch

mount_holes = [(3,5), (10,0) , (8, 3)]

extra_mount_holes = [(2,1),(0, 5),(4, 2),(9,4)]

def doublepass(x=0, y=0, angle=0, mirror=optomech.mirror_mount_k05s1, x_split=True, thumbscrews=True):

    baseplate = layout.baseplate(base_dx, base_dy, base_dz, x=x, y=y, angle=angle,
                                 gap=gap, mount_holes=mount_holes+extra_mount_holes,
                                 name=name, label=label, x_splits=[7.9*layout.inch]*x_split) #,9*layout.inch

    beam = baseplate.add_beam_path(input_x, base_dy-gap - 0.2* layout.inch  , layout.cardinal['down'])

    baseplate.place_element("Input Fiberport", optomech.fiberport_mount_hca3,
                            x=input_x, y=base_dy - gap, angle=layout.cardinal['down'])
    baseplate.place_element("Input Fiberport_additional", optomech.fiberport_mount_hca3,
                            x=input_x + 2*layout.inch, y=base_dy - gap, angle=layout.cardinal['down'])
    baseplate.place_element_along_beam("Input Mirror 1", optomech.circular_mirror, beam,
                                       beam_index=0b1, distance=0.4 * layout.inch + 20 - 1 , angle=layout.turn['left-up'], #optional = True,
                                       mount_type=mirror, mount_args=dict(thumbscrews=thumbscrews))
    
    baseplate.place_element_along_beam("Input Mirror 2", optomech.circular_mirror, beam,
                                       beam_index=0b1, distance=2 * layout.inch , angle=layout.turn['up-left'],
                                       mount_type=mirror, mount_args=dict(thumbscrews=thumbscrews))
    
    
    baseplate.place_element_along_beam("Half waveplate", optomech.waveplate, beam,
                                       beam_index=0b1, distance=1.3 * layout.inch - 10 - 3, angle=layout.cardinal['down'],
                                       mount_type=optomech.rotation_stage_rsp05)
    
    beam_splitter = baseplate.place_element_along_beam("Beam Splitter", optomech.cube_splitter, beam,
                                       beam_index=0b1, distance=19 - 1, angle=layout.cardinal['up'],
                                       mount_type=optomech.skate_mount, invert =  True)
    baseplate.place_element_along_beam("Middle Mirror 1", optomech.circular_mirror, beam,
                                    beam_index=0b11, distance=3.5 * layout.inch+2, angle = - middle_mirror_angle, #layout.turn['left-down'],
                                    mount_type=mirror, mount_args=dict(thumbscrews=thumbscrews))

    baseplate.place_element_along_beam("Middle Mirror 2", optomech.circular_mirror, beam,
                                       beam_index=0b11, distance=27 + 0.5 * layout.inch + 5 - 3, angle= 90 - middle_mirror_angle ,# layout.turn['down-right'],
                                       mount_type=mirror, mount_args=dict(thumbscrews=thumbscrews))
    

    baseplate.place_element_along_beam("AOM", optomech.isomet_1205c_on_km100pm, beam,
                                       beam_index=0b11, distance=58, angle=layout.cardinal['right'],
                                       forward_direction=0, backward_direction=0)
    
    baseplate.place_element_along_beam("Quarter waveplate", optomech.waveplate, beam,
                                       beam_index=0b110, distance=65, angle=layout.cardinal['left'],
                                       mount_type=optomech.rotation_stage_rsp05)
    
    lens = baseplate.place_element_along_beam("Lens f100mm AB coat", optomech.circular_lens, beam,
                                              beam_index=0b110, distance=35, angle=layout.cardinal['left'],
                                              focal_length=100, part_number='LA1213-AB', mount_type=optomech.lens_holder_l05g)
    
    pinhole = baseplate.place_element_relative("pinhole", optomech.pinhole_self_design, lens, x_off=-20 , angle=0)
    pinhole = baseplate.place_element_relative("pinhole", optomech.pinhole_self_design, pinhole, x_off=60 , angle=0)

    baseplate.place_element_along_beam("Iris_1", optomech.pinhole_ida12, beam,
                                   beam_index=0b111, distance=75, angle=layout.cardinal['left'],
                                   pre_refs=2, adapter_args=dict(drill_offset=-2))
    baseplate.place_element_along_beam("Retro Mirror", optomech.circular_mirror, beam,
                                   beam_index=0b111, distance=25, angle=layout.cardinal['left'],
                                   mount_type=mirror, mount_args=dict(thumbscrews=thumbscrews))
    

    baseplate.place_element_relative("Iris_2", optomech.pinhole_ida12, beam_splitter,
                                    x_off = 55, angle=layout.cardinal['left'])

    out_mirror_angle_zigzag = 15
    out_mirrir_1 = baseplate.place_element_along_beam("Output Mirror 1", optomech.circular_mirror, beam,
                                    beam_index=0b11110, distance= 160, angle = 180 - out_mirror_angle, optional = False,#layout.turn['right-up'],
                                    mount_type=mirror, mount_args=dict(thumbscrews=thumbscrews))
    out_mirrir_2 = baseplate.place_element_along_beam("Output Mirror 2", optomech.circular_mirror, beam,
                                    beam_index=0b11110, distance=(1.5 * layout.inch + 60)/2 + 20.5 + 15 + 5 + 10, angle=360 - out_mirror_angle,  #layout.turn['up-right'],
                                    mount_type=optomech.mirror_mount_k05s1, mount_args=dict(thumbscrews=thumbscrews))
    baseplate.place_element_along_beam("Output Fiberport", optomech.fiberport_mount_hca3, beam,
                                      beam_index=0b11110, x=base_dx - gap, angle=layout.cardinal['left'])

if __name__ == "__main__":
    doublepass()
    layout.redraw()
```
## Testing  

3D printed doublepass baseplate in use within optical setup
<img width="900" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/bcec73b6-b197-4c15-ab84-5962ccb32dcf">
