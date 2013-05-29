## Under Development (Do Not Use, Not Finished)
This is a simple example on how to create tasks in DUNE.
There are two parts in this exercise:
* Understand how to create tasks
* Create simple tasks to produce a variable (representing some sensor input), consume a variable (representing functions that use the sensor input), and binding these two (produce and consume) tasks for a meaningful interaction.
 
* Producer: will create a static variable "temperature" and set a value for it then it will be send as an IMC message.
* Consumer: will keep searching in the BUS for the variable "temperature" and print it on the screen.
* ini file: where we set the instructions for DUNE, for testing our tasks.
 
## Creating Tasks
Assume DH> = $home/dune
### Producer
First, we start by creating the simple HelloWorld task. The general structure of creating a task is 

` 
DH> python programs/scripts/dune-create-task.py DH> AuthorName NameOfTheTask
`


where, executing the python script 'dune-create-task.py' located in the DH>programs/scripts will create a task with task name "NameOfTheTask" in the Dune home directory (DH>). The AuthorName is to identify the author who is creating the task. The task will be created in the source directory DH>src/

For example, executing the following command  
`
DH> python programs/scripts/dune-create-task.py . DuneAuthor HelloWorld
`

will generate the output

`
Created DUNE task in './src/HelloWorld'
`

Then, open the file _DH>/src/HelloWorld/Task.cpp_ in a text editor and you can see the task template as


```
namespace HelloWorld
{
  using DUNE_NAMESPACES;
  struct Task: public DUNE::Tasks::Task
  {
    //! Constructor.
    //! @param[in] name task name.
    //! @param[in] ctx context.
    Task(const std::string& name, Tasks::Context& ctx):
      DUNE::Tasks::Task(name, ctx)
    {
    }
    //! Update internal state with new parameter values.
    void
    onUpdateParameters(void)
    {
    }
    //! Reserve entity identifiers.
    void
    onEntityReservation(void)
    {
    }
    //! Resolve entity names.
    void
    onEntityResolution(void)
    {
    }
    //! Acquire resources.
    void
    onResourceAcquisition(void)
    {
    }

    //! Initialize resources.
    void
    onResourceInitialization(void)
    {
    }

    //! Release resources.
    void
    onResourceRelease(void)
    {
    }

    //! Main loop.
    void
    onMain(void)
    {
      while (!stopping())
      {
        waitForMessages(1.0);
      }
    }
  };
}

DUNE_TASK

```






 and copy the following code
```sh
#include <DUNE/DUNE.hpp>

namespace Workshop
{
  namespace Producer
  {
    using DUNE_NAMESPACES;

    struct Task: public DUNE::Tasks::Periodic
    {
      Task(const std::string& name, Tasks::Context& ctx):
        DUNE::Tasks::Periodic(name, ctx)
      {
      }

      void
      onUpdateParameters(void)
      {
      }

      void
      onEntityReservation(void)
      {
      }

      void
      onEntityResolution(void)
      {
      }

      void
      onResourceAcquisition(void)
      {
      }

      void
      onResourceInitialization(void)
      {
      }

      void
      onResourceRelease(void)
      {
      }

      void
      task(void)
      {
        IMC::Temperature temperature;
        temperature.setSourceEntity(getEntityId());
        temperature.value = 45.0;
        dispatch(temperature);
      }
    };
  }
}

DUNE_TASK
```

### Consumer
In the same way, we create the task by
```sh
./dune-create-task -p ../dune/src -o 'Ricardo Martins' -t Workshop -n
Consumer
```
Again we copy the following code in a text editor
```sh
#include <DUNE/DUNE.hpp>

namespace Workshop
{
  namespace Consumer
  {
    using DUNE_NAMESPACES;

    struct Task: public DUNE::Tasks::Task
    {
      Task(const std::string& name, Tasks::Context& ctx):
        DUNE::Tasks::Task(name, ctx)
      {
        bind<IMC::Temperature>(this);
      }

      void
      onUpdateParameters(void)
      {
      }

      void
      onEntityReservation(void)
      {
      }

      void
      onEntityResolution(void)
      {
      }

      void
      onResourceAcquisition(void)
      {
      }

      void
      onResourceInitialization(void)
      {
      }

      void
      onResourceRelease(void)
      {
      }

      void
      consume(const IMC::Temperature* msg)
      {
        inf("temperature is %f", msg->value);
      }

      void
      onMain(void)
      {
        while (!stopping())
        {
          waitForMessages(1.0);
        }
      }
    };
  }
}

DUNE_TASK
```
### Compiling
Because we changed the files, we have to rebuild the list of tasks before compiling
```sh
make rebuild_chache
```
Now, we can compile
```sh
make
```
## Testing
Create the file ../dune/etc/development/workshop.ini which has the following lines
```sh
[Include ../common/transports.ini]

[Workshop.Producer]
Enabled = Always
Entity Label = Producer

[Workshop.Consumer]
Enabled = Always
Entity Label = Consumer

[Transports.Logging]
Enabled = Always
Entity Label = Logger
Transports = Temperature
```
then run 
```sh
./dune –c development/workshop
```