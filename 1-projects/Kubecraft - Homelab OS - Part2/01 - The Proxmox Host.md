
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

The system has had Ubuntu Server installed already on ssd. Debian was installed alongside on the nvme first.

- root user in `hpmini03 (proxmox)` LastPass


ssh pubkey

```bash
root@hpmini03:/# ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub 256 SHA256:WmGMBUnK4JQ/C9A6+H1613bLJ4n41Fl1uHk4+RkrMeA root@hpmini03 (ED25519)
```



Proxmox installed, UI available at https://192.168.1.233:8006/ (login with root)

and via Tailscale https://10.160.0.1:8006/

As a client use the castra VM, on my work Mac I can't use Tailscale

```bash
# install on VM homelab-os-pt2
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --accept-routes --accept-dns=false
ip route get 10.160.0.1
```

| Check     | Result                                                                            |
| --------- | --------------------------------------------------------------------------------- |
| Boot      | Proxmox from the NVMe by default (`BootOrder: 000F,000A`), kernel `7.0.14-37-pve` |
| Network   | `vmbr0` on `10.160.0.1/24`, one NAT rule, no `interfaces.new`                     |
| Firewall  | Running; SSH and the Proxmox UI open only to your LAN and tailnet                 |
| Tailscale | Route `10.160.0.0/24` active, and PR #12 is merged                                |
| Storage   | `local-lvm` empty and ready, about 174 GiB                                        |


