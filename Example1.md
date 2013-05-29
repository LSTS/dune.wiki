## Under Development (Do Not Use, Not Finished)
This is a simple example on how to create tasks in DUNE.
There are two parts in this exercise:
* [Understand how to create tasks](https://github.com/LSTS/dune/wiki/How-to-create-tasks)
* Create simple tasks to produce a variable (representing some sensor input), consume a variable (representing functions that use the sensor input), and binding these two (produce and consume) tasks for a meaningful interaction.
 
We will use temperature value for producing and consuming tasks. 
* [Producer Task](https://github.com/LSTS/dune/wiki/producerTask): will create a static variable "temperature" and set a value for it then it will be send as an IMC message.
* Consumer task: will keep searching in the BUS for the variable "temperature" and print it on the screen.
* ini file: where we set the instructions for DUNE, for testing our tasks.
 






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