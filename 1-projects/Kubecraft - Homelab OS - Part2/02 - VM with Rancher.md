DNS records https://github.com/milanoid-labs/milanoid-net-terraform/pull/14

VM ID 100 (4 CPU, 8GB RAM)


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
```