## Requirements
+ python (>= 2.7, &nbsp;&nbsp; 3.* is not supported)
+ sympy (== 0.7.3)
+ numpy (>= 1.6.1)
+ wxPython (>= 2.8.12)
+ OpenGL (>= 3.0.1b2)

Additionally, you would need [**git**][lk:git] if you want to clone the repository.

*Regarding the version of `sympy`, please use version `0.7.3`. Testing with other versions of `sympy` are yet to be successful.*


## Linux
1. Install the dependencies from your package manager or otherwise.
2. Obtain the source code by cloning the repository from 
`git clone https://github.com/symoro/symoro.git`
3. Alternatively, you can download the ZIP file from [`https://github.com/symoro/symoro/archive/master.zip`][lk:dlzip]
4. Run `python setup.py develop` from the correct folder for the very first time. This is so that the python egg-info is set up correctly and the relevant folders are included in the `PATH`. 
You can also run `python setup.py install` instead. However, this would normally require that you have `sudo` access to the machine and also every time you update the source code to the latest version you would have to re-run this command.
5. Now, to use the software, run `symoro-bin`. The script for this symbolic link is present in the `bin/` folder of the source code folder.
6. In the event you want to try out SYMORO without having to effect changes to the `PATH` you can run the `launch.sh` shell script to use the software.

## Windows

1. Download and install Python (version >= 2.7 but not 3.*) if needed. See https://www.python.org/download for details.

2. Install `easy_install` (also known as `setuptools`) from https://pypi.python.org/pypi/setuptools#installation-instructions

3. Install wxPython, sympy, numpy and OpenGL (Python port).
http://www.wxpython.org/download.php#msw
https://github.com/sympy/sympy/releases ,
http://docs.sympy.org/latest/install.html
http://www.scipy.org/scipylib/download.html

4. For OpenGL, use easy_install and then run `easy_install PyOpenGL`.
The other libraries could be installed using easy_install as well I
suppose.

5. Finally, clone the SYMORO source code from
https://github.com/symoro/symoro
You could also just download the ZIP archive but I suggest cloning since
it would let you update easily.

6. Run `python setup.py develop` from the correct folder to setup the
egg-info.

7. Now you should be able to run the `symoro-bin.py` script to start the
program. 


## OS-X
None of the developers use OS-X and hence are not able to test SYMORO on OS-X. However for setup you could follow the process listed for Linux once all the requirements are installed. 

## Questions
Please see [README][lk:readme] for contact details.


[lk:git]: http://git-scm.com/
[lk:dlzip]: https://github.com/symoro/symoro/archive/master.zip
[lk:readme]: https://github.com/symoro/symoro/blob/master/README.md

