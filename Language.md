Introduction
This is a reference to all of the currently working functions in the PyMorphous language. For a reference of commonly used simulator and language commands, see QuickStart. For a tutorial on the PyMorphous language, see ThinkingInPyMorphous. For installation instructions, see Installation. For a user manual for the simulator, see UserInterface. For information on contributing to PyMorphous development, see DeveloperGuide. For information on extending PyMorphous, see Extending.

This reference is intended as a "dictionary" to allow PyMorphous programmers to look up whether a the function they are looking for already exists, and how to use it. This reference guide is organized by groups of functionality.

A note on implementation: some functions are implemented in: * the general runtime pymorphous/core/__init__.py:BaseDevice * additional required functions are implemented in the platform-specific runtime (e.g. pymorphous/implementation/simulator/runtime.py:_BaseDevice). All non-underscore functions are required. * additional functions are implemented in the library pymorphous/lib.py:Device. It is recommended that you inherit from Device instead of BaseDevice.

Credits
This document is based on MIT Proto's Proto Language Reference. MIT Proto was created by the Space Time Programming Group at MIT. The primary developers of MIT Proto are Jacob Beal and Jonathan Bachrach. Complete credits for MIT Proto can be found here.

Details
Control Flow
mux(test, then, else_: Evaluates both then and else_ expressions. When test is True, returns the result of the then expression, otherwise returns the result of the else_ expression.
State
setup: run when the class is initially invoked.
step: run when time advances.
Neighborhoods
There are two types of neighborhood functions: functions that create fields, and functions that summarize fields into local values. In between, any pointwise function can be applied to fields, producing a field whose values are the result of applying the pointwise operation to the values of the input fields.

Field Functions
nbr(expr): Returns a field mapping neighbors to their values of expr.
nbr_range: Returns a field of distances to neighbors.
nbr_angle: Returns a field of bearings to neighbors. NotImplemented.
nbr_lag: Returns a field of time lags to neighbors.
nbr_vec: Returns a field of vectors to neighbors. NotImplemented.
Summary Functions
min_hood(expr): Returns the lower limit of values in the range of expr.
min_hood_plus(expr): Returns the lower limit of values in the range of expr, excluding the device itself. If there are no neighbors, returns float('inf'). Capable fo violating the continuous space/time abstraction.
max_hood(expr): Returns the upper limit of values in the range of expr.
max_hood_plus(expr): Returns the upper limit of values in the range of expr, excluding the device itself. If there are no neighbors, returns float('-inf'). Capable fo violating the continuous space/time abstraction.
all_hood(expr): Returns False iff the range of expr values includes False. NotImplemented
all_hood_plus(expr): Returns False iff the range of expr values includes False, excluding the device itself. If there are no neighbors, returns True. Capable fo violating the continuous space/time abstraction. NotImplemented
any_hood(expr): Returns True iff the range of expr includes True. NotImplemented
any_hood_plus(expr): RReturns True iff the range of expr includes True, excluding the device itself. If there are no neighbors, returns False. Capable fo violating the continuous space/time abstraction. NotImplemented
sum_hood(expr): Returns the sum of expr over all devices in the neighborhood. Capable fo violating the continuous space/time abstraction.* sum_hood_plus(expr): Returns the sum of expr over all devices in the neighborhood, excluding the device itself. Capable fo violating the continuous space/time abstraction.
The fold_hood family of functions are used to implement the other summary functions. Although they are made accessible to the user, they should be used with care as they will tend to break the abstraction barrier.

NotImplemented

Sensors and Actuators
Movement
This collection of functions are actuators for moving devices and sensors for introspecting on their motion.

move(velocity): Attempt to move at velocity. If velocity is less than 3 elements long, missing elements will be treated as zero. (BUG: not implemented correctly.)
speed: Returns the current speed of the device. NotImplemented.
bearing: Returns the current bearing of the device. NotImplemented.
Library Functions
These are implemented in pymorphous/lib.py:Device.

Gradient: a class that implements the gradient function. With Gradient object o, call o.value(expr) to calculate the gradient of expr.
consensus(epsilon, expr): a method that implements the consensus algorithm (Laplacian).