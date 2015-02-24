##1 Blender environment setup for custom module import

This documentation explains basic steps in order to obtain a stable version of Python3.4 for blender. This is because the default bundle of python that comes with blender2.72 does not include most of the libraries needed by our add-on. There are two possible methods we propose below that can get glycogen_analysis up and running. You can follow the same steps in both Mac and Linux the only difference is in the python path where it will be stated.

### Method 1: Anaconda python distribution:
This has been tested on Macosx10.8 and Yosemite. You can obtain an installation of all the libraries using [Anaconda][] which is a free python distribution. Note that you're going to install the python3.4 version of Anaconda. 
[Anaconda]:https://store.continuum.io/cshop/anaconda/
Once you're finshed from installing Anaconda, you can either manually adjust paths to the new bin and site-packages directories or download a bash script from the [source][] section that can do that for you. If you decided to go with the bash script, you can skip the remaining steps and continue with the last section below.

After installing Anaconda, PATH should automatically be set for you, to double check, run:
[source]:https://github.com/daniJb/glyco-analysis
```
$ echo $PATH
```
It should show your <home>/anaconda/bin directory at the beginning of the path. if it doesn't, you can set it manually:

```
export PATH=$HOME/anaconda/bin:$PATH
```

Last, you're going to need to set the PYTHONPATH for blender to refer to:
```
export PYTHONPATH=$HOME/anaconda/lib/python3.4/site-packages:$PYTHONPATH
```

Now try launching blender from the same terminal.
To test your new python bundle with blender, run:
```
$ blender --python-console
```
This will run blender's python console. Now test:
```
>>> import numpy
>>> import scipy
>>> import sklearn
>>> import matplotlib
```

With all imports commands running successfully, you can load glycogen_analysis addon and enable it from within blender. 

### Method 2: Python installer PIP3:
Pip3 is a python installer that comes by default with Python3.4. In case you have more than one version of python in your system, you need to navigate to where your python executable is, just so that you know which pip version you should execute. you know that by running: 

```
$ which python
```

Usually all python versions exist in usr/local/bin. ``` $ ls /usr/local/bin/pyt* ``` Will show all python versions. We need python 3.4, so cd to that and then run:

```
$ pip3 install numpy
$ pip3 install scipy
$ pip3 install scikit-learn
$ pip3 install matplotlib
```

Finally, from terminal where you run your blender executable, you need to set the path for python:

(for mac)
```
export PYTHONPATH=/Library/Frameworks/Python.framework/Versions/3.4/lib/python3.4/site-packages:$PYTHONPATH
```
(linux)
```
export PYTHONPATH=/usr/local/lib/python3.4:/usr/local/lib/python3.4/site-packages:/usr/local/lib/python3.4/lib-dynload:$PYTHONPATH
```

To test your new python bundle with blender:
```
$ blender --python-console
```
This will run blender's python console. Now test:
```
>>> import numpy
>>> import scipy
>>> import sklearn
>>> import matplotlib
```

With all imports commands running successfully, you can load glycogen_analysis addon and enable it from within blender.

### Running blender from a bash script:
Linking a local build of python to blender can be a tedious task when its required every time you launch blender. Therefore, we wrote a bash script that would set environment variables automatically and launch blender straight afterwords. In this case you don't need to launch blender from within system Applications.

After downloading the bash file, you can simply right click on the file and choose open with>>terminal (for mac) Or you can run it form terminal (mac & linux):
```
$ ./bash-gly.sh
```

Sometimes when executing the script from terminal you need to change the access permissions for the file, so just run:

```
$ chmod u+x bash-gly.sh
```

Then run the script again.

The script will check your python paths, and if they exist, it will link to it automatically and launch blender for you.
This script is known to work mostly for mac, as linux may differ in paths. If you face issues, you can edit the file with the correct paths then save it and run it again.

If you like those changes to become permanent in your system, you can just copy the script and paste it onto your .profile file in your home directory.