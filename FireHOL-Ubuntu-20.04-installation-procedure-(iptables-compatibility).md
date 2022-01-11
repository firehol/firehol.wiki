# Preface

This is an untested, first-draft "guess" I put together (so I can finalize my team's FireHOL install procedure(s)) after reading about U20.04 compatibility issues at the references below. I'm asking the FireHOL community to review. ~johnnyutahh, 2020-09-23

# Procedure for new installs, no legacy iptables rulesets/data

```
update-alternatives --set iptables /usr/sbin/iptables-legacy
update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy
apt-get install firehol firehol-tools
```

Then configure settings as per https://firehol.org/documentation/#firehol.

# references

* https://github.com/firehol/firehol/issues/352#issuecomment-481594540
* https://github.com/firehol/firehol/issues/352
* https://github.com/firehol/firehol/issues/431