# General Information
Entware-3x has a universal Debian installer that supports armv5, armv7, mips, mipsel, x64 feeds and different Debian codenames -stable(or jessie now), oldstable (wheezy), testing (stretch), unstable (sid). Installer is based on debootstrap openwrt (and debian) package and three more scripts. Installer works online. 
Prerequisites - your device needs internet connection and the latest busybox package installed -  1.25.1-2a or higher. Another option is to use extra packages installed - ar, coreutils-chroot, coreutils-readlink, xz.
The installation time varies from 5 minutes on Intel Atom NAS TO 25 minutes on armv5 device.

# Installation
1. update your entware packages list and packages

```
opkg update
opkg upgrade
```