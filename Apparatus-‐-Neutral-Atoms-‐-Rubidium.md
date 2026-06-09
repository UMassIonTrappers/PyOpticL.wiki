## Apparatus - Neutral Atoms - Rubidium:

1. Laser cooling subsystem (780 nm )
1. Repump laser subsystem (780 nm )


```python
import time
start_time=time.time()
import sys
import os
sys.path.append(os.path.abspath(os.path.join(os.path.dirname(__file__), '..', 'Module')))
sys.path.append(os.path.abspath(os.path.join(os.path.dirname(__file__), 'Subsystem')))
from PyOpticL import layout, optomech

from Laser_cooling_subsystem import laser_cooling_subsystem

import numpy as np

layout.table_grid(dx=72, dy=92)
# layout.place_element_on_table("chamber", optomech.Room_temp_chamber_Mechanical, x=28, y = 60, angle=0) 
# # there is a room temperature chamber in the center. it will largely increase loading time... 

laser_cooling_subsystem(x=-1, y=0, thumbscrews=True)
laser_cooling_subsystem(x=-1, y=26.5, thumbscrews=True)

```