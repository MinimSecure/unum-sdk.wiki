> This page is incomplete.

The Unum SDK is made of different components:

- Build scripts written in Makefile and bash
- Unum agent source code written in C
- Platform-specific Makefiles and source code
- Distribution build scripts
  - `.deb` creation using debhelper
  - Build and runtime containers using Docker

Additionally, some external components:

- minim-openwrt-feed for building Unum for OpenWrt targets.
- iwinfo-lite, a fork of the OpenWrt utility without uci or ubus.

---

TODO:

- How to compile, build process
- Hacking on an installed agent setup
- Contributing guide
