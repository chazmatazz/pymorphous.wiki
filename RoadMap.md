Introduction
PyMorphous is alpha software. Work is needed on all aspects of the runtime, simulator and examples. Additional topics suitable for research or projects are listed below.

To learn how to develop for PyMorphous, see DeveloperGuide. For more information about PyMorphous and development progress, see Ohloh profile.

See also issues.

Progress so far
Basic simulator, camera control.
Some keys/parameters to control simulator appearance.
Recording of images and video.
Wall simulator
Webots runtime
Priority
The riskiest aspect is getting the hardware runtime working. This should be done first. See HardwareRuntime.

Details
Documentation
Finish writing ThinkingInPyMorphous
Update documentation as features are implemented.
Migrate documentation to Sphinx, hosted on PyPi (current documentation).
Message Passing Interface (MPI)
MPI defines a standard syntax for parallel computing. We should investigate MPI semantics and MPI packages such as mpi4py.

Fluff
Better logo.
pymorphous.org webpage.
Examples (examples)
Go through the MIT Proto and implement examples starting with channel.
Get the interactive examples (e.g. swipe) working.
Implement hough_transform, viola_jones (Rowan Wing).
Simulator Graphics (pymorphous/implementation/simulator/graphics.py)
Need to move devices with mouse.
Performance: everything is running on a single core. I suggest counting the cores, and if more than 1 core, running the drawing on core 1 and splitting the update between the remaining cores. Can start with running drawing on core 1 and update on core 2m and then move on to splitting update between multiple cores.
User interface
Plan: implement MIT Proto functionality
See their simulator manual on this page.
Menu for keyboard shortcuts. Need to refactor current ad-hoc keyboard control code.
Runtimes
Simulator Runtime (pymorphous/implementation/simulator/runtime.py)
Need operations (e.g. nbr_vec, trail) to support examples above.
Charles is doing nbr for his compilers class project
sys._frame is fast, but perhaps unsafe? inspect.stack is slow.
Does not support multiple calls to nbr per line, no column information.
Performance: pymorphous.simulator_runtime._Field is now the bottleneck. Could be sped up using smart use of numpy? (Use RunSnakeRun to profile.)
Hardware Runtime
See HardwareRuntime.

Webots Wall Runtime (pymorphous/implementation/webots_wall/runtime.py)
Currently this is just pseudocode. Implement this code. This is being done by KJ Khalsa.

Extensions (extensions)
Extensions are a way to create new graphics.

Contrail Graphics (extensions/contrail_graphics.py)
Runs really slow
Further Research
Examination of properties of nbr function in relation to theory of programming languages, comparison to MIT Proto's nbr function.
Further develop nbr to support source code column information.
Usability testing of the library.
Different messaging speeds (perhaps multiple step functions?).
== Possible Projects ==.

Web interface
There is a prototype of the web interface at [http;//pymorphous.googlecode.com/hg/web/example.html]. This uses WebGL.

Specifications
Allow users to select from example programs installed on system or write their own.
Can view example programs, modify them.
Syntax highlighter.
Login and save programs. Consider using gists.
Sharing programs, sharing license
Approaches
Need to make a decision between 3 approaches.

Here's my decision: 1. I chose client-client (#2 or #3) because of speed, reduced server load. 1. I chose Client-Native Client because it is already implemented.

Client-server
Securing Python on server
make sure users can't access non-example programs. We can assume these programs are safe.
make sure user programs are safe.
Implementation?
Consider PyPy. See PyPy sandboxing.
CPython: see online Python interpreter thread for discussion. We want something like codepad, see page for discussion of implementation. Also Securing Python.
data streamed over network
Client-Native Client
CPython in Native Client (btw: look at the huge list of committers!)
CPython in Native Client branch by Mark Seaborn. See also Acquiring Dynamic Libraries.
Client-NPAPI
PyPy in NPAPI. See PyPy sandboxing. See Firebreath for a way to do cross-browser implementations.
Not considered: CPython in NPAPI. Not safe enough for client's computer.
Pros and Cons 1. All PyPy * Need to replace numpy and scipy. See micronumpy.

Client-server
Pros
relies only on WebGL
Cons
load all on server, $$
probable bandwidth bottleneck
need to secure Python on server
Client-Native Client
Pros
no network bottleneck
no expensive server
security for free in Native Client
Cons
Requires Native Client in client browser
Limited by compute resources on client
CPython in Native Client unknown quantity:
numpy, scipy, multiprocessing?
asynchronous?
Client-NPAPI
Pros
no network bottleneck
no expensive server
RPython implementation should be secure, requires only that our glue be secure.
Cons
replace numpy, scipy C-code?
need to develop glue
Implementation
Charles may be able to get Django online programming environment code from Modrobotics, adapt.
Use WebGL on the client
next year's browsers (currently in development) will support WebGL (right now you need a developer snapshot).
Simulator graphics is implemented in WebGL.
Use Modernizr to detect WebGL.
Use jQuery or similar for AJAX.
Client-Server Implementation
Run on Amazon cloud, need more capabilities than GAE can provide (asynchronous, etc)
Heavy server load, will cost $$
Tornado web server on the server side with nginx.
Tornado is a long-polling web server in Python
nginx is needed as a frontend to Tornado
consider using swirl to make the Tornado webserver more friendly.
Client-Client Implementation (e.g. #2 and #3)
Fat client (WebGL and Python runtime)
Server is standard web server, e.g. GAE
Serve WebGL and Python runtime package
Serve standard dynamic pages, API for programs.