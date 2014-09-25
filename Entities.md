## DUNE: Entities

### The concept of Entity and IMC addressing

In IMC there is a notion of _Entity_, an abstract submodule of a _System_. Entities are abstract, and can range from being pieces of software (a _Task_, a piece of code within that _Task_), to sensors and actuators (a motor, a pressure sensor).

The IMC addressing scheme comprises two levels, the _System_ level and the _Entity_ level. The _System_ level determines from which system a message comes from, and to which it is destined. A _System_ is generally either a DUNE instance or a CCU instance (Neptus or ACCU). The _Entity_ level, on the other hand, allows for subdivision inside each System.

Every IMC message has two fields that define the _System_ and _Entity_ where it originated, and another two that define its destination. It should be noted that the destination fields are just indicative, as an _Entity_ **may chose** to subscribe and listen to messages that aren't destined to it.

### Labels and Id's

Each _entity_ has a unique name, which in this case is called a _label_. In order to reduce the overhead, each _entity_ also has a unique integer associated with it, which is called the _id_. It is this _id_ that is used in the IMC messages to identify the source and destination entity.

### The Entity classes

As stated before, an _Entity_ is an abstract IMC "thing". Still, its behaviors must be implemented somewhere, and that place is generally inside a particular Task (to be more specific, the _Entity_ classes must be "owned" by an `Tasks::AbstractTask` instance).

The classes in `DUNE::Entities` are meant to make it easier to implement those behaviors, and its use will be described shortly.

### The BasicEntity class

The class `Entities::BasicEntity` represents the most basic type of _Entity_, and helps implementing its most basic behaviors:
* sending the `IMC::EntityInfo` messages whenever necessary.
* replying to the `IMC::QueryEntityInfo` message.
* sending and replying to other IMC messages (with the correct _entity id_).

