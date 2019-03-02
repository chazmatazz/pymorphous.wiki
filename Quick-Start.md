## Introduction
This is a quick-start guide for PyMorphous, giving a quick tour of commonly used features of the language and simulator. For a tutorial, see ThinkingInPyMorphous. For installation instructions see Installation. For a tutorial on the PyMorphous language, see UserGuide. For a reference to the PyMorphous language, see Language. For a user manual for the simulator, see UserInterface. For information on how to extend the functionality of PyMorphous, see DeveloperGuide.

## Credits
This manual is based on Proto Quick Start for MIT Proto, created by the Space Time Programming Group at MIT. The primary developers of MIT Proto are Jacob Beal and Jonathan Bachrach. Complete credits for MIT Proto can be found here.

## Details
### Smoke Test
Let us assume that you have successfully built PyMorphous. Go to the base directory and type:

`python run_pymorphous.py examples/gradient.py`

You should see red dots at certain points. Green dots will spread through the screen from the red dots.

![](http://lh4.ggpht.com/_rbcYDOb62Wg/TOxeLQmOifI/AAAAAAAADxw/kkyP9Ktnc-k/s288/Screenshot-1.jpg)

Drag with your left mouse button to rotate the display. You will see that the green dots form a mountainous landscape. Drag with your right mouse button to zoom and get a better view (BUG: left mouse button currently rotates).

Now open up `examples/gradient.py`. It looks like this:

``` 
from pymorphous.core import * 
import random

class GradientDemo(Device): 
""" Display the distance from a few randomly selected devices """ 
def setup(self): 
self.sense0 = random.random() < 0.01 
self.gradient = self.Gradient(self)

def step(self):
    self.red = self.sense0
    self.green = self.gradient.value(self.sense0)
spawn_cloud(klass=GradientDemo)
 ```

The simulator creates 1000 dots in 2D by default. The spawn_cloud command creates the simulator with the GradientDemo device. The setup method sets up the device. It sets sense0 to True for 1% of the devices. GradientDemo.setup also creates an instance of Device.Gradient which is used to calculate the gradient.

The step method is run when the simulator advances. It sets the red LED to the current value of sense0 and sets the green LED to the current gradient value for sense0. The gradient finds the distance from the device to the nearest device with sense0==True.

The height of the green LED above the plane corresponds to the value of the gradient. Press 'L' to turn the LEDs on and off. Press 'b' to turn the device bodies on and off.

## PyMorphous Language Essentials
PyMorphous is based on Python. A PyMorphous device uses Device as its base class. Device defines the following functions:

### Control Flow
* mux(test, then, else_): Evaluates both then and else_ expression. When test is True, returns the result of the then expression, otherwise returns the result of the else_ expression.

### Neighborhoods
There are two types of neighborhood functions: functions that create fields (e.g. Field), and functions that summarize fields into local values. In between, any pointwise function can be applied to fields, producing a field whose values are the result of applying the pointwise operation to the values of the input fields.

* nbr(expr): Returns a field mapping neighbors to their values of expr.
* nbr_range, nbr_angle, nbr_lag, nbr_vec: return a field of distances, bearings, time lags, and vectors to neighbors, respectively (NotImplemented: nbr_angle and nbr_vec.)
* min_hood(field), max_hood(field), all_hood(field), any_hood(field), sum_hood(field): summarize a field into a scalar that is, respectively, minimum, maximum, for-all, existence, and sum over the values of the field (NotImplemented: all_hood, any_hood.)
* map_hood(map, field): NotImplemented.

### Sensors and Actuators
* move(velocity): Attempt to move at velocity.
* red: Get/set red LED.
* green: Get/set green LED.
* blue: Get/set blue LED.
* sense0: Get/set sense0.
* sense1: Get/set sense1.
* sense2: Get/set sense2.
* coord: Returns the device's coordinates.

### Simulator Essentials
#### Display
Key: ARROW KEYS 
Shift simulation display in the direction of the arrow.

Mouse: LEFT DRAG
Rotate display.

Mouse: RIGHT DRAG
Zoom display; toward center zooms out, away zooms in. (BUG: currently rotates.)

#### Selection
Mouse: LEFT CLICK
Select the devices clicked on.

### Device Distribution
Simulations are created with init_num_devices distributed through a bounded 2D or 3D volume according to one of several distribution rules.

Argument init_num_devices=1000
Number of devices.

Argument _3D=False
Use a 3D distribution.

Argument grid=False
Distributes devices in a grid, rather than uniformly randomly.

Unit Disc Radio Communication
The default communication model connects all devices less than some fixed distance apart.

Argument radio_range=15
Transmission range for radio.

Sensors and Actuators
Argument show_leds=True key: L
Display LEDs (toggled by key).

Key: t
Toggle sense0 on selected devices.

Key: y
Toggle sense1 on selected devices.

Key: u
Toggle sense2 on selected devices.