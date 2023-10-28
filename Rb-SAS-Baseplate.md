
<img width="900" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/a6e961d7-f0a2-4776-be7e-f3fcfd5483c0">
<img width="900" alt="image" src="https://github.com/UMassIonTrappers/PyOptic/assets/103533593/4ee6b364-c2b7-42e8-9ba5-2a4262be6460">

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

mount_holes = [(1,0), (0, 3), (6, 3), (7, 0), (13, 0), (13, 3)]

def Rb_SAS(x=0, y=0, angle=0, mirror=optomech.mirror_mount_km05):

    baseplate = layout.baseplate(base_dx, base_dy, base_dz, gap=gap, name=name, label=label, mount_holes=mount_holes, x_split=base_dx/2, x=x, y=y, angle=angle)

    beam = baseplate.add_beam_path(base_dx-2.5*layout.inch, 0, 90)

    baseplate.place_element_along_beam("input_mirror_1", mirror, beam, 0b1, layout.turn['up-right'], 1.25 * layout.inch)
    baseplate.place_element_along_beam("input_mirror_2", mirror, beam, 0b1, layout.turn['right-up'], 1 * layout.inch)

    baseplate.place_element_along_beam("Half_waveplate_1", optomech.rotation_stage_rsp05, beam, 0b1, layout.cardinal['up'], 1 * layout.inch)
    baseplate.place_element_along_beam("Beam_Splitter_1", optomech.pbs_on_skate_mount, beam, 0b1, layout.cardinal['up'], 0.75 * layout.inch)

    baseplate.place_element_along_beam("probe_mirror_1", mirror, beam, 0b11, layout.turn['left-down'], 3 * layout.inch)
    baseplate.place_element_along_beam("probe_mirror_2", mirror, beam, 0b11, layout.turn['down-left'], 1.5 * layout.inch)
    baseplate.place_element_along_beam("Half_waveplate_probe", optomech.rotation_stage_rsp05, beam, 0b11, layout.cardinal['left'], 1 * layout.inch)

    baseplate.place_element_along_beam("splitter", optomech.splitter_mount_b05g, beam, 0b11, layout.turn['left-up'], 1 * layout.inch)

    baseplate.place_element_along_beam("Rb_gas_cell", optomech.rb_cell, beam, 0b110, layout.cardinal['left'], 2.75 * layout.inch)

    baseplate.place_element_along_beam("Beam_Splitter_2", optomech.pbs_on_skate_mount, beam, 0b110, layout.cardinal['left'], 2.75 * layout.inch, invert=True)

    baseplate.place_element_along_beam("Photodetector", optomech.photodetector_pda10a2, beam, 0b1100, layout.cardinal['right'], 0.75 * layout.inch)

    baseplate.place_element_along_beam("pump_mirror_1", mirror, beam, 0b111, layout.turn['up-left'], 1.5 * layout.inch)
    baseplate.place_element_along_beam("Half_waveplate_pump", optomech.rotation_stage_rsp05, beam, 0b111, layout.cardinal['left'], 2.5 * layout.inch, invert=True)
    baseplate.place_element_along_beam("pump_mirror_2", mirror, beam, 0b111, layout.turn['left-down'], 3 * layout.inch)

if __name__ == "__main__":
    Rb_SAS()
    layout.redraw()
```