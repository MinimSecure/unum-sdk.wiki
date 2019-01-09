In addition to platform-specific `.ipk` packages, each release has pre-built OpenWrt images for some platforms.

[Download now][2] from the Releases page.

## What's included

The images are based on OpenWrt 18.06.1 (kernel 4.9 or 4.14) and have the Unum agent preinstalled, along with the following packages:
* busybox, firewall, fstools, ip6tables, iptables, iwinfo, uci
* dnsmasq, dropbear, hostapd-common
* luci, luci-ssl, luci-theme-bootstrap, luci-theme-material

> These images are generated with CircleCI using the [openwrt-builder][1] project.

## Platforms

Pre-built images are created for the following platforms:
* GL.iNet AR300M
* GL.iNet B1300
* TP-LINK Archer C7 v2
* TP-LINK Archer C7 v4
* Linksys WRT1900ACS

## Other platforms

Don't see your platform? [Open an Issue][3] on the Unum SDK repository with the platform you're interested in.


[1]: https://github.com/MinimSecure/openwrt-builder
[2]: https://github.com/MinimSecure/unum-sdk/releases/latest
[3]: https://github.com/MinimSecure/unum-sdk/issues/new