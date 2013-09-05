Create prodcon.ini file in DH>/etc/development/Tutorials folder. In this folder include the contents as given below


**Modifying the prodcon.ini file as**
````
[Tutorials.TempProd/P1]
Enabled = Always
Entity Label = Producer1
Temperature = 37

[Tutorials.TempProd/P2]
Enabled = Always
Entity Label = Producer2
Temperature = 45

[Tutorials.TempCons]
Enabled = Always
Entity Label = Consumer
Target Producer = Producer1

[Transports.Logging]
Enabled = Always
Entity Label = Logger
Transports = Temperature
````
When we execute the prodcon.ini in the build directory, then the output can be seen as