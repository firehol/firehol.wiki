For using fail2ban together with FireHOL, if you have a recent version of fail2ban and ipset installed, modify the jail.local file as follows:

    [DEFAULT]
    banaction = iptables-ipset-proto6-allports
fail2ban then creates and manages its own ipsets (named f2b-xxxx). Don't use ipset names within your own scripts starting with f2b- to avoid naming conflicts.
This solution was tested with CentOS 7.3 and fail2ban 0.9.6 .
To avoid problems with two independent processes (FireHOL and fail2ban) using the iptables command, a recent version of iptables (>= 1.4.20) with the -w switch should be used (stock CentOS 7 is ok, CentOS 6 unfortunately not). fail2ban already does this by default on CentOS 7, for FireHOL it might be necessary to add the following line to /etc/firehol/firehol-defaults.conf (adapt the iptables path according to your distro):

    IPTABLES_CMD="/sbin/iptables -w"

To ensure that fail2ban reinserts its iptables rules after restarting FireHOL, add the following line to the end of your firehol.conf script:

    postprocess -warn /bin/fail2ban-client reload || return 1
---

