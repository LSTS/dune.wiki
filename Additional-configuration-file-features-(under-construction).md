This page assumes you are familiar with the basics of a configuration file, as described in the other examples. 

## What must each task provide
Each task must provide an Entity Label and Enabled setting. 

# Using the Enabled setting
"Enababled" can eiter be set to Never, Always or to a profile like Simulation or Hardware. It can also be set to several profiles, for instance:

```
# This task will be active in the Simulation and HIL profile
[myTask]
Enabled   = Simulation, Simulation/Hardware
```

# Manually 