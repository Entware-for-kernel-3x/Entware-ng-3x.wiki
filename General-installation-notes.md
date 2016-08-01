Entware-3x system library is specially modified (patched) so that standard linux files that are normally located in `/etc` folder are now located in `/opt/etc/folder`. To simplify things let's consider /etc/passwd file. It normaly looks something like

```
root:$1$XXDF5YS1$MK7Si8qDcktE2OYRqDWic/:0:0:root:/root:/bin/sh
nobody:*:65534:65534:nobody:/dev/null:/dev/null
```

This file has user names, encrypted paswords and other information.

We call standard Entware installation the case, when /opt/etc/passwd (shadow,group,gshadow,shells) files are symbolic links to the equivalent files in /etc folder. When Entware binaries needs to access /opt/etc/passwd file it in fact accesses /etc/passwd file. This is equivalent of Entware-ng behaviour.

We call alternative Entware installation the case when /opt/etc/passwd and /opt/etc/group are real files (not symlinks). Entware binaries use user? group names, passwords from these files. They can be different from firware ones. The original firmware has admnin as a superuser, Entware has always root as a superuser. Alternative installation is more flexible, but need a little more understanding what is going on. We recommend to install Entware ssh server in this case. The superuser root has password 12345 that can be changed after the first login and is independent from system firmware.
---