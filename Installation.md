PyMorphous will work on Linux, Windows and Mac OS X.

PyMorphous requires Python 2.6 or 2.7 and 
* NumPy. Your version of NumPy must work with your version of SciPy! 
* SciPy 0.9+ (due to a bug in kdtree in 0.8) 
* PyOpenGL 
* PySide
* Pillow 
* Optional: FFmpeg for video creation with `make_video.py`

For installation, see Hints below.

Install PyMorphous from source. Then, onto the [Quick Start](https://github.com/chazmatazz/pymorphous/wiki/Quick-Start).

Testing
You must have a working Python (2.6 or 2.7). Then install NumPy and test in the Python interpreter:

```
import numpy 
a = numpy.array([0,0,0]) 
a

```

This should print `array([0, 0, 0])`

Then install SciPy and test in the Python interpreter:

```
import scipy 
scipy.version.version 
```

This should print `'0.9.0'`

Then install PyOpenGL, and test in the Python interpreter:

```
import OpenGL.GL 
import OpenGL.GLU 
import OpenGL.GLUT 
```

You can also run the tests that come with PyOpenGL.

Install PySide and test in the Python interpreter:

```
import PySide 
```

You can also run the tests, especially OpenGL, that come with PySide.

Install Pillow and test in the Python interpreter:

```
from PIL import Image 
```

Optional: install FFmpeg for creating videos with make_video.py.

## Hints
### Ubuntu
Known working versions: 11.04

* SciPy: I could not find a ppa for SciPy 0.9+. I recommend compiling from source according to the SciPy website.
* PySide: See these instructions to install PySide.

### Mac OS X
* NumPy and SciPy: OSX may come with a good enough version. Otherwise, try homebrew.
* PySide: download from the Qt website.
* !PyOpenGL: follow instructions, install from pip (maybe use virtualenv, but you need site packages).
* Pillow: follow the instructions, use homebrew.
* FFMpeg: Follow these instructions.

### Windows
I have not attempted to build on Windows.