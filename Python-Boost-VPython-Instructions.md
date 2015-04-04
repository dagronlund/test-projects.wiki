The following instructions were done using a Windows 8.1 64-bit machine, with Python 3.4.2/3.4.3 and Boost 1.5.7. The three major steps that were followed were to build Python's debugging version from sources, build Boost around them, and then build VPython using the boost libraries. The objective is to create a packaged VPython library that runs Python 3+ on a windows machine and can be easily integrated into any Python installation, especially for use with a full IDE. The relevant information for these instructions was collected from a number of sites, most of which should be listed below.

[http://www.mantidproject.org/Building_Boost_Python](http://www.mantidproject.org/Building_Boost_Python)

1. Go to the latest stable Python 3.+ release from [here](https://www.python.org/downloads/release) and choose the g-zipped source tarball.
2. After extracting the files in the archive... 