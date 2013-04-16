# Eclipse Quick Startup Guide (Eclipse IDE and Ubuntu Linux)

## Install Required Software

Before running this command make sure you activate software
repository for Ubuntu partners (required for sun-java-jdk). For this
edit the software repositories from within synaptic or settings
panel.

```
$ sudo apt-get install subversion cmake sun-java-sdk eclipse-cdt
```

## Clone DUNE

Create a directory for the sources and clone latest version from
Github.

```
$ mkdir dune
$ cd dune
$ git clone git://github.com/LSTS/dune.git
```

## Compile and test DUNE

Run cmake in a separate "build" folder. Unix makefiles will be
generated for you machine, so that from this build folder you can
compile DUNE using make. Also an eclipse-compatible project is
created in the build folder.

After correct compilation, you can run a DUNE simulator by running
the command "./dune -c <config> -p <profile>"

```
$ cd ~/dune/
$ mkdir build
$ cd build
$ cmake -G "Eclipse CDT4 – Unix Makefiles" ../trunk
$ make
$ ./dune -c lauv-seacon-1 -p Simulation
```

## Use eclipse to develop for DUNE

Start the eclipse IDE and import "An existing project into
workspace". Select the folder ~/dune/build.  In eclipse, right-click
the project and select "build project" whenever you want to recompile.
