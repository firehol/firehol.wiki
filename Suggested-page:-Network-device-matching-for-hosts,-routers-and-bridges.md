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
* [Device in bridge with non-bridged traffic](#device-in-bridge-with-non-bridged-traffic)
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

Normally, FireHOL does not distinguish between bridged and routed traffic,
other than the `inface` and `outface` will always be the same as each other
when matching bridged traffic, and will be the bridge device e.g. `vbr0`
or `vbr1` above.

If `inface` and `outface` are different, e.g. if your traffic is going from
`vbr0eth2` (`inface=vbr0`) to `vbr1eth4` (`outface=vbr1`) it is not bridged.
Likewise, traffic travelling to or from any device not in a bridge (e.g. `veth0`)
is not bridged.

If you want to explicitly match bridged or non-bridged traffic, use the
[bridged][keyword-firehol-bridged] and [notbridged][keyword-firehol-notbridged]
optional match parameters e.g.:

~~~~
router myrouted ... notbridged
  ...

router mybridged ... bridged
  ...

router both
  server ntp accept notbridged
  server snmp accept bridged
~~~~

Traffic to or from the host is never bridged so use of
[bridged][keyword-firehol-bridged] and [notbridged][keyword-firehol-notbridged]
is not allowed on or within an `interface`.

Since with bridged traffic, `inface` and `outface` will be just one value, say `vbr0`
(if the traffic is between `vbr0eth2` and `vbr0eth3`) you can also use additional
rule parameters `physin` and/or `physout` to match to the devices within a bridge.
These become available once you have marked a router or rule with the
[bridged][keyword-firehol-bridged] keyword. These produce different
rules, all to the same effect:

~~~~
router version1 bridged physin vbr0eth2 physout vbr0eth3
  route snmp accept physin
  ...

router version2 bridged
  route snmp accept physin vbr0eth2 physout vbr0eth3
  ...

router version3
  route snmp accept bridged physin vbr0eth2 physout vbr0eth3
  ...
~~~~

FireHOL requires you to explicitly state if traffic will be over
a bridge, since this can change independently of device names and
firewall rules. This also means no warning can be provided if you
specify a bridge incorrectly.

When traffic is matched as `bridged`, you can freely use `physin` and
`physout`. If you can not use or do not want to use `bridged` (e.g. you
are using an interface or routing bewteen two different bridges)
you must read
[device in bridge with non-bridged traffic](#device-in-bridge-with-non-bridged-traffic)
to understand what options are available.


Device in bridge with non-bridged traffic
=========================================

There are several reasons why you might want to match traffic from a device
which is part of a bridge but whose traffic is not actually bridged:

* The traffic is to or from the Host i.e. via an interface
* The traffic is going to or from a non-bridged device
* The traffic is going to or from a device on a different bridge

In all these cases `bridged` is always false and `physout` is not set. This
happens because the decision about which actual device to use to send a packet
happens at a lower layer and later than the `iptables` firewall. In `iptables`
only the bridge (in `inface` and `outface`) is known.

If a packet is OUTPUT from the `Host` there is no `physin` either, much as
there is no `inface`.

How do I control the exact output devices?

    Unless your traffic is bridged and marked as such, you cannot
    do this using normal methods.

    If you can organise your rules to avoid the need for `physin`
    and `physout` (perhaps by `inface` and `outface` with `src` and
    `dst` IP addresses) this is your best option.

    Can you live with just `physin`? The FireHOL firewall is stateful,
    all other parameters will need to match and for normal setups
    it is likely packets will leave on the same interface as they
    arrived.

    Use the optional rule parameter `ignore_physout_match`
    to tell FireHOL to not emit physout match rules. It can be
    applied to individual rules in any `interface` or `router`
    not marked as bridged.

    Note that when `ignore_physout_match` is used, some packets will be
    allowed out with only the return path verified. Please be careful
    to check the generated rules are sufficient for your needs.

    Normal rule reversals are done before `ignore_physout_match` takes
    effect. For a `server` rule, incoming packets will be matched to `physin`
    as written and no checks will be done on `physout`, even if
    it is given. For a `client` rule the value of `physout` is used to
    check incoming packets returned from the server and any specified
    `physin` gets ignored.

If you really need to match on `physout`, the best you can do is apply
an extra filter with [ebtables][ebtables] to drop traffic before it leaves,
after the traffic has been permitted in FireHOL.

A broad explanation of how to do this is on [stack overflow][physout-routed].
Note that `ebtables` can only accept traffic or drop it silently. The matching
cannot be seamless because the decision to accept the traffic must first be
made in `iptables` and then unmade.

For these reasons, although the hope is to make it easy to integrate `ebtables`
filtering in FireHOL, `physout` matching can never be automatically applied
within a normal non-bridged rule.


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
--------------------------------------------------------------------------------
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

--------------------------------------------------------------------------------
~~~~

`undef` means a value cannot be matched normally in `iptables`.

Key:

* from: device the packet arrived on
* to: device the packet will leave on
* inface: `inface` value in FireHOL (`--in-interface` in `iptables`)
* outface: `outface` value in FireHOL (`--out-interface` in `iptables`)
* physin: `physin` value in FireHOL (`--physdev-in` in `iptables`)
* physout: `physout` value in FireHOL (`--physdev-out` in `iptables`)
* bridgd: `bridged` in FireHOL (`--physdev-is-bridged` in `iptables`)
* p-in: `--physdev-is-in` in `iptables` (not exposed in FireHOL)
* p-out: `--physdev-is-out` in `iptables` (not exposed in FireHOL)
* chain - the `iptables` chain in use

[firehol-params(5)]: http://firehol.org/firehol-manual/firehol-params/
[keyword-firehol-interface]: http://firehol.org/firehol-manual/firehol-interface/
[keyword-firehol-router]: http://firehol.org/firehol-manual/firehol-router/
[keyword-firehol-policy]: http://firehol.org/firehol-manual/firehol-policy/
[keyword-firehol-notbridged]: #
[keyword-firehol-bridged]: #
[ebtables]: http://ebtables.netfilter.org/
[physout-routed]: http://serverfault.com/questions/607224/iptables-matching-packets-for-bridged-interface