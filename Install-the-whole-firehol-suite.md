This is the script you will need to install the latest versions of `firehol` (all tools: `firehol`, `fireqos`, `update-ipsets`, `link-balancer`, `vnetbuild`), `iprange` and `netdata`, on any Linux system.

You have to have a basic build environment in place. To achieve that please use the package manager of your distribution to install the following packages:

```sh
# Debian / Ubuntu
apt-get install zlib1g-dev uuid-dev libmnl-dev gcc make git autoconf autogen automake pkg-config traceroute ipset curl nodejs zip unzip jq ulogd autoconf-archive firehol

# Centos / Fedora / Redhat
yum install zlib-devel libuuid-devel libmnl-devel gcc make git autoconf autogen automake pkgconfig traceroute ipset curl nodejs zip unzip jq ulogd
```

---

Once you have the above installed, save this to a file (e.g. `install-all-firehol.sh`) and run it (e.g. `bash install-all-firehol.sh`) to install the whole firehol suite ([click here to download it](https://raw.githubusercontent.com/firehol/netdata-demo-site/master/install-all-firehol.sh)):

```sh
#!/bin/bash

LC_ALL=C

# you need to install a basic build environment
# this is for ubuntu, change it according to your needs for other systems
# apt-get install zlib1g-dev uuid-dev libmnl-dev gcc make git autoconf autogen automake pkg-config traceroute ipset curl nodejs zip unzip jq ulogd autoconf-archive firehol || exit 1

for x in iprange firehol netdata
do
    if [ ! -d /usr/src/${x}.git ]
        then
        echo "Downloading (git clone) ${x}..."
        git clone https://github.com/firehol/${x}.git /usr/src/${x}.git || exit 1
    else
        echo "Downloading (git pull) ${x}..."
        cd /usr/src/${x}.git || exit 1
        git pull || exit 1
    fi
done

echo
echo "Building iprange..."
cd /usr/src/iprange.git || exit 1
./autogen.sh || exit 1
./configure --prefix=/usr CFLAGS="-O2" --disable-man || exit 1
make clean
make || exit 1
make install || exit 1

echo
echo "Building firehol..."
cd /usr/src/firehol.git || exit 1
./autogen.sh || exit 1
./configure --prefix=/usr --sysconfdir=/etc --localstatedir=/var --disable-man --disable-doc || exit 1
make clean
make || exit 1
make install || exit 1

echo
echo "Building netdata..."
cd /usr/src/netdata.git || exit 1
./netdata-installer.sh

```

Using this script, you will have:

- git clones of the sources in `/usr/src` (one directory per package)
- the firehol packages will be installed in the system paths

The same script can be used to update all the tools at any time.