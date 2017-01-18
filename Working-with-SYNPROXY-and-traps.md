# Working with SYNPROXY and traps


Please check these pages before proceeding:

 - [Working With SYNPROXY](Working-with-SYNPROXY)
 - [Working With Traps](Working-with-traps)

In this document we see how SYNPROXY and traps can be combined together to provide a reliable method of detecting port scans.

---

At [Working With Traps](Working-with-traps) we saw how port scan detection can be done using a simple method, of counting the number of packets an attacker sent to us. That methodology has the following issues:

1. We would block an IP even if we receive 100 packets on the same socket / port, so that we will have a false positive detection when no port scan is actually made.

2. We would block an IP even if the packets we receive are spoofed. Using that detection method we would be vulnerable to another kind of attack: an attacker could send spoofed/fake packets to have us block an IP he/she does not use.

Hopefully, netfilter provides means to overcome both of the issues, for TCP connections. For UDP, although the method described here can be adapted to solve the first issue, we will not be able to detect spoofed packets (for UDP packets we would need something at the application layer - the network layer cannot detect spoofed UDP packets).

So, this document is only about TCP.

The examples in this document can be adapted to work with UDP, without SYNPROXY of course.

---

## How it works

1. We will detect port scans by monitoring a set of ports the attackers commonly scan. NetBios, mySQL, MSSQL, ssh, telnet, etc are such ports.

2. Since this for TCP traffic only, we use SYNPROXY. SYNPROXY allows us to screen out IPs that are not valid (ignore spoofed IPs and "internet noise" - i.e. IPs that did not manage to establish a TCP connection). We do not need a real server running on these ports. There may or may not be a server running. Of course, for our needs, we will not allow the attackers to establish connections to them, even if the daemons are actualy there.
 
2.  Once we detect a connection (with SYNPROXY), we use an ipset we call  `sockets` to keep track of the connection attempts for e.g. 60 minutes. This ipset is storing a triplet of information: **source IP** of the attacker, the **destination IP** and the **destination port** is trying to connect to. We store the destination IP, so that this system will also work on a router / firewall protecting your whole network (multiple public IPs). Also this will allow us to consider two sockets on two different IPs, on the same port, as two different sockets (attacker tried to connect on IP1:22 and IP2:22).

3. Each time we add an entry to the `sockets` ipset, we also add an entry in another ipset we call `suspects`, again for 60 minutes. This ipset is storing only the attacker IP. We do this in such a way that the `suspects` ipset is counting the unique sockets the attacker is attempting to establish (how many entries his source IP has in the `sockets` ipset). For storing this counter, we use the packets counter of the `suspects` ipset.

4. Once we detect that an IP in `suspects` is having a sockets counter above X we add an entry in a new ipset we call `trap`.

5. Finally for IPs in the `trap` ipset, we are 100% sure that we have the IP of the real attacker (SYNPROXY warrants there will be no spoofed IPs there), i.e. an IP that attempted to establish more than X sockets with us (of course to the ports we decided to monitor).
 
 It is up to you to decide what you are going to do with the IPs trapped.

---

## Considerations

It is important to decide how you will deal with the attacker IPs once they are in the `trap` ipset:

Are you going to actually blacklist them from all possible services, or just prevent them from accessing a few sensitive ones?

If you are going to blacklist them, for how long are you going to block them?

Is it possible for your customers to use concentrated IPs? For example, many companies reach the internet via one IP for all their employees. This means that if you block this IP you will block everyone behind it. This can be a bigger problem if mobile operators do something like that in your region for all their mobile clients.

Alternatively, if you provide just web sites, you could redirect the trapped IPs to a different web server servicing a page saying: "You are attacking us and we have disabled our sites for you. If you believe this is wrong, please contact your network administrator."

A simpler approach could be to just block the attackers for a very short time. Normally just a few minutes will suffice to hide you from someone scanning the internet. 

Another approach would be to prepare an ipset with all the possible IPs of your normal customers and treat them differently. For example, you could have an ipset with all your country IPs and never blacklist them automatically, or blacklist them for a very short time, while for all other IPs you apply a block for a longer period.

A more sophisticated solution could dynamically learn the customer IPs (put normal customers in an ipset every time they open a new legitimate connection) and never block an IP if it is in your customers list.

All the above can be achieved by just adapting the code below. It is up to you to make this adaptation.

---

## Implementation

This is all the configuration we need (in `firehol.conf`):

