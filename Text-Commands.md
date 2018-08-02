# Introduction
The **Autonomy.TextActions** DUNE task supports processing of text commands that can be received over SMS, Iridium or any other compatible transport.

The vehicle will _try_ to reply to all command received with a response. However if it dives as a consequence of the command or if GSM fails, the response might not be delivered to the user.

## ABORT
This command aborts the execution of any ongoing plan. It received no arguments.

## INFO
Retrieve information about plan being executed. It receives no arguments and responses can be one of the following:
* ```Vehicle is ready.```: Vehicle is ready to execute its first plan.
* ```Initializing <plan_id>.```: Vehicle is in calibration mode, starting a plan.
* ```Executing <plan_id> / <man_id>. ETA: <eta in seconds> (<progress>%)```: Vehicle is currently executing a plan.
* ```Finished <plan_id>.```: Vehicle has finished executing a plan successfully.
* ```Failed to exec <plan_id>: <reason>```: Vehicle has failed to execute its plan.

## ERRORS
Retrieve a simple vehicle diagnostic. It receives no arguments and responses can be one of the following:
* ```Vehicle has no reported errors.```
* ```Errors: <entities_in_error>```: Listing all entities that present errors.

## START
Order execution of a plan already in the Plan Database of the vehicle. It receives, as its sole argument the name of the plan to be executed.

Example:
 *  ```start plan1```, to which the vehicle should reply ```Started execution of plan1```.