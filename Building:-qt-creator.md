# Building: Qt Creator

This tutorial assumes you have read [[Obtaining the Source Code]] beforehand.

### Steps

1. Open the project file "CMakeLists.txt" that can be found on the DUNE's root folder.

2. Build your project - CMake Wizard:

* Create a dedicated folder for your Qt build location/workspace. Press "Next".
* Run Cmake after choosing the right architecture of your system (x86 or x64) in the "Generator" combo box. This will generate the GNU MakeFiles.

3. Whenever you to compile press "build" on the bottom left corner.  

### Helpful Information

* Qt Creator supports CMake configuration files, which are broadly used on DUNE.
* Don't edit the CMakeList.txt files if you don't know what you are doing.