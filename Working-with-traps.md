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


## Whitelist

Before we proceed you should create a whitelist. The whitelist should include all IPs you know that should never be blacklisted for any reason.

```bash
# create the whitelist
ipset4 create whitelist
ipset4 add whitelist "IPs IN WHITELIST"
```


