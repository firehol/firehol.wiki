FireQOS is a method to configure traffic shaping on Linux.

It has the following features:

- a very simple language to express traffic shaping
- shapes traffic on the output of every interface you wish
- shapes traffic on the input (!) of every interface you wish
- it has its own packet matching mechanism to classify packets, but you can also use iptables CLASSIFY targets

***

## Using FireQOS
FireQOS reads its configuration from /etc/firehol/fireqos.conf

The following command line options are available:

* **start**, to activate shaping on all interfaces, as given in the configuration file
* **stop**, to remove all shaping from all interfaces
* **debug**, like **start** but it also prints all the **tc** commands it executes
* **status name**, where **name** is the name of an interface, as defined in the configuration file, to show the shaped traffic in realtime

***

## FireQOS configuration
Save your configuration in /etc/firehol/fireqos.conf

It is shell script file (you can write loops or whatever Linux shell accepts is such files) with the following special commands:

* **interface** <device> <name> <direction> [optional class parameters]
 * **device** is the device to apply shaping to (e.g. eth0, ppp1, etc)
 * **name** is the name you want to give (anything, just a single word). This is only used for getting status information later
 * **direction** is either the word **input**, or **output**
 * the **rate** option in the class parameters is required for interfaces (see bellow for the definition of parameters)

 example:
```sh
interface eth0 lan-in input rate 1Gbit
```
 this creates an input policy on eth0, capable of delivering up to 1Gbit of traffic.

* **class** <name> [optional class parameters]

 The sequence that classes appear in the configuration, defines their priority. The first class is the most important one, that will (unless otherwise limited) get all available bandwidth, if it needs to. The second one is less important than the first, the third is even less important than the second, etc.
 The idea is very simple: just put the classes in the order of importance to you.

 * **name** is the name you want to give it and is used only for displaying status information about it
 * the following optional class parameters are inherited from interfaces: **ceil**, **burst**, **cburst**, **quantum**, **governor**. All other optional rule parameters are not inherited.

* **match** [optional match parameters]

### optional class parameters
The following options can be given to both interfaces and classes.

* **rate <speed>** or **commit <speed>** or **min <speed>**

### optional match parameters


