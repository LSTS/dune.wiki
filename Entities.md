## DUNE: Entities

### The concept of Entity and IMC addressing

In IMC there is a notion of _Entity_, an abstract submodule of a _System_. Entities are abstract, and can range from being pieces of software (a _Task_, a piece of code within that _Task_), to sensors and actuators (a motor, a pressure sensor).

The IMC addressing scheme comprises two levels, the _System_ level and the _Entity_ level. The _System_ level determines from which system a message comes from, and to which it is destined. A _System_ is generally either a DUNE instance or a CCU instance (Neptus or ACCU). The _Entity_ level, on the other hand, allows for subdivision inside each System.

Every IMC message has two fields that define the _System_ and _Entity_ where it originated, and another two that define its destination. It should be noted that the destination fields are just indicative, as an _Entity_ **may chose** to subscribe and listen to messages that aren't destined to it.

