For using fail2ban together with FireHOL, if you have a recent version of fail2ban and ipset installed, modify the jail.local file as follows:

    [DEFAULT]
    banaction = iptables-ipset[type=multiport]
    banaction_allports = iptables-ipset[type=allports]

fail2ban then creates and manages its own ipsets (named f2b-xxxx). Don't use ipset names within your own scripts starting with f2b- to avoid naming conflicts.
This solution was tested with CentOS 7.3 and fail2ban 0.9.6 .
To avoid problems with two independent processes (FireHOL and fail2ban) using the iptables command, a recent version of iptables (>= 1.4.20) with the -w switch should be used (stock CentOS 7 is ok, CentOS 6 unfortunately not). fail2ban already does this by default on CentOS 7, for FireHOL it might be necessary to add the following line to /etc/firehol/firehol-defaults.conf (adapt the iptables path according to your distro):

    IPTABLES_CMD="/sbin/iptables -w"

To ensure that fail2ban reinserts its iptables rules **after** restarting FireHOL, there are 2 solutions:

 - Using ` postprocess2` (requires firehol 3.1.6+): add the following line to the end of your firehol.conf script `    postprocess2 -warn /bin/fail2ban-client restart || return 1` (double-check that this is the correct path for ` fail2ban-client` as it will fail silently, and your fail2ban rules would not be applied)
 - Using a systemd override file for the fail2ban service (this is the recommended method if you use a systemd-based distribution): create ` /etc/systemd/system/fail2ban.service.d/override.conf` (or do `systemctl edit fail2ban`) with the following contents, then run `systemctl daemon-reload` to load the unit file override. This change ensures that fail2ban rules are properly deleted _before_ restarting firehol, and correctly applied _after_ firehol has finished starting up.

```ini
[Unit]
# Starting fail2ban will automatically start firehol before it.
# Stopping firehol will automatically stop fail2ban before it.
BindsTo=firehol.service
After=firehol.service
```

You can confirm that fail2ban rules are properly applied by looking at configured jails with `fail2ban-client status`  and looking for matching rules in `iptables -nvxL`.


