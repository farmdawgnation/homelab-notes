# RPi Remote Recovery Shell

I needed a remote recovery shell for my homelab to make it easier to rebuild
all my homelab nodes whenever I want. I have a KVM tool that I can use to get
KVM access to the nodes directly, but it's not a _wonderful_ experience and
the multi-way KVM connector I use doesn't really support remote control in
the way I would like.

## Prerequisites

* A DHCP server / firewall capable of supporting pxe booting over a network
  * I've used pfsense and opnsense, but anything that meets these criteria
    should do.
* A copy of the most recent piCore Linux
  * piCore is an arm variant of tinyCore, a ram-only Linux distro
  * the image you download contains the root fs and the required boot folders
  * you'll need to load the files in the img to the root of the tftp server,
    but this option is configurable with raspberry pi eeprom optoions

## Modifications

In order to support this the following process is followed:

* Download a copy of the rootfs gzip
* gunzip it
* extract using cpio
  * `sudo cpio -i -H newc -d < rootfs...`
* create the tce builtins folder from the root
  * `sudo mkdir -p tmp/builtin/optional`
* download tcz extensions to the `tmp/builtin/optional` folder
* create `tmp/builtin/onboot.lst` and list extensions to load on boot
* edit `/etc/shadow` to set a password for `tc` or add authorized keys to the tc user
* Repack the rootfs
  * `sudo find | sudo cpio -o -H newc | gzip -2 > ../rootfs.gz`
* Upload the new rootfs to the netboot server