```bash
# your public IPs
PUBLIC_IPS="1.1.1.0/24 2.2.2.2 3.3.3.3"

# your public interfaces
PUBLIC_DEVS="dsl0 dsl1"

# trap TCP ports
# ssh telnet netbios mssql squid mysql rdp vnc proxy
TRAP_PORTS="22 23 137-139 1433 3128 3306 3389 5900 8080"

# the time to keep track of suspects
SUSPECTS_TIMEOUT=3600

# the time to keep IPs in the trap
TRAP_TIMEOUT=86400

# how many connections you consider valid per IP?
VALID_CONNECTION_COUNT=2

# what to do with the packets on these ports?
TRAP_ACTION="DROP"

# create our whitelist
ipset4 create whitelist hash:net
ipset4 add whitelist "${UNROUTABLE_IPS}"
ipset4 add whitelist MY_WHITELIST_NET1
ipset4 add whitelist MY_WHITELIST_NET2

# the action to do the magic
action4 SYN_TRAP_AND_${TRAP_ACTION} \
	iptrap sockets src,dst,dst ${SUSPECTS_TIMEOUT} \
		method hash:ip,port,ip counters \
		state NEW log "SYN TRAP AND ${TRAP_ACTION} NEW SOCKET" \
		src not ipset:whitelist \
	next iptrap suspects src ${SUSPECTS_TIMEOUT} counters \
		state NEW log "SYN TRAP AND ${TRAP_ACTION} NEW SUSPECT" \
		ipset sockets src,dst,dst no-counters packets 1 \
	next iptrap trap src ${TRAP_TIMEOUT} \
		state NEW log "SYN TRAP AND ${TRAP_ACTION} TRAPPED" \
		ipset suspects src no-counters packets-above ${VALID_CONNECTION_COUNT} \
	next action ${TRAP_ACTION}

# The synproxy to handle the incoming connections
# Put this ABOVE your dnats and redirects
synproxy4 in,pass \
	inface "${PUBLIC_DEVS}" dst "${PUBLIC_IPS}" \
	dport "${TRAP_PORTS}" action SYN_TRAP_AND_${TRAP_ACTION}
```

Just 2 long statements.

Let's start with the second:

```bash
synproxy4 in,pass \
	inface "${PUBLIC_DEVS}" dst "${PUBLIC_IPS}" \
	dport "${TRAP_PORTS}" action SYN_TRAP_AND_${TRAP_ACTION}
```

This configures a SYNPROXY on all the traffic received from the interfaces `${PUBLIC_DEVS}` towards our `${PUBLIC_IPS}` to the `${TRAP_PORTS}`.

SYNPROXY will get all this traffic and allow new connections to be established with it (not with the real server on these ports, if any). So, the attacker will think that he actually got connected to a server there. Of course, he/she is only connected to SYNPROXY.

Once a client has established a TCP connection with the SYNPROXY, the action `SYN_TRAP_AND_${TRAP_ACTION}` will be called. This action will be called for the packet that SYNPROXY sends to the real server in order to establish a connection for the client.

Let's now see what the action does:

`action4 SYN_TRAP_AND_${TRAP_ACTION}` defines an new IPv4 action called `SYN_TRAP_AND_DROP`.

This action has 4 steps:

### Step 1

```bash
iptrap sockets src,dst,dst ${SUSPECTS_TIMEOUT} \
	method hash:ip,port,ip counters \
	state NEW log "SYN TRAP AND DROP NEW SOCKET" \
	src not ipset:whitelist
```

This one is an iptrap. It will add or update an entry in the ipset `sockets`. This ipset is of type `hash:ip,port,ip` where we store `src,dst,dst`, i.e. source IP, destination port, destination IP (each src/dst is mapped to the ip/port of the `hash` parameter).

The `counters` keywords says that we want the ipset to update its counters, not its timeout. This means that each entry will be removed from the ipset after `${SUSPECTS_TIMEOUT}` seconds, even if we still receive packets for it. Of course it will be re-added if the attack continues. If the entry is already in the ipset, then its packets and bytes counters will be incremented. We need it to be set to `counters` because of the second step.

`state NEW` means this only match NEW connections. This normally is not needed here (since the packet SYNPROXY will send will always be a NEW connection), but I prefer to design actions that can be re-used.

`src not ipset:whitelist` means: ignore all the packets coming from our `whitelist` ipset. Of course you have to have such an ipset defined in your config.

> With this step alone, we will get an ipset called `sockets` is which we could find all the sockets that we didn't allow to be established.

Since the `iptrap` does not accept or drop the packet, the packet will continue to step 2:

### Step 2

```bash
iptrap suspects src ${SUSPECTS_TIMEOUT} counters \
	state NEW log "SYN TRAP AND DROP NEW SUSPECT" \
	ipset sockets src,dst,dst no-counters packets 1
```

This one is another iptrap. it will add or update an `src` ip (the default method is `hash:ip`) to the `suspects` ipset. When updating an entry, its packets and bytes counters will be incremented (option: `counters`).

The source IP will be added or updated, only if:

