Introduction
The simulator user interface (pymorphous/implementation/simulator/graphics.py) is an active area of development. This document describes its features.

The simulator will be basically the same as that of MIT Proto (Proto Simulator User Manual) with the following changes: 1. No command line interface. All configuration parameters are passed into the spawn_cloud function or via a settings file. 1. Qt menu item for each keyboard shortcut. 1. Additional features as needed.

See also RoadMap.

Credits
This page adapts Proto's Proto Simulator User Manual. MIT Proto was created by the Space Time Programming Group at MIT. The primary developers of MIT Proto are Jacob Beal and Jonathan Bachrach. Complete credits for MIT Proto can be found here.

Details
Palette
The Palette is controlled by providing your own settings file settings.py.

There will also be a way to pass in a palette to spawn_cloud.

Core Simulator
Display
The display background is colored (Color: settings.graphics.background_color = (0,0,0,0.5)).

Argument: window_name=None
Title the simulator window_name. If None, name is klass.__name___.

Argument: headless=False
Run without display or user interface.

Key: ARROW KEYS
Shift simulation display in the direction of the arrow.

Mouse: LEFT DRAG
Rotate display.

Mouse: RIGHT DRAG
Change to zoom display as in MIT Proto. (BUG: Currently implemented as rotate display.)

Argument: window_width=1024
Set the width of the simulator window.

Argument: window_height=768
Set the height of the simulator window.

Selection
Selected devices are indicated with a thin ring (Color: settings.graphics.device_selected_color=(0.5,0,5,0.5,0.8). (BUG: currently they are a sphere and the color/ name is probably wrong.)

Mouse: LEFT_CLICK
Select the devices clicked on.

Device Distribution
Simulations are created with init_num_devices devices distributed through a bounded 2D or 3D volume according to one of several distribution rules.

Argument: init_num_devices=1000
Number of devices.

Argument: _3D=False
Use a 3D distibution.

Argument: dim=[100,132,0]
Set dimensions of expected volume where the devices are located, centered at (0,0,0). Default for 3D is Z=40. If len(dim)>3, use the extra dimensions from the default.

Argument: grid=False
Distribute devices in a grid that evenly fills the initial volume. if the grid does not divide evenly, the rightmost row/plane will be incomplete.

Device/Frame Time
This does not match up with MIT Proto.

Argument: steps_per_frame=1
Number of steps per frame.

Argument: desired_fps=50
Desired frames per second.

Debugging IO
This layer provides simple sensors and actuators useful for demos and debugging. The sensors are three "user sensors" sense0, sense1, and sense2. When True, each sensor displays a disc four times the device size, colored settings.graphics.user_sensor_0_color=(1,0.5,0,0.8), settings.graphics.user_sensor_1_color=(0.5,0,1,0.8), and settings.graphics.user_sensor_2_color=(1,0,0.5,0.8).

The actuators are red, green, and blue LEDs, accessed by red, green and blue respectively. The LEDs may be shown independently as discs the side of the device body with colors settings.graphics.red_led_color=(1,0,0,0.8), settings.graphics.green_led_color=(0,1,0,0.8), and settings.graphics.blue_led_color=(0,0,1,0.8). Independent LEDs normally show their value both in intensity of color and Z displacement of the LED disc above the device.

Argument: show_leds=True, Key: L
Display LEDs (toggled by key).

Argument: led_flat=False, Key: 2
Do not use displacement in Z to show LED value (toggled by key).

Argument: led_stacking_mode=pymorphous.implementation.simulator.constants.LED_STACKING_MODE_DIRECT, Key: 3
Set LED stacking to one of three modes. Mode 0 (pymorphous.implementation.simulator.constants.LED_STACKING_MODE_DIRECT) stacks the LEDs directly, in order red, green, blue bottom to top. Model 1 (pymorphous.implementation.simulator.constants.LED_STACKING_MODE_OFFSET) sets heights independently, plus an offset of 1 meter for green and 2 meters for blue. Mode 2 (pymorphous.implementation.simulator.constants.LED_STACKING_MODE_INDEPENDENT) sets heights independently. The 3 key cycles through the modes.

Argument: led_blend=False, Key: 4
Show the LEDs as an RGB blend rather than independently. Toggled by key.

Key: t
Toggle sense0 on selected devices.

Key: y
Toggle sense1 on selected devices.

Key: u
Toggle sense2 on selected devices.

Primitives
self.red=n
Set red LED to intensity n. Intensity ranges from 0 to 1, but overloading of display can show values outside this range.

self.green=n
Like red, except it acts on the green LED.

self.blue=n
Like red, except it acts on the blue LED.

self.leds=v
Set red, green and blue LEDs to first, second and third elements of v respectively. Extra elements are ignored.

self.sense0
Returns the value of sense 0.

self.sense1
Returns the value of sense 1.

self.sense2
Returns the value of sense 2.

self.senses
Returns the value [self.sense0, self.sense1, self.sense2].

Unit Disc Radio Communication
Currently, the only communication model supported by the simulator is unit disc radio communication. In this model, any pair of devices within a fixed radius r can communicate. To speed up computation, kd-trees are used (from the scipy.spatial package).

Argument: radio_range=15
Transmission range for radio.

Display
Argument: show_radio=False, Key: r
Display a ring around each device at its radio range with color settings.graphics.radio_range_ring_color=(0.25, 0.25, 0.25, 0.8).

Dynamics
The dynamics engine does not handle collisions and allows instantaneous shifts in velocity. The function move is used to set the velocity of devices.

Bodies are shown as circles (settings.graphics.simple_body_color=(1,0.25,0,0,8)).

In contrast to MIT Proto, movement is always enabled.

Argument: show_body=True, Key: b
Show bodies (toggled by key).

Recording
PyMorphous can record still images and sequences of frames suitable for making videos. PyMorphous comes with make_video.py, a Python script to record videos.

Key: i
Record an still image to settings.runtime.dir_image/TIMESTAMP/FRAMENO.png where TIMESTAMP is a timestamp and FRAMENO is the frame number.

Argument: auto_record=False, Key: r
Start recording frames to settings.runtime.dir_image/TIMESTAMP/FRAMENO.png where TIMESTAMP is a timestamp and FRAMENO is the frame number.

Key: s
Stop recording frames.

make_video.py
Makes a video from a sequence of png images in settings.runtime.dir_image/TIMESTAMP/ where TIMESTAMP is the latest one available in that directory. If argv[1] is supplied, uses that directory instead.