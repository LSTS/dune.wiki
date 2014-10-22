# Installing Prerequisites

## Required Software

* CMake v2.6.0 or greater.

Linux: ``sudo apt-get install cmake``

Windows: http://www.cmake.org/files/v2.8/cmake-2.8.7-win32-x86.exe

* GNU Make or other POSIX Make.

Linux: ``sudo apt-get install make``

Windows:

1. MinGW GCC: Read "[How to Install MinGW](https://www3.ntu.edu.sg/home/ehchua/programming/howto/Cygwin_HowTo.html#mingw)".

2. Cygwin GCC: Read "[How to Install Cygwin](https://www3.ntu.edu.sg/home/ehchua/programming/howto/Cygwin_HowTo.html#cygwin)". Make sure that you select "gcc", "g++", "gdb", and "make" packages under the "Devel" (Development) category - these packages are not part of the default installation.

* ISO C++ 98 compliant compiler.

Linux: ``sudo apt-get install g++``

Windows: MinGW GCC (above), Cygwin GCC (above), Visual Studio, Dev-C++ (http://www.bloodshed.net/devcpp.html)

## Optional Software:

* Python: used to (re)generate IMC source files.

Linux: ``sudo apt-get install python``

Windows: https://www.python.org/downloads/

* Doxygen: used to generate documentation.

Linux: ``sudo apt-get install doxygen``

Windows: http://www.stack.nl/~dimitri/doxygen/download.html#srcbin
