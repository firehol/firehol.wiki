# FireHOL support for ipset

`ipset` is command line utility that allows the firewall admins to manage large lists of IPs.

`ipset` is independent of `iptables`. Once a collection of IPs has been created with `ipset`, `iptables` and FireHOL can use it. Adding or removing IPs to/from the collection, does not need any change at the firewall. Collections are manipulated by the ipset command and the firewall will automatically use the new IPs.

An `ipset` collection is defined by its name. To create an new collection run on a shell:

```sh
ipset create NAME hash:ip
```

- `NAME` is the name of the collection.
- `hash:ip` is the method of storing and searching the collection. Mainly 2 types are used: `hash:ip` for a collection of individual IPs and `hash:net` for a collection of networks. The difference is how efficient the storage of the collection will be and how fast the kernel will search in the collection for matching packets.

To see the active collections, run:

```sh
ipset list -n
```

`-n` is required to show just the names. Without it, `ipset` will also dump the entire collection.

To add IPs to our collection, run:

```sh
ipset add NAME 1.2.3.4
```

to delete IPs from our collection, run:

```sh
ipset del NAME 1.2.3.4
```

Check the manual page of `ipset` for more information.

---

FireHOL support for `ipset` has two aspects:

## Matching ipset collections in FireHOL rules

FireHOL can use ipset collections for matching packets in all its statements. They are part of the `src` and `dst` keywords. For example, to allow smtp requests from all the clients in a collection, use:

```sh
server smtp accept src ipset:NAME
```

To all the servers IPs of a collection:

```sh
server smtp accept dst ipset:NAME
```

Matching both clients' and servers' IPs is also possible:

```sh
server smtp accept src ipset:NAME dst ipset:NAME
```

You can actually use `ipset:NAME` like an IP, in all statements:

```sh
blacklist full ipset:BADGUYS
...
transparent_squid 3128 "root squid proxy" inface eth0 \
         src ipset:mylans \
         dst not ipset:servers_that_dont_like_proxies
...
mark 1 OUTPUT dst "ipset:NAME 1.2.3.4"
...
server smtp accept src "1.2.3.4 ipset:NAME1 ipset:NAME2" \
                   dst not "ipset:NAME3 5.6.7.8 ipset:NAME4 10.1.2.3"
```

The good thing about `ipset` is that you can manipulate the IPs without restarting the firewall. Just add or remove IPs or networks with the `ipset` command, and immediately the firewall will use the new IPs.

The bad thing is that the `ipset` collection must exist before activating the firewall. This why FireHOL can initialize the `ipset` collections for you:

## Defining ipset collections in FireHOL

