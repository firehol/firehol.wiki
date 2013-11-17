(this page is incomplete)


## Sharing the same internet link across multiple organizations

The way you should setup traffic shaping depends on the way your linux box connects to the internet and the way the organizations are connected to your linux box.

In all cases we assume that each organization has its own LAN IP address space. For example, organization 1 is using 192.168.1.X, organization 2 is using 192.168.2.X and organization N is using 192.168.N.X.

Our goal is to segment inbound and outbound traffic. Each organization should have some committed bandwidth in each direction. We will allow each organization exceed this committed bandwidth, in case the organizations the bandwidth it is committed to, are not using it.


#### How the organizations are connected to your linux box?

Each organization may be using its own Ethernet connection (physical or vlan) or they may be sharing the same Ethernet LAN using a different subnet. What we are interested here is, how your linux box sees the organizations. It may see:

- a different Ethernet alias for each (e.g. eth0:1, eth0:2).
- a different Ethernet link for each (e.g. eth0, eth1)
- a different vlan for each (e.g. vlan1, vlan2).

The later two have exactly the same setup. So there are only 2 cases here:

1. Sharing one device (each organization on a separate subnet on the same link)
2. Each on a separate device (each organization takes a separate link - as reported by `ip link show`)


#### How your linux box is connected to the internet?

If you can have a separate public IP for each organization on the internet side, things will be a lot simpler. We can setup all QoS on the internet link.

If however they also share the same public IP, we will not be able to distinquise the organization by examining the traffic on the internet interface. All organizations will be seen having the same IP. In this case, we are forced to control traffic on the LAN side. To make things even more complex, if the organizations are connected using different links (case 2 of the previous section - different links as seen by `ip link show`), they will not be able to exceed its committed bandwidth. Each organization will be forced to have a committed rate, which will also be its ceiling rate. To allow sharing spare bandwidth between organizations, you will have to [bridge the interfaces together](http://www.linuxfoundation.org/collaborate/workgroups/networking/bridge).




