In this task, we will consume the temperature value produced in the [producer task](https://github.com/LSTS/dune/wiki/producerTask). We will first create a consume task. For this, execute the following command

``DH> python programs/scripts/dune-create-task.py . DuneAuthor TempConsm``


This will create TempConsm task. To use the temperature value produced by the [producer task](https://github.com/LSTS/dune/wiki/producerTask) we need for first bind the message from IMC and write a consume method.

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



