We will create a task that will pull the temperature value then send it to the BUS.

First we will create a task using the [dune_create_task script](https://github.com/LSTS/dune/wiki/How-to-create-tasks). Execute the following command

``DH> python programs/scripts/dune-create-task.py . DuneAuthor Tutorials/TempProd``


This will create TempProd task. Open the DH>src/Tutorials/TempProd/Task.cpp and write the following code.









