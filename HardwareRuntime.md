## Introduction
PyMorphous must run on the Atmel AVR XMEGA. The initial goal is to get it running on the Xplain demo board. Then it will be ported to run on Correll Lab platforms with more UARTs (Facade, Skin, Molecule).

I am considering two approaches:

* Python-on-a-chip (p14p)
* Cython/avr-gcc.

I will pursue p14p first.

### Details
#### p14p
p14p is a GPL-licensed project that implements a subset of Python on microcontrollers. This will be developed in a fork of p14p. I will implement the language features for the desktop target of p14p first. Then I will implement hardware support.

Language features
I need the following functions:

sys._getframe
Some way to define getters and setters of a class. This can be done with property or __setattr__ and __getattr__. It is not important which method is used, though property decorators would be preferred.
A way to define numeric methods (e.g. __add__). I am not sure if p14p has this.
p14p has support for decorators.

### Hardware support
p14p supports AVRs including Arduino Mega. I will attempt to get it working on the XMEGA.

### Cython/avr-gcc
I have not explored this option.