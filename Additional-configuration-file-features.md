### (Under Construction)

This page assumes you are familiar with the basics of a configuration file, as described in the other examples. 

### What must each task provide

Each task must provide an Entity Label and Enabled setting. 

```
# This task will be active in the Simulation and HIL profile
[SimulationSupervisor]
Enabled      = Simulation, Simulation/Hardware
Entity Label = Simulation Supervisor
```

"Enabled" can eiter be set to Never, Always or to a profile like Simulation or Hardware. It can also be set to several profiles, like above. 

### Creating custom profiles
Sometimes, it might be useful to create additional profiles than the default Simulation and Hardware profiles. This can easily be done in a configuration file like this: 

myConfig.ini:
```
[Profiles]
SimulationRC = Special simulation mode where some hardware are used for user input

[RCInput]
Enabled      = SimulationRC
Entity Label = RC user input
```
Dune can now be started with
`./dune -c myConfig -p SimulationRC`


#### Manually Eneble a task
Even though a task is set to `Enabled = Never`, it might still me activated from within the code. 

#### Update parameters online
