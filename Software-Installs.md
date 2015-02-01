##1 Blender environment setup for custom module import
This documentation explains basic steps in order to obtain a stable version of Python3.4 for blender. This is because the default bundle of python that comes with blender2.72 does not include most of the libraries needed by our add-on. Installations are almost the same for both Mac and Linux.

### Anaconda python distribution:
This has been tested on Macosx10.8 and Yosemite. You can obtain an installation of all the libraries using [Anaconda][] which is a free python distribution.
[Anaconda]:https://store.continuum.io/cshop/anaconda/
Once you're finshed from installing Anaconda, just adjust paths to the new bin and site-packages directories:
```
export PATH=~home/anaconda/bin:$PATH
export PYTHONPATH=~home/anaconda/lib/python3.4/site-packages:$PYTHONPATH
```


### Python installer PIP3:
Pip3 is a python installer that comes by default with Python3.4. In case you have more than one version of python in your system, you need to navigate to where your python executable is, just so that you know which pip version you should execute. you know that by running: 

```
$ which python
```

Usually all python version exist in usr/local/bin. ``` $ ls /usr/local/bin/pyt* ``` This will show all python versions. We need python 3.4, so cd to that and then run:

```
$ pip3 install numpy
$ pip3 install scipy
$ pip3 install scikit-learn
$ pip3 install matplotlib
```

Finally, from terminal where you run your blender executable, you need to set the path for python:
(for mac)
```
export PYTHONPATH=
/Library/Frameworks/Python.framework/Versions/3.4/lib/python3.4/site-packages
:$PYTHONPATH
```
(linux)
```
export PYTHONPATH=/usr/local/lib/python3.4:/usr/local/lib/python3.4/site-packages:/usr/local/lib/python3.4/lib-dynload:$PYTHONPATH
```

To test your new python bundle with blender:
```
$ blender -python--console
```
This will run blender's python console. Now test:
```
>>> import numpy
>>> import scipy
>>> import sklearn
>>> import matplotlib
```