### FireQOS Tutorial

Keep in mind that, unlike FireHOL, FireQOS requires from you to define INPUT and OUTPUT of interfaces separately. So for just one interface, lets say `eth0`, you will have to define two interfaces in FireQOS: one `input` (traffic coming in) and one `output` (traffic going out). You are free to configure each of them in a completely independent way.

In this tutorial, all comments I make are about `input`. At the end however I have the complete configuration for both `input` and `output`.

1. If you are using a DSL technology, set the right linklayer. This will allow the Linux kernel know the overheads applied by your modem/router and calculate the exact bandwidth the traffic is using on your link. If you use an ATM based internet connection (like DSL), without proper overheads calculation, there is no way to get it right. Example:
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
 I use something like the above, but you can define whatever you imagine and use. Keep in mind that for all classes you define, you must know how you can match their traffic, how you can identify their packets among all others. We will see this later.

3. Commit some traffic to each class. To decide how much traffic to commit to each one, think like this: **Lets assume that all classes need to use all the available bandwidth**. Every single class wants all the bandwidth there is. Under this extreme case, how you would like to distribute the available bandwidth among them? Use percentages if possible.
```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
    class voip commit 100kbit     # <<< 100kbit is 3 concurrent calls with g.729
    class realtime commit 30%     # <<< 30% of the interface rate
    class vpn commit 30%          # <<< 30% of the interface rate
    class servers commit 20%      # <<< 20% of the interface rate
    class clients commit 10%      # <<< 10% of the interface rate
```
If you overbook the available traffic, FireQOS will print a warning. If you do not overbook the interface traffic, the committed rate of each class, is really committed. Each class will always get exactly the specified rate when it needs it, no matter what the other classes are doing.

 Lets now consider what will happen if the link has bandwidth available. Lets say that all classes are using half their committed rate. So the link is about 50% utilized.
  - Case 1: Class `clients` wants more bandwidth, lets say because of a download. It will get all the bandwidth not used by any other class (spare bandwidth). So, in our example, since 50% of the bandwidth is available, class `clients` will get 50% of the total bandwidth, exceeding its committed rate.
  - Case 2: While class `clients` is using all the spare bandwidth (10% that is committed to it + 40% spare = 50% of the total interface bandwidth), your VPN starts a file transfer too. Immediately, two things happen: a) class `vpn` is shaped to its committed rate (30%), getting this traffic from class `clients` that was temporarily using because it was available. At this point all classes are using 50% of their traffic, except `vpn` that is using 30% (all its committed rate) and `clients` that is using 20% (10% of its committed and 10% spare). b) Instantly, the linux kernel realizes that `vpn` needs more bandwidth. Since `vpn` has a higher priority than `clients`, it shapes class `clients` to its committed rate (10%) and the other 10% that is now spare bandwidth, is allocated to class `vpn`. So `vpn` is now at 40% (30% committed + 10% spare) and `clients` is at 10% (its committed rate).
  - Case 3: A few seconds later, my VPN file transfer completes, but the web download on the `clients` class is still downloading. The linux kernel sees that, and restores all spare bandwidth back to the `clients` class.

 In other words: **all spare bandwidth is given to the highest priority class that needs it**. At the same time, if a class needs capacity within its committed rate, this is not spare bandwidth and will be allocated to the class it is committed to.

 FireQOS allows you to setup another mode, where the spare bandwidth is spread among classes, proportionaly (each class that needs more bandwidth than its committed rate, will get a percentage of the spare bandwidth, analogous to the committed rate they have). To do it, just add the same `prio` to the classes you need to spread bandwidth. You can even group classes together. For example, to spread bandwidth between voip and realtime, just give `prio 1` to both. Then to group classes vpn and servers give them both `prio 2`.

 Personaly, I prefer to give all spare bandwidth to the highest priority class. This policy gives the filling that the link is always idle; when you perform an important task, you will get all the spare bandwidth there is.

