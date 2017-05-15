Please make sure you have read the [FireQOS tutorial](https://github.com/firehol/firehol/wiki/FireQOS-Tutorial). It will help you understand better what is explained in this page.

## Sharing the same internet link across multiple organizations

The way you should setup traffic shaping depends on the way your linux box connects to the internet and the way the organizations are connected to your linux box.

In all cases we assume that each organization has its own LAN IP address space. For example, organization 1 is using 192.168.1.X, organization 2 is using 192.168.2.X and organization N is using 192.168.N.X.

Our goal is to segment inbound and outbound traffic. Each organization should have some committed bandwidth in each direction. We will allow each organization exceed this committed bandwidth, in case the organizations the bandwidth it is committed to, are not using it.

#### Case 1: each organization is mapped to a separate IP address on the internet side

The easiest setup can be achieved if you can have a separate IP for each organization, on the internet interface of the linux box that FireQOS will be running.

If you can have one IP per organization on the internet side of your linux box, you can create a group class for each organization and within each group class apply traffic shaping for the organization.

Example:

```sh
interface dsl0 world-in input balanced rate...
   
   class group org1 rate 50%
      match dst IP_OF_ORG1

      # add classes for org1 here

   class group end

   class group org2 rate 50%
      match dst IP_OF_ORG2

      # add classes for org2 here

   class group end

interface dsl0 world-out output balanced rate...
   
   class group org1 rate 50%
      match src IP_OF_ORG1

      # add classes for org1 here

   class group end

   class group org2 rate 50%
      match src IP_OF_ORG2

      # add classes for org2 here

   class group end
```

In the above example, each organization has a separate IP on the internet side of the linux box running FireQOS. Based on this IP, we created a `class group` for each organization, and we added a `match` to classify the traffic from/to the organization IP, to the `class group` of the organization.

Within each `class group`, classes can be added as if the `class group` was an interface deticated to the organization.

If your linux box is also running a few servers that need internet access, you could allocate another IP for all its servers. This will allow you to have another organization, the linux server itself, for which you should define how its traffic is shapped.

#### Case 2: all organizations share the same internet IP

This one is a bit trickier. QoS cannot be applied on the internet interface, since we cannot separate traffic to organizations by examining the packets alone (for the output interface we could use iptables MARKs to separate the organizations; for the input interface though IFB does not support iptables MARKs, thus making it impossible to separate the packets in the incoming direction).

You have 3 options here.

1. Use the `act_connmark` kernel module. This has been developed by the openwrt devs and allows using MARKs on inbound traffic.

 To use it in **FireQOS** just add this line at the top of `fireqos.conf`: `FIREQOS_CONNMARK_RESTORE="act_connmark"`.

 Once you do this and you have the `act_connmark` kernel module installed, you will be able to match marks on the inbound direction.

2. Use the SNAT or MASQUERADE helper of **FireHOL** to map each organization to a different set of ports on the same internet IP.

3. Move the QoS to the LAN side.

Lets see the latter two in detail:

##### Mapping SNAT or MASQUERADE ports for each organization

When you SNAT or MASQUERADE IPs what you actually do is map, for example the port A of 192.168.1.10 (a PC) to port B on the public internet IP.

What if we could map all internal PCs of organization 1 to ports 20000-29999, organization 2 to ports 30000-39999, organization 3 to ports 40000-49999, etc? If we can do such a mapping, then we could apply QoS on the internet side by just examining the ports of the linux router!

So, to do it, add these to `firehol.conf`:

```sh
masquerade dsl0 to-ports 20000-29999 src 192.168.1.0/24
masquerade dsl0 to-ports 30000-39999 src 192.168.2.0/24
...
```

Keep in mind that your public internet IP has 65536 ports. I suggest however to use 20000-65535.

If you want to do it with SNAT, use this:

```sh
snat to PUBLIC_IP:20000-29999 outface dsl0 src 192.168.1.0/24
snat to PUBLIC_IP:30000-39999 outface dsl0 src 192.168.2.0/24
...
```

The above statements will allow you to match each organization on the public side, like this:

```sh
interface dsl0 world-in input balanced rate...
   
   class group org1 rate 50%
      match dport 20000-29999

      # add classes for org1 here

   class group end

   class group org2 rate 50%
      match dport 30000-39999

      # add classes for org2 here

   class group end

interface dsl0 world-out output balanced rate...
   
   class group org1 rate 50%
      match sport 20000-29999

      # add classes for org1 here

   class group end

   class group org2 rate 50%
      match sport 30000-39999

      # add classes for org2 here

   class group end
```

##### QoS on LAN side

Since QoS cannot be applied at the internet interface, we have to set it up at the LAN side.

There is one problem though. If the organizations are using different Ethernet links (different eth interfaces or VLANs - different links in general as reported by `ip link show` on the FireQOS linux host), we hit a limitation of the linux QoS: **traffic shaping cannot span multiple interfaces**. Each interface can have its own, atomic, traffic shaping. Of course we can limit each of the interfaces to the organization committed rate, but this will not allow one organization to lend traffic it does not need to another organization than needs it. Spare bandwidth distribution will not work.

To fix this problem, we have to bridge the LAN interfaces to one. Linux can do this: [bridge multiple interfaces together](http://www.linuxfoundation.org/collaborate/workgroups/networking/bridge).

Once we bridge the interfaces together and setup networking and firewalling, we could just apply FireQOS on the LAN side, like this:

```sh
interface br0 lan-in input balanced rate 1Mbit
   
   class group org1 rate 50%
      match src SUBNET_OF_ORG1

      # add classes for org1 here

   class group end

   class group org2 rate 50%
      match src SUBNET_OF_ORG2

      # add classes for org2 here

   class group end

interface br0 lan-out output balanced rate 10Mbit
   
   class group org1 rate 50%
      match dst SUBNET_OF_ORG1

      # add classes for org1 here

   class group end

   class group org2 rate 50%
      match dst SUBNET_OF_ORG2

      # add classes for org2 here

   class group end
```

In the above example, each organization has a separate subnet on the LAN side of the linux box running FireQOS. Based on this SUBNET, we created a `class group` for each organization, and we added a `match` to classify the traffic from/to the organization SUBNET, to the `class group` of the organization.

Note that the speed rates are reverse. The download bandwidth of the internet link is given as the rate of lan-out and the upload of the internet link as the rate of lan-in. 

Within each `class group`, classes can be added as if the `class group` was an interface deticated to the organization.

If you need to allow full speed access between the organizations and also apply link overheads calculations to the internet traffic, you could do this:

```sh
interface br0 lan-in input rate 100Mbit
   class local
      match dst SUBNET_OF_ORG1,SUBNET_OF_ORG2

   class group public rate 1Mbit ceil 1Mbit adsl pppoe-llc local balanced
      match all

      class group org1 rate 50%
         match src SUBNET_OF_ORG1

         # add classes for org1 here

      class group end

      class group org2 rate 50%
         match src SUBNET_OF_ORG2

         # add classes for org2 here

      class group end

   class group end

interface br0 lan-out output rate 100Mbit
   class local
      match src SUBNET_OF_ORG1,SUBNET_OF_ORG2
   
   class group public rate 10Mbit ceil 10Mbit adsl pppoe-llc local balanced
      match all

      class group org1 rate 50%
         match dst SUBNET_OF_ORG1

         # add classes for org1 here

      class group end

      class group org2 rate 50%
         match dst SUBNET_OF_ORG2

         # add classes for org2 here

      class group end

   class group end
```

In this example, we added a class that matches local traffic and a class group that matches internet (public) traffic. This class group defines link overheads, so that our link bandwidth will be properly calculated.

In both examples above, we assumed that the linux host running FireQOS, will just route traffic for the organizations. If it also runs servers like asterisk, squid, named, etc, things are even more complicated. If you run servers on the linux box running FireQOS, bandwidth calculation on the LAN side will be incorrect, since the internet link is also servicing the linux host itself.