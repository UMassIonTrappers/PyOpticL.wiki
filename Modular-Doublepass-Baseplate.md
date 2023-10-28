<img width="900" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/6677d37d-d2ab-4938-b119-7d9bdd488a76">
<img width="900" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/cd5aac96-fbd4-484b-8022-a81bab238f0e">

```
from PyOptic import layout, optomech
from datetime import datetime

name = "Doublepass"
date_time = datetime.now().strftime("%m/%d/%Y")
label = name + " " +  date_time

base_dx = 10*layout.inch
base_dy = 5*layout.inch
base_dz = layout.inch
gap = layout.inch/8

input_x = 6.5*layout.inch

mount_holes = [(0, 0), (1, 4), (9, 0), (9, 3)]

def doublepass(x=0, y=0, angle=0, mirror=optomech.mirror_mount_km05):

    baseplate = layout.baseplate(base_dx, base_dy, base_dz, gap=gap, mount_holes=mount_holes, name=name, label=label, x=x, y=y, angle=angle) # Full plate

    beam = baseplate.add_beam_path(input_x, gap, layout.cardinal['up'])

    baseplate.place_element("Input_Fiberport", optomech.fiberport_holder, input_x, gap, layout.cardinal['up'])
    baseplate.place_element_along_beam("Input_Mirror_1", mirror, beam, 0b1, layout.turn['up-right'], 18)
    baseplate.place_element_along_beam("Input_Mirror_2", mirror, beam, 0b1, layout.turn['right-up'],  layout.inch)
    baseplate.place_element_along_beam("Half_waveplate", optomech.rotation_stage_rsp05, beam, 0b1, layout.cardinal['up'], 55)
    baseplate.place_element_along_beam("Beam_Splitter", optomech.pbs_on_skate_mount, beam, 0b1, layout.cardinal['right'], 27, invert=True)

    baseplate.place_element_along_beam("AOM", optomech.isomet_1205c_on_km100pm, beam, 0b11, layout.cardinal['right'], 35,  forward_direction=-1, backward_direction=1)
    baseplate.place_element_along_beam("Quarter_waveplate", optomech.rotation_stage_rsp05, beam, 0b110, layout.cardinal['left'], 74)
    lens = baseplate.place_element_along_beam("Lens_f_100mm_AB_coat", optomech.lens_holder_l05g, beam, 0b110, layout.cardinal['left'], 26, lens_args=dict(focal_length=100, part_number='LA1213-AB'))
    baseplate.place_element_along_beam("Iris", optomech.pinhole_ida12, beam, 0b111, layout.cardinal['right'], 7, pre_refs=2, adapter_args=dict(drill_offset=-2))
    baseplate.place_element_relative("Retro_Mirror", mirror, lens, layout.cardinal['right'], -30)

    baseplate.place_element_along_beam("Output_Mirror_1", mirror, beam, 0b11110, layout.turn['right-down'], 30)
    baseplate.place_element_along_beam("Iris", optomech.pinhole_ida12, beam, 0b11110, layout.cardinal['down'], 45)
    baseplate.place_element_along_beam("Output_Mirror_2", mirror, beam, 0b11110, layout.turn['down-left'], 13)
    baseplate.place_element_along_beam("Half_waveplate_Out", optomech.rotation_stage_rsp05, beam, 0b11110, layout.cardinal['left'], 100)
    baseplate.place_element_along_beam("Optional_Fiberport", optomech.fiberport_mount_km05, beam, 0b11110, layout.cardinal['right'], x=40, optional=True)
    baseplate.place_element_along_beam("Output_Fiberport", optomech.fiberport_holder, beam, 0b11110, layout.cardinal['right'], x=gap)

if __name__ == "__main__":
    doublepass()
    layout.redraw()
```
