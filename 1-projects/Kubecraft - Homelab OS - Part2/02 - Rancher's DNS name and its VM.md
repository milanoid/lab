DNS records https://github.com/milanoid-labs/milanoid-net-terraform/pull/14

VM ID 100 (4 CPU, 8GB RAM)

- ISO: https://releases.ubuntu.com/26.04/ubuntu-26.04.1-live-server-amd64.iso
- created manually in Proxmox UI
```bash
# priority
qm set 100 --cpuunits 1000
qm config 100
```

- run the ubuntu server install wizard, user milan (password in praetorium LastPass )

ubuntu VM access

```bash
# from devcontainer
ssh milan@10.160.0.240

milan@praetorium:~$ df -h /
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv   45G  7.4G   36G  18% /
```