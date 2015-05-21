# dnsbl-ipset.sh

The tool `dnsbl-ipset.sh` is part of FireHOL v3. You can find it at the [contrib directory of the distribution](https://github.com/ktsaou/firehol/blob/master/contrib/dnsbl-ipset.sh).

This tool tries to figure out a blocklist (a list of IPs that should be blocked at the firewall level) using DNSBLs.

As you may know DNSBLs are used for detecting spam messages. How DNSBLs can help at a firewall level?

Well, it turns out that email spammers are using the same IPs with attackers. Spammers **and attackers** use open proxies, worms, control and command hosts, etc to send spam and **attack** other networks. There is a big overlap.

Of course, detecting bad guys using DNSBLs introduces the same problem with spam email: there will be **false positives**, and since we are going to apply this at a firewall level, where we cannot pattern match the content, these false positive might be a lot.

Then why do we really need this?

Consider this example:

> Your web servers are under attack. Attackers are coming from thousands or random IPs all over the internet. They are doing normal web requests, like your legit users/customers, **but a lot more**. You normally have 20.000 posts per day, but now you have 500.000 ! Your systems are filling up with fake data / orders / comments / posts / transactions.
> What can you do? How can you tell which are the good ones and which are the bad ones?

To solve this problem you will go through a series of steps:

1. You will examine if the attackers are using just a few IPs. You will be disappointed when you will realize that each of the fake posts was submitted from an IP that has been used just once today and once yesterday. So you cannot use the rate of requests per IP to detect them.

2. Next, you will search for available blocklists on the net, hopping that these blocklists will match the attackers IPs. You will use FireHOL's [update-ipsets.sh](https://github.com/ktsaou/firehol/blob/master/contrib/update-ipsets.sh) to activate most or all [supported ipsets](https://github.com/ktsaou/blocklist-ipsets). You will be disappointed again, when you will realize that these blocklists managed to stop only 50% to 80% percent of the attack.

What is next?

A better captcha? This is bypassable (see the Xrumer software and the dozens of captcha decoding companies).

A better application? Probably. If you analyze the data the attackers submit and your web server logs, you may find a few patterns the attackers use, but your legit users do not. **You should do this analysis** and if you are lucky enough, you may find some patterns easily. A solution however may need some time to be developed and deployed.

This attack is sustained. It will destroy your service if it continues for a long time.

This is where `dnsbl-ipset.sh` comes into the picture.

Instead of shutting down your service to find how to defend yourself, you can use this tool to generate a blocklist that most probably will detect all the bad guys. Unfortunately it will include a few (or a lot) legit users in it, depending on how aggressive you want to be.

## How it works

This program will tail the iptables kernel log, extract SRC/DST IP addresses from it, do DNSBL lookups for them, score them and according to this score add them to an ipset. This ipset may be used by a firewall rule to block further access or just redirect the users to a different page instructing them how to contact you for unblocking them.

So, initially an attacker will get access, but after **a few seconds** (after 5-10 seconds according to my tests), his IP might be blocked.

`dnsbl-ipset.sh` itself just manipulates ipsets. **It does not alter your firewall - it does not generate or execute iptables statements**.

