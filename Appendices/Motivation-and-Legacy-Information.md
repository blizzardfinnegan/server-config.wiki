# Web Proxy Frontend Decisions
In previous iterations of the server, reverse-proxying was done through Nginx Proxy Manager.
While this exposes a useful GUI for management of proxies and endpoints, the underlying configuration mechanism was somewhat obfuscated, making backup and recovery situations difficult to impossible.
Additionally, development on the project is performed primarily by a single individual, making updates slow and the future of the project somewhat uncertain. 

# OS Design Decisions
Debian's packages are updated in the following situations:
- Security updates provided by the Debian Security Team, courtesy of `stable-security` package repository
- Maintainer-provided updates with weak stability guarantees, coutesy of `stable-backports` package repository
- Maintainer-provided updates with strong stability guarantees, courtey of point releases in the default `stable` package repository
- Maintainer-proposed updates which will eventually be added to the aforementioned point release, courtesy of the `stable-updates` package repository

In the Debian 12 install of `snowglobe`, all of these package repositories have been enabled, as all are enabled by default. 
However, as `stable-updates` are not necessary, they will be disabled.
Additionally, `stable-backports` was particularly useful for installing a supported version of the kernel, and it's related ZFS package. 
`snowglobe` contains an Intel Arc A380 GPU, useful for its highly efficient transcoding engine and AV1 support. 
However, as this hardware is relatively new, it requires a Linux kernel version of [at least 6.2](https://www.phoronix.com/news/Linux-6.2-Released), while Debian 12 uses kernel version 6.1. 
This was resolved by installing a `stable-backports` kernel. 
With the release of [Debian 13 (codenamed Trixie)](https://www.phoronix.com/news/Debian-13.0-Released), a backports kernel is no longer necessary. 

