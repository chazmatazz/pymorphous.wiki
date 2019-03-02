## About
PyMorphous is a spatial computing library and runtime for Python. See RuntimeDescription for a high-level description of the spatial computing functionality available.

PyMorphous programs will run in a simulator (Windows, Mac OS X, Linux) as well as on the Atmel AVR XMEGA (and possibly other microcontrollers). The simulator works now; hardware support is progressing (see HardwareRuntime for implementation details).

## License Information
In addition to being licensed under the LGPLv3, the PyMorphous graphics engines and some examples are additionally available under the MIT License. See LicenseInformation and individual files for more information.

## Simulator Video
http://www.youtube.com/watch?feature=player_embedded&v=UgCXVvSalzg' target='_blank'>http://img.youtube.com/vi/UgCXVvSalzg/0.jpg' width='425' height=344 />

## Relationship to prior work
The PyMorphous runtime adapts the concept of fields and the nbr function from MIT Proto, created by the Space Time Programming Group at MIT. The simulator adapts the behavior of the MIT Proto simulator, as specified in the MIT Proto documentation. Additional information is available in LicenseInformation.

The primary developers of MIT Proto are Jacob Beal and Jonathan Bachrach. Complete credits for MIT Proto can be found here.

## Examples
``` from pymorphous.core import *

class IntHood(Device): """ calculate the number of neighbors of the current device, and display it as a red LED """ def step(self): self.red = self.sum_hood(self.nbr(1))

spawn_cloud(klass=IntHood) ```

``` from pymorphous.core import * import random

class GradientDemo(Device): """ Display the distance from a few randomly selected devices """ def setup(self): self.senses[0] = random.random() < 0.01 self.gradient = self.Gradient(self)

def step(self):
    self.red = self.senses[0]
    self.green = self.gradient.value(self.senses[0])
spawn_cloud(klass=GradientDemo) ```

## Running the Simulator
See Installation for installation instructions. Then try: python run_pymorphous.py examples/consensus.py

See also the QuickStart. When you are done with that, see ThinkingInPyMorphous.

## Slideshow
<wiki:gadget url="http://pymorphous.googlecode.com/hg/presentation_gadget.xml" border="0" width="550" height="451" />

## Slides from compilers class.

<wiki:gadget url="http://www.ohloh.net/p/486773/widgets/project_partner_badge.xml" height="53" border="0"/>