The following instructions were done using a Windows 8.1 64-bit machine, with Python 3.4.2/3.4.3 and Boost 1.5.7. The three major steps that were followed were to build Python's debugging version from sources, build Boost around them, and then build VPython using the boost libraries. The objective is to create a packaged VPython library that runs Python 3+ on a windows machine and can be easily integrated into any Python installation, especially for use with a full IDE. The relevant information for these instructions was collected from a number of sites, most of which should be listed below.

[http://www.mantidproject.org/Building_Boost_Python](http://www.mantidproject.org/Building_Boost_Python)

[http://stackoverflow.com/questions/17028576/using-python-3-3-in-c-python33-d-lib-not-found](http://stackoverflow.com/questions/17028576/using-python-3-3-in-c-python33-d-lib-not-found)

[http://www.boost.org/doc/libs/1_42_0/more/getting_started/windows.html#library-naming](http://www.boost.org/doc/libs/1_42_0/more/getting_started/windows.html#library-naming)

[http://www.boost.org/doc/libs/1_41_0/libs/python/doc/building.html](http://www.boost.org/doc/libs/1_41_0/libs/python/doc/building.html)

1. Go to the latest stable Python 3.+ release from [here](https://www.python.org/downloads/release) and choose the g-zipped source tarball.
2. After extracting the files in the archive navigate to the PCBuild folder and open the solution file named pcbuild.sln in Visual Studio. Then select debugging and x64 as the build options and build the entire solution. Then repeat but instead select release. A large number of errors should be thrown both times, but won't affect the core python build. For some reason Boost requires both the release and debug python binaries, so this is done to accommodate that.
3. Download the Boost libraries from [here](http://www.boost.org/users/download/) and extract them to good location. Then create a file in the boost_#_## folder named `user-config.jam` and paste the following code, substituting `<python_dir>` for the location of the python runtime you just built. All `\` in the path also need to replaced with `\\` for bjam to properly parse it.

>    using python : 3.4
                 : <python_dir>\\PCbuild\\amd64\\python_d.exe
                 : <python_dir>\\Include <python_dir>\\PC
                 : <python_dir>\\PCbuild\\amd64
                 : <address-model>64  
                 : <python-debugging>on ;

4. In the boost_#_## folder run the following commands.

    bootstrap
    bjam --user-config=user-config.jam --with-python python-debugging=on threading=multi variant=debug link=shared address-model=64 stage

5. My notes on building for Python 3.4.2
    - Search for patchlevel.h and change python version appropriately
    - Add the following code to cvisualmodule.cpp around line 28
        PyObject *boost::python::detail::current_scope;
    - Install numpy python with PIP and WHEEL
    - This is really important
        libboost_python3-vc90-mt-s-1_43.lib (and then change the name in win_libs to libboost_python-vc90-mt-s-1_43.lib)

6. Download the Numpy installer from [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy), making sure to download the last one in the list, which should be for Python 3.4.+ and a 64-bit machine.

7. In the VPython sources, find the vpython-config.h file and comment the line `#define isnan _isnan`
