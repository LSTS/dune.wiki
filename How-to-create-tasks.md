Assume DH> = $home/dune

First, we start by creating the simple HelloWorld task. The general structure of creating a task is 

` 
DH> python programs/scripts/dune-create-task.py DH> AuthorName NameOfTheTask
`


where, executing the python script 'dune-create-task.py' located in the DH>programs/scripts will create a task with task name "NameOfTheTask" in the Dune home directory (DH>). The AuthorName is to identify the author who is creating the task. The task will be created in the source directory DH>src/

For example, executing the following command  
`
DH> python programs/scripts/dune-create-task.py DH> DuneAuthor HelloWorld
`

will generate the output

`
Created DUNE task in './src/HelloWorld'
`

Then, open the file _DH>/src/HelloWorld/Task.cpp_ in a text editor and you can see the [task template](https://github.com/LSTS/dune/wiki/taskTemplate).

Usually we create a task in a specific context, as _Maneuver_, _Control_, or _Simulators_.
Let us create a task to track a beacon as a maneuver, i.e., as a task in the _Maneuver_ context:

`
DH> python programs/scripts/dune-create-task.py DH> "John Doe" Maneuver/BeaconTrack
`

[Example1 main page] (https://github.com/LSTS/dune/wiki/Example1)  
[Next section: ProducerTask] (https://github.com/LSTS/dune/wiki/ProducerTask)