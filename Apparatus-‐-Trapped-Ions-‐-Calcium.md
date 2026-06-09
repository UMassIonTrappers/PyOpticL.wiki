## Apparatus - Trapped Ions - Calcium:

1. Laser cooling subsystem (397 nm )
1. Photo-ionization subsystem ( 375 nm )
1. Photo-ionization subsystem ( 423 nm )
1. Repump subsystem D5/2 ( 854 nm )
1. Repump subsystem D3/2 ( 866 nm )
1. Qubit State preparation and Measurement (SPAM) ( 729 nm )
1. Zeeman Qubit (Raman Laser 397 nm)

https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Ca40_apparatus.py

```python
import time
start_time=time.time()
import sys
import os
sys.path.append(os.path.abspath(os.path.join(os.path.dirname(__file__), '..', 'Module')))
sys.path.append(os.path.abspath(os.path.join(os.path.dirname(__file__), 'Subsystem')))
from PyOpticL import layout, optomech
from SPAM_subsystem import subsystem_spam
from Laser_cooling_subsystem import laser_cooling_subsystem
from Raman_subsystem import Raman_subsystem
from Photoionization_subsystem import PI_subsystem_ECDL, PI_subsystem_commercial
from modular_beam_combiner import Beam_Combiner_General
import numpy as np

layout.table_grid(dx=72, dy=92)
# layout.place_element_on_table("chamber", optomech.Room_temp_chamber_Mechanical, x=28, y = 60, angle=0) 
# # there is a room temperature chamber in the center. it will largely increase loading time... 

laser_cooling_subsystem(x=-1, y=0, thumbscrews=True)
Raman_subsystem(x=1 , y=26.5, thumbscrews=True)
PI_subsystem_commercial(x=29 , y=8.5, angle = 0, thumbscrews=True) #393 for calcium 
PI_subsystem_ECDL(x=41 , y=8.5, thumbscrews=True) # 423 nm for calcium
repump_subsystem_ECDL_mirrored(x=50 , y=8.5, thumbscrews=True) # 854 nm for calcium
repump_subsystem_ECDL(x=60 , y=8.5, thumbscrews=True) # 866 nm for calcium
subsystem_spam(x=32 , y=50, thumbscrews=True)

```