### Shaping Input

FireQOS can setup classfull traffic shapping in both directions, both INPUT and OUTPUT.

We all know that classfull QoS can only be applied to the output of an interface. How does FireQOS apply classfull traffic shaping on the INPUT of an interface?

FireQOS utilizes Linux kernel magic. Modern Linux kernels have a special device called [IFB](http://www.linuxfoundation.org/collaborate/workgroups/networking/ifb). These devices are completely transparent and they can be used to get incoming traffic from a real interface, providing you with the ability to shape this traffic on their virtual output. It sounds complicated. It is not. IFB devices do not interfere with routing or firewallling and they do not require any change other than the above. FireQOS handles everything about IFB devices for you. They are there, but you can ignore them.

When shaping incoming traffic, FireQOS will shape the incoming packets much like it does for outgoing traffic. However there is a little difference. When your link is 100% in the inbound (100% download), new incoming sockets will briefly fill the queues of the previous router in you path. This cannot be avoided. Once a few of these packets arrive at FireQOS, the classes will be recalculated and shaped accordingly. During this process the previous router in your path will be de-queued. If you are in the middle of a voip call, you may hear a little glitch when this happens, because the parent router may drop a few voip packets when its queues are full.

To minimize the time needed to dequeue the previous router, you should not use all the incoming bandwidth. If you give 90% of the bandwidth as the `rate` at the interface definition, there will be enough bandwidth for FireQOS to learn quickly there is new traffic comming in and shape the traffic faster to the desired rate for the parent router to be dequeued. VoIP will still have glitches, but they will be a lot less annoying.

If you are too aggreesive in torrents and you care about VoIP quality a lot, you should lower the incoming rate of the interface even more. To 80% for example. Experiment a bit, until you get the desired balance of speed, quality and adaptability to traffic changes.

### Classifying packets

#### default class

If you just run FireQOS with a config shown at the begining of the tutorial, you will end up having all traffic going through the `default` class. The `default` class is not shown in config above, but it is there. FireQOS adds it automatically if you don't add it yourself.

You can also add the `default` class yourself if you like. In reality, the above config is this:
```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
    class voip commit 100kbit
    class realtime commit 30%
    class vpn commit 30%
    class servers commit 20%
    class clients commit 10%
    class default                      # <<< the default class
```

So, how can we assign traffic to classes? The process is called classification. In other words, you just define simple rules that will classify the traffic passing through to classes.

#### voip class

Lets get for example voip class. For VoIP I use SIP. SIP is using udp/5060 and RTP. I have configured RTP of my asterisk box to use ports 10000 to 10100 (RTP is using udp). I also use Apple's FaceTime. I googled around and found it uses ports 16393 to 16402. To express these, I'll have to write:

```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
    class voip commit 100kbit
        match udp port 5060                   # <<< SIP traffic
        match udp dports 10000:10100          # <<< RTP traffic
        match udp ports 16393:16402           # <<< apple facetime
    class realtime commit 30%
    class vpn commit 30%
    class servers commit 20%
    class clients commit 10%
    class default
```
Note that for SIP and facetime I didn't specified which kind of ports (source or destination) while for RTP I used `dports` (destination ports). Since this is the `input` interface, `dports` match the ports my machine is listening on. These specific RTP ports are configured by me on my asterisk. They are not generic. To match ports on my machine, I use `dports` on `input` interfaces and `sports` on `output` interfaces. `port` or `ports` match either or source or destination ports.

Most of the time, the voip class will be empty (I don't call all the time), so its bandwidth will be available for any other class that needs it.

#### realtime class

I use this class for traffic that needs to be as interactive as possible, like DNS, SSH, instant messaging and ping.

```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
    class voip commit 100kbit
    class realtime commit 30%
        match udp port 53                     # <<< DNS
        match tcp port 22                     # <<< SSH
        match tcp sports 5222,5228            # <<< SMPP (gtalk)
        match icmp                            # <<< pings
    class vpn commit 30%
    class servers commit 20%
    class clients commit 10%
    class default
```
Note that I used `sports` for SMPP. I wanted to match the source ports of incoming traffic. On the output interface I will use `dports` (i.e. the destination ports of outgoing traffic).

For SSH, I used `port`, without specifying source or destination. This is because I also run an SSH server, which I would like to be matched. So this rule matches both ssh traffic when I am the client and also ssh traffic when I am the server.

realtime traffic will use short bursts and like the voip class, most of the time it will be empty.

#### vpn class

For VPN, I use OpenVPN and PPtP. OpenVPN uses only specific ports that are defined in its configuration. PPtP handshakes via port 1723 and then it exchanges traffic over the GRE protocol.

```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
    class voip commit 100kbit
    class realtime commit 30%
    class vpn commit 30%
        match udp dports 1195:1198            # <<< my OpenVPN tunnels
        match tcp dport 1723                  # <<< PPtP
        match proto GRE                       # <<< GRE
    class servers commit 20%
    class clients commit 10%
    class default
```
Again, I used `dports` to match destination ports of incoming traffic. For outgoing traffic, I will use `sports` to match the source ports on packets my computer is sending.

Like all the classes so far, this class will mostly be empty. It will only have some traffic when I sync my email for my work or when I work remotely. This is why I need this to be higher priority than the ones bellow it.

#### servers class 

In this class, I put traffic that comes to the servers I run on my linux computer. I run only one web server. DNS and ssh have been matched in the realtime class.
```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
    class voip commit 100kbit
    class realtime commit 30%
    class vpn commit 30%
    class servers commit 20%
        match tcp dports 80,443                 # <<< WEB server
    class clients commit 10%
    class default
```
I used `dports` to match the destination ports of incoming traffic. On the outgoing interface, I will use `sports` (the source ports of the traffic my machine is sending).

This class is also in the category of the bursty classes. Most of the time the class will be emtpy (my web server is not that known).

If I had a mail server, most probably I would prefer to have POP3 and IMAP defined in this server class, but for SMTP I would have created a dedicated smtp class, bellow the clients class. SMTP is able to work perfectly with limited capacity, so why to have it above something so interactive as the web clients?

#### clients class 

If you are not using torrents, the clients class can be ommitted.
If you do use torrents though, the clients class is the one that will prioritize normal clients traffic over torrents.

To achieve that, you need to match in clients class, all traffic you know it is more important than torrents. This includes web, mail, ftp, etc. Normally all these services use tcp ports in the range 0 - 1023.
```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
    class voip commit 100kbit
    class realtime commit 30%
    class vpn commit 30%
    class servers commit 20%
    class clients commit 10%
        match tcp sports 0:1023               # <<< common internet servers
    class default
```
I used `sports` to match the source port of packets comming in from servers in the internet. At the output interface I will use `dports 0:1023` to match the destination of packets going out.


### FireQOS and torrents

If you use torrents, consider this: torrents cannot be matched. The torrent clients exchange traffic at random ports and they use encryption, making it impossible to match them at a firewall. What can you do then? The only available tool you have, is to prioritize other traffic that can be matched, and leave the torrents go to the default class.

Normally, if you properly classified the traffic on all classes, torrents will end up in this `default` class. This is good. Torrents will get traffic, only when all the others have something to spare.

Especially for torrents, I would like to have their download, preferred over the upload. I don't want my downloads to compete with uploads. This "competition" happens because even when you download something, your client needs to sent confirmations that it got the traffic. This is called ACK.

At the same time, the default class may end up having also traffic that we failed to match. I want this traffic to be somewhat preferred compared to the huge transfers torrents are doing.

To accomplish this, I prioritize SYN and ACK packets, like this:
```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
    class voip commit 100kbit
    class realtime commit 30%
    class vpn commit 30%
    class servers commit 20%
    class clients commit 10%
    class synacks                  # <<< the new synacks class
        match tcp syn              # <<< match SYN packets
        match tcp ack              # <<< match ACK packets
    class default
```

These matches do not match all the SYN and ACK. They only match the SYN and ACK packets that would normally end up in class `default`.

If you control the torrent clients and your clients have a configuration for setting a fixed port for them, I suggest to take the opportunity and use a predefined port for each one. For example, I have mine set to use port 51414. Usually, this setting does not mean the torrent client will always use this port. Most of the time though, it will. If you do set a port for it, you can add a class `torrents` bellow the `default`. This will make torrents use even a lower priority class than the default, meaning that even if a site is listening on an unusual port, or you opened an online game that is using unusual ports, and their traffic ended up in class `default`, torrents will be restrained while these other applications are moving data through the `default class`. Example:
```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
    class voip commit 100kbit
    class realtime commit 30%
    class vpn commit 30%
    class servers commit 20%
    class clients commit 10%
    class synacks
        match tcp syn
        match tcp ack
    class default
    class torrents                   # <<< the new torrents class, bellow the default
        match dport 51414 prio 1     # <<< classification of my torrent client traffic
```
I added `prio 1` to the torrents match, so that the torrents will be searched first when a packet is leaving the interface. Also, I didn't specify a protocol. This is because torrents use both TCP and UDP.

### The final configuration

```sh
interface ppp0 adsl-in input rate 10Mbit adsl local pppoe-llc
    class voip commit 100kbit
        match udp port 5060                   # <<< SIP traffic requests and replies
        match udp dports 10000:10100          # <<< RTP traffic
        match udp ports 16393:16402           # <<< apple facetime

    class realtime commit 30%
        match udp port 53                     # <<< DNS requests and replies
        match tcp port 22                     # <<< SSH requests and replies
        match tcp sports 5222,5228            # <<< SMPP (gtalk) replies
        match icmp                            # <<< pings

    class vpn commit 30%
        match udp dports 1195:1198            # <<< OpenVPN requests
        match tcp dport 1723                  # <<< PPtP requests
        match proto GRE                       # <<< GRE

    class servers commit 20%
        match tcp dports 80,443               # <<< requests to my WEB server

    class clients commit 10%
        match tcp sports 0:1023               # <<< replies from common internet servers

    class synacks
        match tcp syn
        match tcp ack

    class default

    class torrents
        match dport 51414 prio 1              # <<< my torrent client


interface ppp0 adsl-out output rate 800kbit adsl local pppoe-llc
    class voip commit 100kbit
        match udp port 5060                   # <<< SIP traffic requests and replies
        match udp sports 10000:10100          # <<< RTP traffic
        match udp ports 16393:16402           # <<< apple facetime

    class realtime commit 30%
        match udp port 53                     # <<< DNS requests and replies
        match tcp port 22                     # <<< SSH requests and replies
        match tcp dports 5222,5228            # <<< SMPP (gtalk) requests
        match icmp                            # <<< pings

    class vpn commit 30%
        match udp sports 1195:1198            # <<< OpenVPN server replies
        match tcp sport 1723                  # <<< PPtP server replies
        match proto GRE                       # <<< GRE

    class servers commit 20%
        match tcp sports 80,443               # <<< WEB server replies

    class clients commit 10%
        match tcp dports 0:1023               # <<< requests to common internet servers

    class synacks
        match tcp syn
        match tcp ack

    class default

    class torrents
        match sport 51414 prio 1              # <<< my torrent client

```
In this example, input and output interfaces are very similar. I have exactly the same configuration to both (I just changed `dport` to `sport` and vice versa and set different interface rates).

You can however design your classes in a totally different way for incoming and outgoing traffic. It is up to you to decide what suits best your needs.

## Verifying it works

Given the above configuration, you can monitor the traffic in realtime the traffic in each class, by running:

```sh
fireqos status adsl-in
```
for the incoming traffic, or:

```sh
fireqos status adsl-out
```
for the outgoing traffic.
You will get one line per second, givings you the traffic in kbit/sec for each class.

## Discovering traffic

There are cases where you need to inspect the traffic matched in a class. This is especially useful for the default class, where you need to find out what traffic ends up there.

You can run:

```sh
fireqos status adsl-in tcpdump classname
```

This will tcpdump the traffic classified to this class, for you to examine. You may append on the command line any parameters tcpdump accepts, for example to dump a file, or limit the traffic printed by tcpdump, etc.


## Not sure for the rates you want on classes?

If you are not sure about the rates you need to commit to every class, there is a simple method to classify traffic without shaping it. Use this:

```sh
interface ppp0 adsl-in input rate 100Mbit ballanced       # <<< 100Mbit, so no shaping + BALLANCED
    class voip
        match udp port 5060                   # <<< SIP traffic requests and replies
        match udp dports 10000:10100          # <<< RTP traffic
        match udp ports 16393:16402           # <<< apple facetime

    class realtime
        match udp port 53                     # <<< DNS requests and replies
        match tcp port 22                     # <<< SSH requests and replies
        match tcp sports 5222,5228            # <<< SMPP (gtalk) replies
        match icmp                            # <<< pings

    class vpn
        match udp dports 1195:1198            # <<< OpenVPN requests
        match tcp dport 1723                  # <<< PPtP requests
        match proto GRE                       # <<< GRE

    class servers
        match tcp dports 80,443               # <<< requests to my WEB server

    class clients
        match tcp sports 0:1023               # <<< replies from common internet servers

    class synacks
        match tcp syn
        match tcp ack

    class default

    class torrents
        match dport 51414 prio 1              # <<< my torrent client


interface ppp0 adsl-out output rate 100Mbit ballanced # <<< again 100Mbit + BALLANCED
    class voip
        match udp port 5060                   # <<< SIP traffic requests and replies
        match udp sports 10000:10100          # <<< RTP traffic
        match udp ports 16393:16402           # <<< apple facetime

    class realtime
        match udp port 53                     # <<< DNS requests and replies
        match tcp port 22                     # <<< SSH requests and replies
        match tcp dports 5222,5228            # <<< SMPP (gtalk) requests
        match icmp                            # <<< pings

    class vpn
        match udp sports 1195:1198            # <<< OpenVPN server replies
        match tcp sport 1723                  # <<< PPtP server replies
        match proto GRE                       # <<< GRE

    class servers
        match tcp sports 80,443               # <<< WEB server replies

    class clients
        match tcp dports 0:1023               # <<< requests to common internet servers

    class synacks
        match tcp syn
        match tcp ack

    class default

    class torrents
        match sport 51414 prio 1              # <<< my torrent client

```

As you can see 3 changes were made in this config:

1. I specified a high rate at the interface (much higher than its real speed), so that no shaping will take place. I also removed linklayer to disable overheads calculation. Keep in mind that for interface rates above 200Mbit, FireQOS `status` prints bandwidth in Mbit/second. To see traffic in Kbit/sec, specify an interface rate bellow 200Mbit.

2. I added the keyword `ballanced`, that instructs FireQOS to assign the same priority to all classes. This means the classes will compete for bandwidth, much like it is done without traffic control in place.

3. I removed all committed rates from the classes. So all the classes are now equally competing with each other.

After applying this, you get no traffic shaping at all. It is safe to apply such a policy on any interface you have, even on production server. Keep in mind: a) higher interface rate than the real, b) ballanced priorities on classes, c) no committed rate on classes.

Once you have applied this, you can use the `status` option of FireQOS to check how much bandwidth every class uses, `tcpdump` the traffic in any class, experiment with different matches, without disrupting your environment.

Once your setup satisfies you (i.e. you have an idea of how much traffic each class uses, you have correct matches for all classes, etc), you can then follow the tutorial from the beginning to assign rates and apply traffic shaping.
