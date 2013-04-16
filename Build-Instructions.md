# Build Instructions

## Required Software:

* CMake v2.6.0 or greater.

* GNU Make or other POSIX Make.

* ISO C++ 98 compliant compiler.

## Optional Software:

* Python interpreter: used to (re)generate IMC source files.

* Doxygen: used to generate documentation.

## Unix

DUNE uses CMake as its building system, the only supported build
method is to configure and compile the source in a dedicated
directory.

Creating the build tree

```
$ mkdir dune-build
```

Configuring default build system

```
$ cd dune-build
$ cmake PATH_TO_DUNE
```

Configuring build system for cross compilation

```
$ cd dune-build
$ cmake -DCROSS=PATH_TO_CROSS_COMPILER PATH_TO_DUNE
```

Building (systems with GNU Make)

```
$ make
```

Recreating automatically generated IMC source files

```
$ make imc
```
