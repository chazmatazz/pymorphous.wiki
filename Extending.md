## Introduction
This page describes how to extend the PyMorphous simulator. The PyMorphous simulator will be extended for the Amorphous Computational Facades project.

Details
The file `extensions/contrail_graphics.py` implements contrails for the devices. Use the following program:

``` 
from pymorphous.core import * import random from extensions.contrail_graphics import *

class Move(Device): def step(self): self.move([random.random()-0.5, random.random()-0.5, 0])

spawn_cloud(klass=Move, use_graphics=contrail_graphics) 
```