# Link Balancer

Link Balancer is a program to help you manage multiple internet connections, or in-general multiple connections between any two points (for example you can use Link Balancer to balance a dual-path VPN between two offices).

Link Balancer has 4 key functions:

1. It can check all your gateways, if they are alive.
2. It can set multiple default gateways that will be used in a round-robbin fashion
3. It can manage your routing tables so that in case of failure the system reacts properly.
4. It can apply policy based routing rules, allowing you to configure the way the gateways are used.

For example, the following can all be handled by Link Balancer:

- 2 or more DSL providers balanced concurrently.
- Each gateway may be given a weight. The links do not need to be of the same speed.
- Some destination IPs will be routed via one or some of the available DSLs. For example, certain internet IPs will be routed via DSL A. If DSL A is not available, the system will automatically fallback to another DSL.
- some source (lan) IPs will use one or some of the available DSLs. For example PC1 will only use DSL A. If DSL A is not available, PC1 may be routed as all the other PCs.
- Multiple indepedent default gateways may be configured and balanced in any combination.
- In cooperation with FireHOL, even individual services may have special routing (for example SMTP goes through DSL A, HTTP through DSL B, anything else through DSL C).

## Background - Some Theory

Linux supports multiple routing tables. When you enter `ip route show` you actually mean `ip route show table main`. Table `main` is the default routing table of the machine. You may create up to 253 routing tables. Each routing table is indepedent of the others, having its own routes, including a default-gateway.

Linux supports policy based routing. Run `ip rule show` to list it. Policy based routing allows matching traffic (using source ips, destination ips, input interface, marks and tos) and for the traffic matched, defining the routing table that will serve it. This means you can say `ip rule add src 1.1.1.1 dst 2.2.2.2 table ABC` to have all packets from 1.1.1.1 to 2.2.2.2 (and their replies) use the routes in routing table ABC.

Linux supports multiple default-gateways on each routing table. For example the command `ip route add default nexthop via 1.1.1.1 weight 100 nexthop via 2.2.2.2 weight 50 nexthop via 3.3.3.3 weight 200` defines 3 default gateways (1.1.1.1, 2.2.2.2 and 3.3.3.3) that will be balanced according to the weights given. This balancing is done per connection, not per packet. Each gateway will receive complete connections, not random packet for multiple connections. This means each of these gateways may apply connection tracking on these packets it receives.

Of course you can use all these features without Link Balancer. If you do, you will face these problems:

1. When you have a balanced default gateway (multiple gateways as a default gateway), like the one defined above, if the interface of one gateway goes down, the whole default gateway (all of them) will be removed. You will need to add the remaining gateways back in the routing table by hand.

 Link Balancer solves this by allowing you to call Link Balancer from (for example) `/etc/ppp/ip-down` to re-apply the remaining default gateways back. It can also run continiously (once every 300 secs for example) to check gateways and try to fix the routing tables.

2. When you use routing tables to apply policy based routing, you may need to copy the routing table from the `main` table to the new routing table. This is needed because you may have direct routes to LANs or VPNs that you want to be respected by traffic sent to the new routing table.

 Link Balancer is automatically doing this for you. You just say that routing table A should be a copy of `main` with a different default-gateway.

3. When an interface goes down all its routes are vanished from all routing tables. But the policy based routing rules you will have, will continue to send traffic to the routing table that has no routes any more.

 Link Balancer will automatically copy the default-gateway of the origin table to the new table, so that traffic will continue to be served by the routing table that all its gateways went down. Of course, when the interface is restored, Link Balancer will restore the proper default gateway to use this interface.

## How it works



### Gateways