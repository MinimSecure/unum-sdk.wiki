> This page is incomplete.

The Unum SDK is made of different components:

- Build scripts written in Makefile and bash
- Unum agent source code written in C
- Platform-specific Makefiles and source code
- Distribution build scripts
  - `.deb` creation using debhelper
  - Build and runtime containers using Docker
  - Check [README-dist.md][4] for additional information.

Additionally, some external components:

- [minim-openwrt-feed][1] for building and installing Unum on devices running OpenWrt.
- [iwinfo-lite][2], a fork of the OpenWrt utility without uci or ubus.
- [openwrt-builder][3] is used to build pre-configured OpenWrt images and binary packages.

---

TODO:

- How to compile, build process
- Hacking on an installed agent setup
- Contributing guide

[1]: https://github.com/MinimSecure/minim-openwrt-feed
[2]: https://github.com/MinimSecure/iwinfo-lite
[3]: https://github.com/MinimSecure/openwrt-builder
[4]: https://github.com/MinimSecure/unum-sdk/blob/master/dist/README-dist.md
