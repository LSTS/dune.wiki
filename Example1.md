## Under Development (Do Not Use, Not Finished)
This is a simple example on how to create tasks in DUNE.
There are two parts in this exercise:
* [Understand how to create tasks](https://github.com/LSTS/dune/wiki/How-to-create-tasks)
* Create simple tasks to produce a variable (representing some sensor input), consume a variable (representing functions that use the sensor input), and binding these two (produce and consume) tasks for a meaningful interaction.
 
We will use temperature value for producing and consuming tasks. 
* [Producer Task](https://github.com/LSTS/dune/wiki/producerTask): will create a static variable "temperature" and set a value for it then it will be send as an IMC message.
* [Consumer Task](https://github.com/LSTS/dune/wiki/ConsumerTask): will keep searching in the BUS for the variable "temperature" and print it on the screen.
* ini file: where we set the instructions for DUNE, for testing our tasks.
 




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