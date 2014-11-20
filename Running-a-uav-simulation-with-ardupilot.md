# Ardupilot

First download the ardupilot source code from diydrones:

	$ git clone git://github.com/diydrones/ardupilot.git

then go into the ArduPlane dir:

	$ cd ardupilot/ArduPlane

and configure compilation:

	$ make configure

then you can compile (requires awk: sudo apt-get install gawk):

	$ make sitl

This will create a directory ArduPlane.build in:

	$ /tmp/

Copy that directory to a location of your choice.
Now, to run the simulated ArduPilot, enter the ArduPlane.build directory you just copied and:

	$ ./ArduPlane.elf

This will start the guidance and mission simulation, but not the dynamics, for that you will need JSBSim.
It should say that is waiting for a TCP connection on port 5760.

# JSBSim

Start by downloading the source code:

	$ git clone https://github.com/tridge/jsbsim.git

Move into the directory and then follow the compilation instructions in the README file:

	$ ./autogen.sh

Then :

	$ ./configure

This will check your system platform, compiler and other local
configuration variables needed to build JSBSim, and generates the
necessary Makefiles.
Next :

	$ make

This will create a JSBSim executable in the src/ folder inside the JSBsim folder.
Then:

	$ ./autogen.sh --enable-libraries

Then:

	$ sudo make install

And finally create a symbolic link:

	$ sudo ln -s /path/to/jsbsim/src/JSBSim /usr/local/bin/JSBSim

To start the simulation go to the jsbsim folder inside ardupilot code directory:

	$ ardupilot/Tools/autotest/jsbsim

then you can run the simulation (requires python-pexpect):

	$ ./runsim.py --home=-35.362938,149.165085,50,0 --script=jsbsim/rascal_test.xml

you can change the coordinates (lat,lon,height,heading) to any you like.
The height you input is considered the ground height, and the UAV always starts on the ground.

Wait for the output from jsbsim to stabilize.

# ArduPilot Mission Planner

Download the latest Mission Planner from: https://code.google.com/p/ardupilot-mega/downloads/ and unzip.

To run APM Mission Planner under Linux you must have mono installed, then:

	$ mono ArdupilotMegaPlanner10.exe

Once it starts, change the connection to TCP and press connect.
Input the correct IP and Port (as given by Arduplane).
After it connects Arduplane should say that a client connected and offers another port for TCP connection (5762).

Create a take-off plan:
Take-off
Loiter after it

Change the ArduPilot to Auto on the main view.
This should get the plane in the air.
If you crash it, restart the JSBSim and Arduplane simulations.

# MAVProxy

An alternative to AP Mission Planner is MAVProxy, a command line GCS.
It is much lighter on CPU and memory usage, so it might be a good idea to use it instead.
Read about it here: http://tridge.github.io/MAVProxy/

# Ardupilot parameters

In order to have a working simulator, Ardupilot's tuning parameters must match the simulated model.
You can find those parameters in ardupilot/Tools/autotest/ArduPlane.parm, load these parameters using Mission Planner or MAVProxy.

# DUNE

To run the Ardupilot interface you can use the x8-00 configuration, just change the IP address accordingly (127.0.0.1 if you are running ArduPilot on the same machine) and the port to the one it was made available after Mission Planner connected.

	$ ./dune -c x8-00 -p Simulation

Now you can send plans to the vehicle.