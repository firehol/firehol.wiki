# Working with traps

This page requires from you some knowledge of `ipset`. Please check [Working With IPSETs](Working-with-IPSETs) before proceeding.

There is a feature of recent iptables and kernels that allows us to build some sort of an IDS (intrusion detection system).

It works like this:

1. Linux kernel supports ipsets.

2. iptables supports the SET action. This action allows adding and removing IPs to ipsets, dynamically, from within the firewall itself. To see its options check: `iptables -j SET --help`

3. We could therefore use these features in several ways:

 - **Detect network-wide port scans**
  There are hundreds of people scanning the internet for unupdated and unsecured applications. These people usually focus on one port on all possible IPs.
  What we want, is to find them and block them from our network for some time.
  To do it, we will create an empty ipset named `trap` and when we detect that someone is trying to access forbidden services (i.e. we don't provide a public mysql server, but we see someone trying to connect to a mysql on our host or network), we could add his IP on the `trap` ipset for a day, or a week (this timeout is configurable per IP and is handled by the kernel, which will automatically remove the IP from the ipset after the timeout).
  So, after a few days we will have a large blacklist of all the attackers found.
  Another way of achieving the same (even a little better) is if you have a few spare public IPs. If you have unused public IPs, then you could trap all those trying to connect anywhere on these IPs. This is better because you will be able update your blacklist with all those scanning any port.

 - **Detect single host port scans**
 The second way of using it is for detecting port scans on one host.
 To do it, we will change the policy of the internet interface.
 Normally you have either `REJECT` or `DROP` on the internet side. We will replace this with a custom action that when it detects that someone is trying to reach something that is not allowed, will add his IP on a new ipset named `policytrap`. This ipset does not block him. It just counts how many times he has tried to connect to something we didn't allow.
 Once we have the `policytrap` ipset that counts the illegal accesses, we will add a rule to the firewall so that all IPs that have a count of more than 30 in less than an hour, we be automatically added to the `trap` ipset, that blocks them.

 - **Knock-knock**
 Another way of using ipsets and traps, is to provide sequences of ports that once "knocked" by and IP, this IP will gain access to a service, or just remove itself from the blacklist, pretty much what knockd does.
 This will work like this: You attempt to access port A and the firewall adds you to an ipset called `step1` for 30 seconds. Now there is another rule that says if anyone on `step1` accesses port B, then add his IP on the ipset `step2`. We can continue added steps as needed. These ipsets (`step1`, `step2`, etc) can be used by services to provide different levels of access (for example, the intranet web server requires 3 steps, but the ssh server requires 6).

The examples bellow refer to `firehol.conf`.

---

## Decide which is your public interface

> It is very important to apply all these rules on your internet interface. If, even by error, you apply it on your VPN or intranet link you may end up locked out.

```bash
wan="dsl0"
```

We will use the `$wan` variable from now on.

---

## Whitelist

Before we proceed you should create a whitelist. The whitelist should include all IPs you know that should never be blacklisted for any reason.

```bash
wan="dsl0"

# create the whitelist
ipset4 create whitelist
ipset4 add whitelist "IPs IN WHITELIST"
```

---


## Traps

To setup the traps we will use the `iptrap` helper. This works like this:

iptrap **ipset** **type** **timeout** [ **rule-params** ] [ except **rule-params** ]

- `ipset` is the name of the ipset to use. If the ipset does not exist, the iptrap helper will create it.
- `type` is either `src` or `dst` and defines which IP of the matching packets will be used.
- `timeout` is the duration in seconds each IP address will remain in the ipset.

The iptrap helper will compare packets against its first **rule-params**. If they match, and `except` rules have been given it will also check that the packets do NOT match  against the excepted **rule-params** and then, it will add the IP of the packet (src or dst depending on `type`) to the `ipset` given, for `timeout` seconds.

Thats it. It does nothing more. The packet will continue for the next rule. It will not be dropped, rejected or accepted.

Now lets create our first iptrap. Remember this will not block anything. It will just add a few IPs to an, otherwise, unused ipset.

```bash
wan="dsl0"

# create the whitelist
ipset4 create whitelist
ipset4 add whitelist "IPs IN WHITELIST"

iptrap4 trap src 86400 \
	log "TRAP MYSQL" \
	inface "${wan}" proto tcp dport 3306 \
	except src ipset:whitelist


# ... rest of firehol.conf ...
```

Lets see what this statement says:

> Create an ip address trap (`iptrap`) on the ipset `trap` (the helper will create it), using the source (`src`) IP address of packets, coming in from the internet (`inface "${wan}"`) and going to mysql (`proto tcp dport 3306`) which are not in our whitelist (`except src ipset:whitelist`). For each packet matched and trapped, "TRAP MYSQL" will appear in the system logs (`log "TRAP MYSQL"`). Each IP address will remain in the ipset `trap` for `86400` seconds (a day).

You can apply this. It will not harm. Keep in mind that you need the latest firehol from github.

Once applied, on a remote console (not on your whitelist) run:

```bash
telnet YOUR_IP 3306
```

It doesn't matter that you don't have mysql. The firewall will work.

Now on your server, run on a console:

```bash
# ipset list trap
```

You should see the IP of the computer your run telnet from.

Once you have this working you can add more ports. I usually trap:

 - tcp/3306 (mysql)
 - tcp/21 (ftp)
 - tcp/22 (ssh)
 - tcp/23 (telnet)
 - tcp/3128 and tcp/8080 (proxy)
 - tcp/5038 (asterisk admin)
 - tcp/111 and udp/111 (portmap)
 - tcp/5060 and udp/5060 (SIP)
 - tcp/5900 (vnc)
 - tcp/1433 (mssql)
 - tcp/3389 and udp/3389 (ms rdp)


You can write a small loop if you dont want to write too much:

```bash

wan="dsl0"

# create the whitelist
ipset4 create whitelist
ipset4 add whitelist "IPs IN WHITELIST"

for x in tcp/3306 tcp/21 tcp/22 tcp/23 tcp/3128 tcp/8080 tcp/5038 tcp/111 udp/111 tcp/5060 udp/5060 tcp/5900 tcp/1433 tcp/3389 udp/3389
do
	iptrap4 trap src 86400 \
		log "TRAP ${x}" \
		inface "${wan}" proto ${x/\/*/} dport ${x/*\//} \
		except src ipset:whitelist
done

```

Now start your firewall and leave it running. After seconds you will start seeing IPs in the `trap` ipset and your logs.

Before blocking all these IPs we should prepare a way of unblocking, so that in case we get locked out, we will have a way to get back in.

---

## knock-knock

Using a very similar procedure we can create a method for removing ourselves from the `trap` ipset.

Lets see what this does:

```bash
iptrap4 knock1 src 30 state NEW \
	inface "${wan}" proto tcp dport 12345 \
	log "KNOCK 1"
```

This adds the ip address trap on ipset `knock1` for 30 seconds, using the source IP address of packets, which are part of NEW connections, coming in from the internet and going to port tcp/12345. It is very similar to what we have done so far.

Lets add another one:

```bash
iptrap4 knock2 src 30 state NEW \
	src ipset:knock1 proto tcp dport 23456 \
	log "KNOCK 2"
```

This one is tricky. Instead of saying `inface ${wan}` we said `src ipset:knock1`, so only the IPs already in `knock1` are eligible for knock 2.

And another step:

```bash
iptrap4 knock3 src 30 state NEW \
	src ipset:knock2 proto tcp dport 34567 \
	log "KNOCK 3"
```

This one allows all IPs already in knock2 to enter knock3.

You get the idea. We just copy IPs from ipset to ipset. Each knock needs a different dport and a different ipset. The timeout we give is very small. 30 seconds to get from knock to knock.

Of course we can add as many steps as we like.

Without doing anything more, we could say somewhere in the firewall:

```bash

...
	server ssh accept src ipset:knock3
...
```

Using just this, our ssh server will allow connections only from the IPs in knock3. And to get in knock3 to have to be in knock2... and in knock1... and move from knock1 to knock3 in 60 seconds (30 seconds per step).

We could have different servers requiring different levels of protection like this:

```bash

...
	server ssh accept src ipset:knock3
	server pptpd accept src ipset:knock1
...
```

Using the above, our pptpd requires just one knock, while ssh requires 3.

Now lets go back to "untrapping us".

There is another helper called `untrap`. It is the same with `trap` but it does not need a timeout. It can be used like this:

```bash
ipuntrap4 trap src state NEW \
	src ipset:knock3 proto tcp dport 45678 \
	log "UNTRAP"
```

This is the 4th step. Its a new dport. If you knock it, and you are in knock3 you will be removed from the `trap` ipset, the one we use for blacklisting IPs.

Lets see all the config together:

```bash

wan="dsl0"

# create the whitelist
ipset4 create whitelist
ipset4 add whitelist "IPs IN WHITELIST"


# auto-blacklisting
for x in tcp/3306 tcp/21 tcp/22 tcp/23 tcp/3128 tcp/8080 tcp/5038 tcp/111 udp/111 tcp/5060 udp/5060 tcp/5900 tcp/1433 tcp/3389 udp/3389
do
	iptrap4 trap src 86400 \
		log "TRAP ${x}" \
		inface "${wan}" proto ${x/\/*/} dport ${x/*\//} \
		except src ipset:whitelist
done

# knock knock
iptrap4 knock1 src 30 state NEW \
	inface "${wan}" proto tcp dport 12345 \
	log "KNOCK 1"

iptrap4 knock2 src 30 state NEW \
	src ipset:knock1 proto tcp dport 23456 \
	log "KNOCK 2"

iptrap4 knock3 src 30 state NEW \
	src ipset:knock2 proto tcp dport 34567 \
	log "KNOCK 3"

ipuntrap4 trap src state NEW \
	src ipset:knock3 proto tcp dport 45678 \
	log "UNTRAP"

```

Apply it and try it.
Attempt to get into the `trap` ipset (you will not be locked out) and knock the ports in sequence to get out.

Once you are confident that it works, lets try to apply some blocking.

## Blacklisting

Just one command will blacklist all the IPs in the `trap` ipset.

> Before adding this command, please make sure that you have tried to enter and leave the `trap` ipset successfully.
> **The position** you will add this command is important. You have to put it below the `untrap` one. If you put it above, you will not be able to be untrapped.

```bash
blacklist4 full log "BLACKLIST TRAP" \
        inface "${wan}" src ipset:trap \
        except src ipset:whitelist
```

It is easy to understand what this does. `except src ipset:whitelist` is redundant, I know. The ipset `trap` cannot have any of the IPs of the ipset `whitelist` since all the commands that add IPs to `trap` have already done this check. I add it because it is better to be safe than sorry. You never know if during some misconfiguration you are going to do tomorrow an IP of the whitelist enters the `trap`.

**Remember, add the blacklist below the `ipuntrap`.**

This is it. Network scanning blacklisting and knock functionality.

Lets now move to trapping single host port scans.

## Single host port scans

