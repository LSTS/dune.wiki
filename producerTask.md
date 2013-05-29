We will create a task that will produce temperature value.

First we will create a task using the [dune_create_task script](https://github.com/LSTS/dune/wiki/How-to-create-tasks). Execute the following command

``DH> python programs/scripts/dune-create-task.py . DuneAuthor TempProd``


This will create TempProd task that produces temperature value. This value is dispatched to the message bus. For this, open the DH>src/TempProd/Task.cpp  and paste the following code for the main loop

``
 //! Main loop.

    void

    onMain(void)
    {

      IMC::Temperature msg;

	msg.value = 20;

      while (!stopping())

      {

	msg.value = msg.value + 1;	

        dispatch(msg);

        Delay::wait(1.0);

      }

    }

``