- this is a NEW connection (`state NEW`)
- the entry in the `sockets` ipset of this packet has a packet counter of 1, i.e. it was just added to the `sockets` ipset at step 1.

 Let's see in detail this parameter: `ipset sockets src,dst,dst no-counters packets 1`:

 - `ipset` is an optional rule parameter of FireHOL that can be used in any statement. This one allows matching any kind of traffic in ipsets, not just src and dst IPs
 - `sockets` is the ipset to use for this match 
 - `src,dst,dst` defines which information from the packet to match in the ipset
 - `no-counters` instructs the ipset match not to update the counters (packets, bytes) of an entry that is already found in the `sockets` ipset, because of this statement
 - `packets 1` will give a positive match only if the packets counter of the entry in the ipset is 1

 So, this step will match only the first time we see a packet for each socket in the `sockets` ipset. For all packets except the first one, step 1 will have incremented the packets counter in the `sockets` ipset above 1, and thus, this match will be false.

> With this step added, we will have a `suspects` ipset, in which all entries will have a packets counter that actually counts the number of distinct sockets the source IP has in the `sockets` ipset.

### Step 3

```bash
iptrap trap src ${TRAP_TIMEOUT} \
	state NEW log "SYN TRAP AND ${TRAP_ACTION} TRAPPED" \
	ipset suspects src no-counters packets-above ${VALID_CONNECTION_COUNT}
```

Another iptrap, like to other two. This one however will only add a `src` IP to the `trap` ipset when `ipset suspects src no-counters packets-above ${VALID_CONNECTION_COUNT}`. You found it. This one checks the `suspects` ipset and if the packets counter for the `src` IP of the packet is above `${VALID_CONNECTION_COUNT}`, the `src` IP of the packet is added to the `trap` ipset.

The trap ipset has not set the `counters` option, so every match will refresh the `${TRAP_TIMEOUT}` for it.

Finally, once we have all iptraps, we proceed to step 4:

### Step 4

```bash
action ${TRAP_ACTION}
```

This one just takes the action we defined (`DROP` in our case).

So:

1. We add a `socket` triplet to an ipset, increasing its counters for each packet we see
2. When the `sockets` counter is 1, we add the source IP to the `suspects` ipset, increasing its counters for each different socket
3. When a `suspect` has more connections than the ones we allow per source IP, we add it to the `trap` ipset
4. Finally, we take the action to prevent to packet from reaching a possibly running server on the port the attacker is attempting to connect to.

---

## Dynamic IP

If you have a dynamic IP, the example above will not do, since you don't know your public IP.

To settle this issue, use this adaptation:

```bash
# your public interfaces
PUBLIC_DEVS="dsl0"

# trap TCP ports
# ssh telnet netbios mssql squid mysql rdp vnc proxy
TRAP_PORTS="22 23 137-139 1433 3128 3306 3389 5900 8080"

# the time to keep track of suspects
SUSPECTS_TIMEOUT=3600

# the time to keep IPs in the trap
TRAP_TIMEOUT=86400

# how many connections you consider valid per IP?
VALID_CONNECTION_COUNT=2

# what to do with the packets on these ports?
TRAP_ACTION="DROP"

# create our whitelist
ipset4 create whitelist hash:net
ipset4 add whitelist "${PRIVATE_IPS}"

# the action to do the magic
action4 SYN_TRAP_AND_${TRAP_ACTION} \
	iptrap sockets src,dst,dst ${SUSPECTS_TIMEOUT} \
		method hash:ip,port,ip counters \
		state NEW log "SYN TRAP AND ${TRAP_ACTION} NEW SOCKET" \
		src not ipset:whitelist \
	next iptrap suspects src ${SUSPECTS_TIMEOUT} counters \
		state NEW log "SYN TRAP AND ${TRAP_ACTION} NEW SUSPECT" \
		ipset sockets src,dst,dst no-counters packets 1 \
	next iptrap trap src ${TRAP_TIMEOUT} \
		state NEW log "SYN TRAP AND ${TRAP_ACTION} TRAPPED" \
		ipset suspects src no-counters packets-above ${VALID_CONNECTION_COUNT} \
	next action ${TRAP_ACTION}

# exclude localy generated traffic from synproxy
FIREHOL_SYNPROXY_EXCLUDE_OWNER=1

# The synproxy to handle the incoming connections
# Put this ABOVE your dnats and redirects
synproxy4 in,pass \
	inface "${PUBLIC_DEVS}" \
	src not "${UNROUTABLE_IPS}" dst not "${UNROUTABLE_IPS}" \
	dport "${TRAP_PORTS}" action SYN_TRAP_AND_${TRAP_ACTION}
```

The key differences are:

1. We added `FIREHOL_SYNPROXY_EXCLUDE_OWNER=1` which enables synproxy to exclude localy generated traffic by not matching all packets that are having a UID or GID
2. We removed `dst "${PUBLIC_IPS}"` from synproxy since we don't know them
3. We added `src not "${UNROUTABLE_IPS}" dst not "${UNROUTABLE_IPS}"` to synproxy since this what we know (we don't want traffic generated by our network to be matched, and we don't know our public IP, but we know it is an UNROUTABLE one.
