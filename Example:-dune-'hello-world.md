# Under Development 
# Under Development 
This is a simple example on how to create tasks in DUNE.
There are three parts in in this exercise:
* Producer: will create a static variable "temperature" and set a value for it then it will be send to the BUS.
* Consumer: will keep searching in the BUS for the variable "temperature" and print it on the screen.
* ini file: where we set the instructions for DUNE.
 

## Producer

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

## Consumer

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

## ini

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