## SCALABLE OPTICAL DESIGN
Script-based optical design enables new paradigms of scalable optical layout through inheritance of the scalable nature of code. To showcase this, we used PyOpticL to roughly recreate the layout from an optical interferometry experiment ([https://arxiv.org/abs/2012.01625](https://arxiv.org/abs/2012.01625)) designed to demonstrate quantum supremacy through Boson Sampling. The experiment used custom vertical arrays ( 6 × 6 ) of optical elements and input layouts of sets of 50 optical elements. We hope that this example inspires more creative applications of PyOpticL with sophisticated 3D routing between
modular baseplates.


```python
for i in range(6):
    row = []
    for j in range(6):
        row.append(
            origin.place(
                Beam(
                    f"beam{i}{j}",
                    position=(
                        (-i * np.sqrt(2) * INCH),
                        (i * np.sqrt(2) * INCH),
                        (j * 2 * INCH),
                    ),
                    direction=(-1, -1, 0),
                )
            )
        )
    beams.append(row)
```


3D layouts from PyOpticL (rendered in Blender):

![redstone_prelim_render](https://github.com/user-attachments/assets/979d482c-05e8-4e63-ae86-492a952fd7cc)

Full ['redstone'](https://minecraft.fandom.com/wiki/Tutorials/Redstone_computers) quantum computer layout made in PyOpticL (rendered in Blender):

![image](https://github.com/user-attachments/assets/d044d69e-76b9-4974-b5bb-9df68bdedbdc)


```python

for i in range(len(beams)):
    for j in range(len(beams[i])):
        if i == j == 0:
            corner = beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"corner_ref", radius=0 * INCH, thickness=0
                ),
                distance=0 * INCH,
                normal=(-1, -1, 0),
            )
            plate1 = corner.place(
                Baseplate(
                    "plate1",
                    ( -0.5 * INCH, INCH, -1.5 * INCH),
                    (180, 0, 0),
                    INCH,
                    12 * INCH,
                    13 * INCH,
                )
            )
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"input{i}{j}",
                    thickness=25,
                    radius=.25*INCH,
                    mount_class=optomech.Km05ForRedstone,
                    drills=plate1,
                ),
                distance=0,
                normal=(-1, -1, 0),
            )
        else:
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"input{i}{j}",
                    thickness=25,
                    radius=.25*INCH,
                    mount_class=optomech.Km05ForRedstone,
                    drills=plate1,
                ),
                distance=0,
                normal=(-1, -1, 0),
            )
```


# Full Source Code:

```

import numpy as np

from PyOpticL import layout
from PyOpticL.laser import Beam
from PyOpticL.layout import Baseplate, Origin, optomech

INCH = 25.4


def right_source(name, position=(0, 0, 0), rotation=(0, 0, 0)):
    origin = Origin(name, position, rotation)

    beams = []

    for i in range(13):
        beam = origin.place(
            Beam(f"beam_{i}", (i * np.sqrt(2) * INCH, 0, i * 5), (1, 1, 0))
        )
        beams.append(beam)

    for i in range(len(beams)):
        temp = beams[i].placeAlong(
            optomech.CircularTransmission(
                f"dioder{i}",
                radius=0.25 * INCH,
                thickness=20,
                mount_class=optomech.Km05ForRedstone,
            ),
            0,
            normal=(1, 1, 0),
        )
        if i != 0:
            temp.place(
                Baseplate("pole", (-37.5, -15, -14.7 - i * 5), (0, 0, 0), 30, 30, i * 5)
            )

    for i in range(len(beams)):
        temp = beams[i].placeAlong(
            optomech.CircularMirror(
                f"mirrorr{i}",
                radius=0.25 * INCH,
                thickness=6,
                mount_class=optomech.Km05ForRedstone,
            ),
            (13 - i) * 2 * INCH + 4 * INCH,
            normal=(-1, 0, 0),
        )
        if i != 0:
            temp.place(
                Baseplate("pole", (-37.5+14, -15, -14.7 - i * 5), (0, 0, 0), 30, 30, i * 5)
            )

    for i in range(len(beams)):
        beams[i].placeAlong(
            optomech.CircularMirror(f"mirrorr1{i}", radius=0.75, thickness=0.5),
            i * INCH + 2 * INCH - 2 * (13 - i),
            normal=(1, 0, 0),
        )

    for i in range(len(beams)):
        beams[i].placeAlong(
            optomech.CircularStopper(f"temp{i}", radius=0, thickness=1),
            i * INCH + 28 * INCH,
            normal=(1, 0, 0),
        )
    # beams[0].placeAlong(optomech.CircularStopper("stopper", radius=13*INCH, thickness=1), 5 * INCH,
    #                     (0, -1, 0)
    #                     )

    return origin


def left_source(name, position=(0, 0, 0), rotation=(0, 0, 0), stopper=False):
    origin = Origin(name, position, rotation)

    beams = []
    for i in range(13):
        beam = origin.place(
            Beam(f"beam_{i}", (0, i * np.sqrt(2) * INCH, i * 5), (1, 1, 0))
        )
        beams.append(beam)

    for i in range(len(beams)):
        temp = beams[i].placeAlong(
            optomech.CircularTransmission(
                f"dioder{i}",
                radius=0.25 * INCH,
                thickness=20,
                mount_class=optomech.Km05ForRedstone,
            ),
            0,
            normal=(1, 1, 0),
        )
        if i != 0:
            temp.place(
                Baseplate("pole", (-37.5, -15, -14.7 - i * 5), (0, 0, 0), 30, 30, i * 5)
            )

    for i in range(len(beams)):
        temp = beams[i].placeAlong(
            optomech.CircularMirror(
                f"mirrorl{i}",
                radius=0.25 * INCH,
                thickness=6,
                mount_class=optomech.Km05ForRedstone,
            ),
            (13 - i) * 2 * INCH + 4 * INCH,
            normal=(0, -1, 0),
        )
        if i != 0:
            temp.place(
                Baseplate("pole", (-37.5+14, -15, -14.7 - i * 5), (0, 0, 0), 30, 30, i * 5)
            )

    for i in range(len(beams)):
        beams[i].placeAlong(
            optomech.CircularMirror(f"mirrorl2{i}", radius=0.75, thickness=0.5),
            i * INCH + 2 * INCH - 2 * (13 - i),
            normal=(0, 1, 0),
        )

    for i in range(len(beams)):
        beams[i].placeAlong(
            optomech.CircularStopper(f"temp{i}", radius=0, thickness=1),
            i * INCH + 28 * INCH,
            normal=(1, 0, 0),
        )

    # if stopper:
    #     beams[0].placeAlong(
    #         optomech.CircularStopper("stopper", radius=13 * INCH, thickness=1),
    #         3 * INCH,
    #         (0, -1, 0),
    #     )

    return origin


left_plate = Origin("left_source")

left_plate.place(
    Baseplate(
        "left_baseplate",
        (-(2 * np.sqrt(2) - 1.25) * INCH, -(2 * np.sqrt(2) - 1.25) * INCH, -INCH - 14.7),
        (0, 0, 0),
        (4 * np.sqrt(2) + 2.5 + 13 * np.sqrt(2)) * INCH,
        (4 * np.sqrt(2) + 2.5 + 13 * np.sqrt(2)) * INCH,
        INCH,
    )
)
left_plate.place(
    left_source("left_left_source", (0, 2 * INCH * np.sqrt(2), 0), stopper=True)
)
left_plate.place(right_source("left_right_source", (2 * np.sqrt(2) * INCH, 0, 0)))
left_plate.calculate()


right_plate = Origin("right_source", (1300, 0, 0), (90, 0, 0))

right_plate.place(
    Baseplate(
        "left_baseplate",
        (-(2 * np.sqrt(2) - 1.25) * INCH, -(2 * np.sqrt(2) - 1.25) * INCH, -INCH - 14.7),
        (0, 0, 0),
        (4 * np.sqrt(2) + 2.5 + 13 * np.sqrt(2)) * INCH,
        (4 * np.sqrt(2) + 2.5 + 13 * np.sqrt(2)) * INCH,
        INCH,
    )
)
right_plate.place(left_source("right_left_source", (0, 2 * INCH * np.sqrt(2), 0)))
right_plate.place(right_source("right_right_source", (2 * np.sqrt(2) * INCH, 0, 0)))
right_plate.calculate()


```

```
import numpy as np

from PyOpticL import layout
from PyOpticL.laser import Beam
from PyOpticL.layout import Baseplate, Origin, optomech

INCH = 25.4

origin = Origin("left group")

beams = []
corner = 0

for i in range(6):
    row = []
    for j in range(6):
        row.append(
            origin.place(
                Beam(
                    f"beam{i}{j}",
                    position=(
                        (-i * np.sqrt(2) * INCH),
                        (i * np.sqrt(2) * INCH),
                        (j * 2 * INCH),
                    ),
                    direction=(-1, -1, 0),
                )
            )
        )
    beams.append(row)

for i in range(len(beams)):
    for j in range(len(beams[i])):
        if i == j == 0:
            corner = beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"corner_ref", radius=0 * INCH, thickness=0
                ),
                distance=0 * INCH,
                normal=(-1, -1, 0),
            )
            plate1 = corner.place(
                Baseplate(
                    "plate1",
                    ( -0.5 * INCH, INCH, -1.5 * INCH),
                    (180, 0, 0),
                    INCH,
                    12 * INCH,
                    13 * INCH,
                )
            )
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"input{i}{j}",
                    thickness=25,
                    radius=.25*INCH,
                    mount_class=optomech.Km05ForRedstone,
                    drills=plate1,
                ),
                distance=0,
                normal=(-1, -1, 0),
            )
        else:
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"input{i}{j}",
                    thickness=25,
                    radius=.25*INCH,
                    mount_class=optomech.Km05ForRedstone,
                    drills=plate1,
                ),
                distance=0,
                normal=(-1, -1, 0),
            )

for i in range(len(beams)):
    for j in range(len(beams[i])):
        if i == j == 0:
            corner = beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"corner_ref", radius=0 * INCH, thickness=0
                ),
                distance=10 * INCH,
                normal=(-1, -1, 0),
            )
            plate2 = corner.place(
                Baseplate(
                    "plate2",
                    ( +0.5 * INCH, INCH, -1.5 * INCH),
                    (180, 0, 0),
                    INCH,
                    12 * INCH,
                    13 * INCH,
                )
            )
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"second_waveplate{i}{j}",
                    thickness=3,
                    radius=.25*INCH,
                    mount_class=optomech.Rsp05ForRedstone,
                    drills=plate2,
                ),
                distance=0,
                normal=(-1, -1, 0),
            )
        else:
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"second_waveplate{i}{j}",
                    thickness=3,
                    radius=.25*INCH,
                    mount_class=optomech.Rsp05ForRedstone,
                    drills=plate2,
                ),
                distance=10 * INCH,
                normal=(-1, -1, 0),
            )

for i in range(len(beams)):
    for j in range(len(beams[i])):
        if i == j == 0:
            corner = beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"corner_ref", radius=0 * INCH, thickness=0
                ),
                distance=4 * INCH,
                normal=(0, 1, 0),
            )
            plate3 = corner.place(
                Baseplate(
                    "plate3",
                    (-0.5 * INCH, -INCH * np.sqrt(2), -1.5 * INCH),
                    (0, 0, 0),
                    INCH,
                    12 * INCH * np.sqrt(2),
                    13 * INCH,
                )
            )
            beams[i][j].placeAlong(
                optomech.CubeSplitter(
                    f"first_splitter{i}{j}",
                    mount_class=optomech.PBSForRedstone,
                    drills=plate3,
                ),
                distance=0,
                normal=(0, 1, 0),
            )
        else:
            beams[i][j].placeAlong(
                optomech.CubeSplitter(
                    f"first_splitter{i}{j}",
                    mount_class=optomech.PBSForRedstone,
                    drills=plate3,
                ),
                distance=4 * INCH + (i * (2 * INCH)),
                normal=(0, 1, 0),
            )

for i in range(len(beams)):
    for j in range(len(beams[i])):
        if i == j == 0:
            corner = beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"corner_ref", radius=0 * INCH, thickness=0
                ),
                distance=25 * INCH,
                normal=(1, 0, 0),
                beam_index=0b10,
            )
            plate4 = corner.place(
                Baseplate(
                    "plate4",
                    (-0.5 * INCH - 7.29 - 6, -1 * INCH * np.sqrt(2), -1.5 * INCH),
                    (0, 0, 0),
                    1 * INCH,
                    12 * INCH * np.sqrt(2),
                    13 * INCH,
                )
            )
            beams[i][j].placeAlong(
                optomech.CircularMirror(
                    f"first_mirror{i}{j}",
                    thickness=6,
                    radius=0.25 * INCH,
                    mount_class=optomech.Km05ForRedstone,
                    drills=plate4,
                ),
                distance=0,
                normal=(1, 0, 0),
                beam_index=0b10,
            )
        else:
            beams[i][j].placeAlong(
                optomech.CircularMirror(
                    f"first_mirror{i}{j}",
                    thickness=6,
                    radius=0.25 * INCH,
                    mount_class=optomech.Km05ForRedstone,
                    drills=plate4,
                ),
                distance=25 * INCH - i * (4 * INCH),
                normal=(1, 0, 0),
                beam_index=0b10,
            )

for i in range(len(beams)):
    for j in range(len(beams[i])):
        if i == j == 0:
            corner = beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"corner_ref", radius=0 * INCH, thickness=0
                ),
                distance=4 * INCH,
                normal=(-1, 1, 0),
                beam_index=0b10,
            )
            plate5 = corner.place(
                Baseplate(
                    "plate5",
                    (+.5 * INCH, +1*INCH, -1.5 * INCH),
                    (180, 0, 0),
                    INCH,
                    12 * INCH,
                    13 * INCH,
                )
            )
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"second_waveplate{i}{j}",
                    mount_class=optomech.Rsp05ForRedstone,
                    drills=plate5,
                ),
                distance=0,
                normal=(-1, 1, 0),
                beam_index=0b10,
            )
        else:
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"second_waveplate{i}{j}",
                    mount_class=optomech.Rsp05ForRedstone,
                    drills=plate5,
                ),
                distance=4 * INCH + i * (2 * INCH),
                normal=(-1, 1, 0),
                beam_index=0b10,
            )

for i in range(len(beams)):
    for j in range(len(beams[i])):
        if i == j == 0:
            corner = beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"corner_ref", radius=0 * INCH, thickness=0
                ),
                distance=4 * INCH,
                normal=(-1, 1, 0),
                beam_index=0b10,
            )
            plate8 = corner.place(
                Baseplate(
                    "plate8",
                    (-.5*INCH + 5 , +INCH, -1.5 * INCH),
                    (180, 0, 0),
                    INCH,
                    12 * INCH,
                    13 * INCH,
                )
            )
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"output1{i}{j}",
                    thickness=20,
                    radius=.25*INCH,
                    mount_class=optomech.Km05ForRedstone,
                    drills=plate8,
                ),
                distance=0,
                normal=(-1, 1, 0),
                beam_index=0b10,
            )
        else:
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"output1{i}{j}",
                    thickness=20,
                    radius=.25*INCH,
                    mount_class=optomech.Km05ForRedstone,
                    drills=plate8,
                ),
                distance=4 * INCH,
                normal=(-1, 1, 0),
                beam_index=0b10,
            )



for i in range(len(beams)):
    for j in range(len(beams[i])):
        if i == j == 0:
            corner = beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"corner_ref", radius=0 * INCH, thickness=0
                ),
                distance=25 * INCH,
                normal=(1, 0, 0),
                beam_index=0b11,
            )
            plate7 = corner.place(
                Baseplate(
                    "plate7",
                    (0.5 * INCH - 7.29 - 6, +1 * INCH, -1.5 * INCH),
                    (180, 0, 0),
                    1 * INCH,
                    12 * INCH * np.sqrt(2),
                    13 * INCH,
                )
            )
            beams[i][j].placeAlong(
                optomech.CircularMirror(
                    f"second_mirror{i}{j}",
                    thickness=6,
                    radius=0.25 * INCH,
                    mount_class=optomech.Km05ForRedstone,
                    drills=plate7,
                ),
                distance=0,
                normal=(1, 0, 0),
                beam_index=0b11,
            )
        else:
            beams[i][j].placeAlong(
                optomech.CircularMirror(
                    f"second_mirror{i}{j}",
                    thickness=6,
                    radius=0.25 * INCH,
                    mount_class=optomech.Km05ForRedstone,
                    drills=plate7,
                ),
                distance=25 * INCH - i * (4 * INCH),
                normal=(1, 0, 0),
                beam_index=0b11,
            )

for i in range(len(beams)):
    for j in range(len(beams[i])):
        if i == j == 0:
            corner = beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"corner_ref", radius=0 * INCH, thickness=0
                ),
                distance=4 * INCH,
                normal=(-1, -1, 0),
                beam_index=0b11,
            )
            plate8 = corner.place(
                Baseplate(
                    "plate8",
                    (-.5 * INCH, -1*INCH, -1.5 * INCH),
                    (0, 0, 0),
                    INCH,
                    12 * INCH,
                    13 * INCH,
                )
            )
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"third_waveplate{i}{j}",
                    mount_class=optomech.Rsp05ForRedstone,
                    drills=plate8,
                ),
                distance=0,
                normal=(-1, -1, 0),
                beam_index=0b11,
            )
        else:
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"third_waveplate{i}{j}",
                    mount_class=optomech.Rsp05ForRedstone,
                    drills=plate8,
                ),
                distance=4 * INCH + i * (2 * INCH),
                normal=(-1, -1, 0),
                beam_index=0b11,
            )

for i in range(len(beams)):
    for j in range(len(beams[i])):
        if i == j == 0:
            corner = beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"corner_ref", radius=0 * INCH, thickness=0
                ),
                distance=4 * INCH,
                normal=(-1, -1, 0),
                beam_index=0b11,
            )
            plate9 = corner.place(
                Baseplate(
                    "plate9",
                    ( -1.5 * INCH + 5, -INCH, -1.5 * INCH),
                    (0, 0, 0),
                    INCH,
                    12 * INCH,
                    13 * INCH,
                )
            )
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"output2{i}{j}",
                    thickness=20,
                    radius=.25*INCH,
                    mount_class=optomech.Km05ForRedstone,
                    drills=plate9,
                ),
                distance=0,
                normal=(-1, -1, 0),
                beam_index=0b11,
            )
        else:
            beams[i][j].placeAlong(
                optomech.CircularTransmission(
                    f"output2{i}{j}",
                    thickness=20,
                    radius=.25*INCH,
                    mount_class=optomech.Km05ForRedstone,
                    drills=plate9,
                ),
                distance=4 * INCH,
                normal=(-1, -1, 0),
                beam_index=0b11,
            )

origin.calculate()

```
