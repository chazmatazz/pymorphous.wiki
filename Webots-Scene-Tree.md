## Introduction
Due to the number of robots, we will script the scene tree in Webots. The Webots scene tree is a dialect of VRML97.

## Details
### Starter links
general info on webots scene tree
Prototype files. Maybe use these for the individual wall elements? Prototype files seem more geared toward the webots UI.
links provide information on the details of the webots VRML97 implementation
I recommend using this parser/generator for generating VRML97. There are probably Parser/Generators for other languages (e.g. Java), but sticking with Python might be good.

## Specifications
Each wall is represented in the scene by three points in 3D space: point0 is the upper left, point1 is the lower right, and normal is the normal to the wall.
Since we want to analyze the effect of scale on the wall, we want to have a scaling factor scale which determines the dimensions of each wall element.
Together point0, point1 and scale determine the arrangement of elements. The wall is n x m units.
Each wall can either have one unit_type or an n x m matrix of unit type, unit_type_matrix. This allows us to have special communication unit_types. Each unit_type consists of hardware which specifies the hardware and program which specifies the program.
It is possible to have multiple walls in a scene.
So the signature of the function in Python is

`def wall(point0, point1, normal, unit_type, scale=1.0, unit_type_matrix=None)`