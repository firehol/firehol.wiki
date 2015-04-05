This document is a comprehensive guide to the ways in which you can set
up FireHOL [interfaces][keyword-firehol-interface] and
[routers][keyword-firehol-router] to match your real and virtual
network devices.

Your network devices may be called many things depending on the device
type and driver (e.g. `eth0`, `eth1`, `veth0`, `wlan0`, `en0`, `p3p1`,
`ppp0`) or it may be entirely under your control. The name is not
important to FireHOL, they are all treated equally.

Throughout this document we will use the following names for clarity:

* veth0, veth1, ppp0, ppp1, ... - regular ethernet / ppp connections
* vbr0, vbr1, ... - bridge devices you set up with e.g. `brctl`
* vbr0eth2, vbr0eth3, vbr1eth4, vbr1eth5, ... devices you have added to the
  bridges

The point is to be able to tell by name how the device is connected for
the purpose of this document, not that these are actual device names.
Especially with bridging you may choose to add e.g. `eth0` and `eth1.77`
to a bridge whose name you chose yourself e.g. `extbr12` or `meaningful`.

The document is divided into three sections, which build on each other
and a rules table which shows which parameters can be used to match when:

* [Hosts](#hosts)
* [Routers](#routers)
* [Bridges](#bridges)
* [Bridge device with routed traffic](#bridge-device-with-routed-traffic)
* [Matching non-bridged physout](#matching-non-bridged-physout)
* [Rules table](#rules-table)

If you are new to the concepts you can should each in turn, otherwise
skip straight to the section you are interested in.


Hosts
=====

Hosts do not forward traffic; they receive and send traffic to themselves.

A host might be organised something like this:

~~~~
 veth0
   |
  Host - ppp{0,1,...}
   |
 veth1
~~~~

You can create as many FireHOL [interfaces][keyword-firehol-interface]
as you need for your setup.

If you want to treat all of your devices equally (or you only have
one), you can apply a common set of rules by using the
[iptables](http://ipset.netfilter.org/iptables.man.html) wildcard `any`
which matches any device at all:

~~~~ {.firehol}
version 6

interface any mydev [options...]
  rules...
~~~~

If you have one device and want to specify it explicitly, write this:

~~~~ {.firehol}
interface veth0 mydev [options...]
~~~~

When you define an interface as above, your rules will apply on INPUT
to the Host and OUTPUT from the Host over the network device `veth0`
(or any device in the first example).

The name `mydev` is not important to the matching, it is there to
maintain order. It is included in the rules produced to maintain
sense and helps you remember what one interface amongst many represents.

Any optional parameters specified after `mydev` will be applied before
any rules, e.g. you can restrict the IP ranges that will be allowed
on a device.

If you have multiple devices you have more options than just `any`.
You can match similarly named devices with a common set of rules by
using the [iptables](http://ipset.netfilter.org/iptables.man.html)
wildcard `+` which matches anything after the base:

~~~~ {.firehol}
version 6

interface ppp+ mydev [options...]
  rules...
~~~~

You can match devices with different names but a common set of rules
by giving a list in the interface:

~~~~ {.firehol}
version 6

interface "veth0 veth1 ppp+" mydev [options...]
  rules...
~~~~

You can create multiple interfaces to apply different sets of rules to
different sets of devices:


~~~~ {.firehol}
version 6

interface "veth0 veth1" mydev [options...]
  rules...

interface ppp+ myotherdev [options...]
  rules...

interface wlan0 myotherdev [options...]
  rules...
~~~~

You are not restricted to using just one type of matching in a configuration.

Policy
------
By default, interfaces are checked in order and once a packet has entered a
matching FireHOL interface it must be accepted within that set of
rules or it will be logged and dropped.

You can change the [policy][keyword-firehol-policy] of an interface to
`reject`, `return` or `accept` to change the behaviour.

*   `reject` on the LAN side to inform hosts when a packet is
    not allowed. This avoids timeouts.
*   `return` will continue processing with the next matching
    interface which is one way you can group more specific
    rules followed by more general ones.
*   `accept` will create an allowed by default interface. You
    must `deny` or `reject` any packets you want to block.

See the [welcome guide](http://firehol.org/guides/firehol-welcome/#policy)
for more information.


Routers
=======

In general terms, a router is a device which forwards traffic between
two network devices. It is possible to control this traffic with a
firewall such as FireHOL.

It is likely that a machine will be a [host][Hosts] as well as a router
(if only to be able to configure it) so you should set up your interface
definitions first.

A router might be organised something like this:

~~~~
           veth0
vbr0eth2     |
   + vbr0 - Host - ppp0
vbr0eth3     |
           veth1
~~~~

We can add rules to control traffic between any or all of the `veth0`,
`veth1`, `ppp0`, `ppp1` and `vbr0` devices. The devices `vbr0eth2` and
`vbr0eth3` which have been added to the bridge `vbr0` are not considered
in routing, we will concern ourselves with them when talking
about [bridges](#bridges).

A FireHOL [router][keyword-firehol-router] applies at the firewall
level to any traffic to FORWARD. It does not need to specify any
network devices, e.g. this is valid:

~~~~ {.firehol}
router anyroute
  rules...
~~~~

It will match any traffic passing through the firewall, regardless of
the network devices involved.

You can create as many FireHOL [routers][keyword-firehol-router] as you
like to match traffic with the usual [optional parameters][firehol-params(5)].
For matching network devices we use `inface` and `outface` e.g.:

~~~~
router net2lan inface ppp+ outface "veth0 veth1"
  rules...
~~~~

The same rules apply to `inface` and `outface` as apply to the network
device names used in [interfaces](#interfaces). You may specify multiple
devices in a list and use the `+` wildcard. You can also use `any` but it is
easier to just not specify the parameter...

When writing normal firewall rules for routing, `inface` and `outface`
will always be available.

Side-note: Why are inface and outface not always available?
:   The firewall is only able to match on the information it has available.

    Sometimes it makes no sense to be able to match something, for instance
    a packet comes in to a device destined for the host it is processed
    on the netfilter INPUT chain. This cannot match `outface` because there
    will never be an output network device for the packet.

    Likewise, a packet generated on the host leaves via the OUTPUT chain
    and cannot match to `inface` because the packet will never have an
    input device.

    Another time that one or other will not be available is when the
    rule applies in a table before the decision has been made. For instance
    DNAT rules (e.g. port forwarding) are always applied to incoming
    traffic before an `outface` has be decided (the "to" IP can be
    changed, so we don't know where the packet is going yet), so an `outface`
    cannot be specified.

There is a [flow diagram][nf-flow] showing the order of netfilter processing.

[nf-flow]: http://upload.wikimedia.org/wikipedia/commons/3/37/Netfilter-packet-flow.svg

By default, routers are checked in order. When a packet reaches the
end of a router, processing returns and the next matching router
is also checked. If a packet does not match any router it will be logged
and dropped at the end of the firewall.

Routers should normally be organised so more specific definitions are
followed by more general ones to ensure they will all be checked, for
instance:

~~~~
router net2lan inface ppp+ outface veth0
  rules...

router tolan outface veth0
  rules...

router anyroute
  rules...
~~~~

Remember that FireHOL tracks the request and automatically builds rules
for the reply. In practice this means a `net2lan` connection started by
a packet coming in from `ppp+` to `veth0` will be checked to see that
the outbound packets are from `inface` `veth0` to an `outface` `ppp` device.

The rules for `tolan` will be checked whenever no rule matched in
`net2lan`, even if the `inface` matches `ppp+`. The reverse direction
will check that the `inface` is `veth0` and not concern itself
with the `outface`.

The rules for `anyroute` will be checked whenever no rule matched in
the previous routers. You could can also create routers with no
parameters earlier in the firewall, provided you remember that the
first rule to match will stop the processing. In general you want
more specific rules first.

Policy
------
You can change the [policy][keyword-firehol-policy] of a router but
you should take special care since they are designed to work with
the `return` policy. See the
[welcome guide](http://firehol.org/guides/firehol-welcome/#policy-1)
for some more information.


Bridges
=======

**Note: Bridging in FireHOL is a work in progress. This part of the
document defines functionality that does not exist yet and is subject
to change.**

A bridge is a network device that forwards all traffic transparently
between one or more network devices that have been added to it.

The complex diagram below shows all possible connections between devices
in bridging and firewalling setups. You can concentrate on just the parts
that apply to you.

~~~~
           veth0
vbr0eth2     |       vbr1eth4
   + vbr0 - Host - vbr1 +
vbr0eth3     |       vbr1eth5
           veth1
~~~~

Bridged traffic is where packets travel between `vbr0eth2` and `vbr0eth3` or
between `vbr1eth4` and `vbr1eth5`.

If your traffic is going between a bridged device (e.g. `vbr0eth2`) and the host,
a regular interface (e.g. `veth0`) or a device on a different bridge (e.g. vbr1eth4)
it is **not** bridged. If you need to match this sort of traffic, read
[bridge device with routed traffic](#bridge-device-with-routed-traffic).

With bridged traffic, `inface` and `outface` will be just one value, say `vbr0`
(if the traffic is between `vbr0eth2` and `vbr0eth3`) and it is OK to match
on these `inface` and `outface` values. For this reason there are additional
rule parameters `physin` and `physout` which can match to the devices in a bridge.

To match traffic in a bridge use the [isbridge][keyword-firehol-isbridge]
keyword:

~~~~
router mybridge1 physin vbr0eth2 physout vbr0eth3 isbridge
  rules...

router partmatch1 physout vbr0eth2 isbridge
  rules...

router partmatch2 physin vbr0eth2 isbridge
  rules...

router alltraffic
  route snmp accept isbridge
~~~~

You may of course use other optional rule parameters as usual.

Traffic will not match routers or any rules using `isbridge` unless the
packets genuinely travel over a bridge, even if all the other parameters
appear to match. Only use `isbridge` in a router, never in an interface.

FireHOL requires you to explicitly state the matching traffic will be over
a bridge, since this can change independently of any device names or
firewall rules. This also means no warning can be provided if you
specify a bridge incorrectly.

Once traffic is matched with `isbridge`, you can freely use `physin` and
`physout`. If you do not want to use `isbridge` you must read
[bridge device with routed traffic](#bridge-device-with-routed-traffic)
to understand what will happen.


Bridge device with routed traffic
=================================

There are several reason traffic cannot be matched with `isbridge`:

* The traffic is to or from the Host
* The traffic is going to or from a non-bridged device
* The traffic is going to or from a bridge on a different device
* You want to apply a rule more generally so the above may sometimes be true

In all these cases only `physin` may be used normally within iptables. This
happens because the decision about which actual device to use to send a packet
happens at a lower layer and later than the `iptables` firewall. In `iptables` it
does not have the necessary knowlege. If a packet is OUTPUT from the `Host`
there is no `physin` either, much as there is no `inface`.

So how do I control the exact output devices?
:   If the devices both belong to the same bridge you are fine.

    If you can use `isbridge`, do so: everything will work with
    `physin` and `physout`.

    If you can organise your rules to avoid the need for `physin`
    and `physout` (perhaps by IP addresses) this is next best.

    Can you just use `physin`? The FireHOL firewall is stateful,
    all other parameters will need to match and for normal setups
    it is likely packets will leave on the same interface as they
    arrived, making this fairly safe. By default FireHOL will
    not automatically turn `physin` rules into `physout` rules.

    Otherwise, FireHOL can help create the behaviour you want by
    combining iptables functionality with ebtables funtionality
    automatically. You must ask it to do this for you.

To filter on `physout` on non-bridged traffic, FireHOL needs an
additional tool, [ebtables][ebtables]. This must be installed and
you should tell FireHOL to use it by setting `FIREHOL_USE_EBTABLES=1`.
All the work is done [automatically](#matching-non-bridged-physout) but
the result is less efficient than if you can match in some other way.

If you do not set `FIREHOL_USE_EBTABLES` then FireHOL will generate
an error if you write `physout` on a line without `isbridge`. FireHOL
will not generate `physout` rules automatically but will warn if it
thinks it could.

If you set `FIREHOL_USE_EBTABLES=0` then FireHOL will generate
an error if you write `physout` on a line without `isbridge`. FireHOL
will not generate `physout` rules automatically. No warning is
generated because you have explicitly chosen this behaviour.

Matching non-bridged physout
----------------------------

When `FIREHOL_USE_EBTABLES` is set to `1`, FireHOL looks for `physout`
rules (explicit or automatically generated) which do not also have
`isbridge` applied.

For each such `physout` value, a mark is allocated and rather than
trying to filter the traffic in iptables (which is not possible) a
mark is applied to each matching packet.

For each mark, FireHOL then creates a rule in `ebtables` which associates
the mark with the `physdev` to apply the control asked for.

This will reduce the marks available for other purposes, is less efficient
and adds complexity. If you must have explicit `physout` matching on
non-bridged traffic, this is the only way to guarantee it and FireHOL
means you need to do almost no configuration to make it happen.


Rules Table
===========

This table shows what parameters are available within FireHOL and
iptables (without the use of ebtables), depending on input and output
device, where the devices are organised as below:

~~~~
           veth0
vbr0eth2     |       vbr1eth4
   + vbr0 - Host - vbr1 +
vbr0eth3     |       vbr1eth5
           veth1
~~~~

Not all combinations are shown and only a single direction of traffic
is shown for each pair, the remainder are thought to be easy to derive.

~~~~
--------------------------------------------------------------------------
from     to       inface outface physin     physout  bridgd p-in  p-out  chain
-------- -------- ------ ------- ---------  -------- ------ ----- ------ -------
veth0    Host     veth0  undef   undef      undef    false  false false  INPUT

Host     veth0    undef  veth0   undef      undef    false  false false  OUTPUT

veth0    veth1    veth0  veth1   undef      undef    false  false false  FORWARD

&nbsp;

vbr0eth2 Host     vbr0   undef   vbr0eth2   undef    false  true  false  INPUT

Host     vbr0eth2 undef  vbr0    undef      undef    false  false false  OUTPUT

&nbsp;

veth0    vbr0eth2 veth0  vrb0    undef      undef    false  false false  FORWARD

vbr0eth2 veth0    vbr0   veth0   vbr0eth2   undef    false  true  false  FORWARD

&nbsp;

vbr0eth2 vbr0eth3 vbr0   vbr0    vbr0eth2   vbr0eth3 true   true  true   FORWARD

vbr0eth2 vbr1eth4 vbr0   vbr1    vbr0eth2   undef    false  true  false  FORWARD

--------------------------------------------------------------------------
~~~~

`undef` means a value cannot be matched normally in `iptables`.

Key:

* from: device the packet arrived on
* to: device the packet will leave on
* inface: `inface` value in FireHOL (`--in-interface` in `iptables`)
* outface: `outface` value in FireHOL (`--out-interface` in `iptables`)
* physin: `physin` value in FireHOL (`--physdev-in` in `iptables`)
* physout: `physout` value in FireHOL (`--physdev-out` in `iptables`)
* p-in: `--physdev-is-in` in `iptables` (not exposed in FireHOL)
* p-out: `--physdev-is-out` in `iptables` (not exposed in FireHOL)
* bridgd: `isbridged` in FireHOL (`--physdev-is-bridged` in `iptables`)
* chain - the `iptables` chain in use


TODO
====

*Need to sort out these notes - FireHOL should handle on behalf of the user*

Letting {ip,ip6,arp}tables see bridged traffic can be disabled or
enabled using the appropriate proc entries:

* `/proc/sys/net/bridge/bridge-nf-call-arptables`
* `/proc/sys/net/bridge/bridge-nf-call-iptables`
* `/proc/sys/net/bridge/bridge-nf-call-ip6tables`

Also, letting the aforementioned firewall tools see bridged 802.1Q
VLAN and PPPoE encapsulated packets can be disabled or enabled with
a proc entry in the same directory:

* `/proc/sys/net/bridge/bridge-nf-filter-vlan-tagged`
* `/proc/sys/net/bridge/bridge-nf-filter-pppoe-tagged`

These proc entries are just regular files. Writing '1' to the file
(`echo 1 > file`) enables the specific functionality, while writing
a '0' to the file disables it. 

To allow FireHOL to see bridged packets, you should ensure
`bridge-nf-call-iptables` and `bridge-nf-call-ip6tables` are
enabled.


[firehol-params(5)]: http://firehol.org/firehol-manual/firehol-params/
[keyword-firehol-interface]: http://firehol.org/firehol-manual/firehol-interface/
[keyword-firehol-router]: http://firehol.org/firehol-manual/firehol-router/
[keyword-firehol-policy]: http://firehol.org/firehol-manual/firehol-policy/
[keyword-firehol-isbridge]: #
[ebtables]: http://ebtables.netfilter.org/