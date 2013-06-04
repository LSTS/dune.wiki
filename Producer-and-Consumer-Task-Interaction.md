We will now show how to bind [Producer Task](https://github.com/LSTS/dune/wiki/producerTask) and [Consumer Task](https://github.com/LSTS/dune/wiki/consumerTask),  where the consumer task will take the temperature value and display it on the screen.

For producer and consumer tasks to interact, each must know the existence of the other task. For this, we will edit the individual .ini files.

**Modifying the producer.ini file as**
````
[Include ../../common/transports.ini]

[General]
Vehicle                                 = producer

[IMC Addresses]
producer                                = 0x0201

[Tutorials.TempProd]
Enabled = Always
Entity Label = Producer

[Transports.Logging]
Enabled = Always
Entity Label = Logger
Transports = Temperature

[Transports.UDP]
Enabled = Always
Entity Label = UDP
Transports = Temperature
Announce Service = true
Local Port = 6970
Static Destinations = 127.0.0.1:6969
````
where 
````
[General] -> some general characteristics of the task
Vehicle     = producer -> The name of the node in the network

[IMC Addresses] -> for including the address of the node
producer    = 0x0201  -> The address of the node in the IMC address. The address must be hard coded.

[Transports.UDP] -> The task is producing and dumping into the message bus, for other tasks to know where should they listen
Enabled = Always 
Entity Label = UDP
Transports = Temperature -> Describes the type of entity it transports
Announce Service = true  -> To discover producer node, it should announce and hence it is true
Local Port = 6970        -> where the producer is listening 
Static Destinations = 127.0.0.1:6969 -> This is the IP address of the host and the port to which the task produces the message.
````
after modifying, you should execute make in the build folder. Then execute the producer.ini file using the command given in the [producer task](https://github.com/LSTS/dune/wiki/producerTask). You can see that the Transports.UDP tasks is executed and the kind of messages shown on the screen are
````
[2013/06/04 16:25:33] - MSG [Transports.UDP] >> starting
[2013/06/04 16:25:33] - MSG [Transports.UDP] >> listening on port 6970
````
After modifying the producer task, we will now modify the consumer task .ini file to discover the producer task. 

**Modifying the consumer task**
Edit the consumer.ini file as
````
[Include ../../common/transports.ini]

[General]
Vehicle                                 = consumer

[IMC Addresses]
consumer                                = 0x0202

[Tutorials.TempConsume]
Enabled = Always
Entity Label = Consumer

[Transports.Logging]
Enabled = Always
Entity Label = Logger
Transports = Temperature

[Transports.UDP]
Enabled = Always
Entity Label = UDP
Transports = Temperature
Announce Service = true
Local Port = 6969
Static Destinations = 127.0.0.1:6970
````
The description of the consumer task is the same as that of the producer task. After modifying the consumer.ini time, run the file using the command as given in the [consumer task](https://github.com/LSTS/dune/wiki/producerTask). When you execute you can see message like
````
[2013/06/04 16:36:46] - MSG [Transports.UDP] >> starting
[2013/06/04 16:36:46] - MSG [Transports.UDP] >> listening on port 6969
[2013/06/04 16:36:55] - MSG [Transports.Discovery] >> new node within range 'producer' / 513 / 127.0.0.1
````
In the producer console assuming that the producer task is still running, you will see
````
[2013/06/04 16:36:46] - MSG [Transports.Discovery] >> new node within range 'consumer' / 65535 / 127.0.0.1
````
This shows that the tasks are able to discover each other. Now the consumer task will discover the producer task and prints the value. For this, we need to edit the Task.cpp files in the producer and consumer directories and include announce methods. The producer Task.cpp is given [here](https://github.com/LSTS/dune/wiki/pTask.cpp) and that of consumer is given [here](https://github.com/LSTS/dune/wiki/cTask.cpp).
 
**Alternative**

Instead of using 2 .ini files for the consumer and producer then we do not need task announcement. Thereby, we the content followed by [Transports.UDP] can be removed.