## Introduction:

Glycogen_analysis.py is a python-blender API based script that performs analysis on a reconstructed module of glycogen data. The work presented here is part of the ongoing Neuro-Inspired High Performance Computing project. It is a collaboration between KAUST core labs and the BBP team at EPFL. This work is also considered part of a number of stages for implementing Neural Energetics from a visualization perspective.

#### Requirements:
For the addon to run properly it requires python3.4.2 and blender2.72b. Python installation should have site-packages support that includes:
- Numpy
- scipy
- sklearn
- matplotlib

More installation details can be found here [software][]
[software]:https://github.com/daniJb/glyco-analysis/wiki/Software-Installs

Important dataset requirements and specifications can be found [here][]
[here]:https://github.com/daniJb/glyco-analysis/wiki/Naming-Conventions

Runtime performance can be enhanced by assigning a value to the number of threads. E.g., it was found that 18 is best for a 40 processor cores machine:
```
$ export OMP_NUM_THREADS=18
```

Add-on has been tested on Linux SL6, CentOS7 and MacOSX (Yosemite/Mountain Lion).

#### Addon features:
- hide/unhide group of objects based on selection.
- measurements as per granule / cluster.
- calculate optimum clustering parameters for DBSCAN algorithm with interactive graph display.
- save measurements data to file.
