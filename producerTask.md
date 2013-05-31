We will create a task that will produce temperature value.

First we will create a task using the [dune_create_task script](https://github.com/LSTS/dune/wiki/How-to-create-tasks). Execute the following command

``DH> python programs/scripts/dune-create-task.py . DuneAuthor TempProd``


This will create TempProd task that produces temperature value. This value is dispatched to the message bus. For this, open the DH>src/TempProd/Task.cpp  and paste the following code for the main loop

    void
    onMain(void)
    {
      IMC::Temperature msg; // use temperature message from IMC 
	msg.value = 20;     // Initialize the temperature value.
      while (!stopping())
      {
	msg.value = msg.value + 1;    // increment the value just to see the output	
        dispatch(msg);                // Dispatch the value to the message bus
        Delay::wait(1.0);             // Wait doing nothing.
      }
    }

The above snippet will produce a temperature value and dispatch to the message bus. Now, we will use this message in the [consume task](https://github.com/LSTS/dune/wiki/ConsumerTask).

## Compiling the producer task
In order to compile the producer task, go to the build folder where dune was build and execute make rebuild_cache command. 

````
cd DH>/build
DH>/build$ make rebuild_cache
DH>/build$ make
````
This will compile and build the producer task.


