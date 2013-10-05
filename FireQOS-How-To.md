1. If you are using a DSL technology, set the right overhead. This will allow the Linux kernel to know how to calculate the exact bandwidth the traffic is using on your link. Without proper overheads calculation, there is no way to get it right. Example:
```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
```

2. Put all your classes in the order of importance to you. Don't be afraid that the high priority classes will monopolize all available traffic. Do not add rate or ceiling at the moment. We will fix that later. 

 Example:
```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
    class voip
    class realtime
    class servers
    class clients
```



 - Do not assign a max/ceil value to classes. Leave them use all the available bandwidth.
 - Put all classes in the order of importance to you. Don't be afraid that the high priority classes will monopolize all available traffic. We will fix that later. Example:
```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
```
 - Commit some traffic to each class. To decide which traffic commit to each, think like this: Lets say that all classes need to use all the available bandwidth. Every single class wants all the bandwidth there is. How the traffic should be distributed among them? Use percentages if possible.
 - 

