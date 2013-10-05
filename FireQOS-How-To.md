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
    class vpn
    class servers
    class clients
```
 I use something like the above

3. Commit some traffic to each class. To decide how much traffic to commit to each one, think like this: **Lets assume that all classes need to use all the available bandwidth**. Every single class wants all the bandwidth there is. Under this extreme case, how you would like to distribute the available bandwidth among them? Use percentages if possible.
```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
    class voip commit 100kbit # 100kbit is 3 concurrent calls
    class realtime commit 20%
    class vpn commit 20%
    class servers commit 20%
    class clients commit 30%
```



