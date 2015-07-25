##Admin-Autobot


###What is it
It is a simple and configurable solution for executing Shell commands on [Unix|Linux] boxes, in a fixed schedule. This helps in executing a set of conditions on a group of servers. It uses existing SSH library [Ganymed SSH2 for Java](http://www.ganymed.ethz.ch/ssh2/) by [ETH Zurich](https://www.ethz.ch/de.html) for connecting to these boxes. 

###What it does
+ Disk usage monitoring
+ Processor usage monitoring
+ Process monitoring
+ Log Monitoring
+ anything You can think of... 

###How it reports
It logs all the console output from all these servers in a temporary log file, along with the timestamp of execution of those commands on these servers. Either you can use this temporary log file for creating your own reports; or use the helper reporting module, and customize reports. 

###What next
You can either check our [usage guide](../Usage-Guide) for configuring and using this service as an end user or check our [developer guide](../Developer-Guide) for understanding on customizing the logging and reporting modules for fit your needs. 

###Contributions
I would love if you can contribute to this project, either by adding features or [resolving|reporting] issues or in any other form. One and all are welcome to contribute in every way they can, keep coding and have fun. 