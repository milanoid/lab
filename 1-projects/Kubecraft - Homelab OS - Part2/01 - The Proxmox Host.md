
~~Option 1 - rent from Hetzner ~ 100 euro per month~~
Option 2 - hpmini03 with CPU bump to i7-7700t and 32 GB RAM

Todo

- [x] memory bump
- [x] cpu + thermal paste
- [ ] sell old i3-7100t and 2x8 GB so-dimm ddr4

---


I'll use hpmini03 as my Proxmox host, no Hetzner renting:

1. hw limits (i7-7700T - ok, 32 GB memory - tight, 1 nvme + 1 ssd - doable)
2. hostname stays `hpmini03`, domain will be `hpmini03.milanoid.net`



### Install Proxmox

#### Disk layout

nvme will have the OS Debian with 180 GB thin pool `data` (holds VM disks)


