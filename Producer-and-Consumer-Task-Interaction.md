We will now show how to bind [Producer Task](https://github.com/LSTS/dune/wiki/producerTask) and [Consumer Task](https://github.com/LSTS/dune/wiki/consumerTask),  where the consumer task will take the temperature value and display it on the screen.

For producer and consumer tasks to interact, each must know the existence of the other task. For this, we will edit the individual .ini files.

# Modifying the producer.ini file as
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


