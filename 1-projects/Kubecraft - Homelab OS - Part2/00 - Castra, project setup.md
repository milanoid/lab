
https://github.com/mischavandenburg/castra - replacement for devpod

at the time of doing the course the Castra not supported on macOS -> i'll use a VM@proxmox 

- Virtual Machine 301 (homelabos-pt2)
- `ssh homelabos-pt2`


### ssh config with ssh agent


```bash
# ~/.ssh/config
# forwards ssh keys from agent to the vm
Host homelabos-pt2
  User milan
  HostName 192.168.1.237
  ForwardAgent yes
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_rsa
```

- having this I can authenticate to the GitHub:

```bash
milan@homelabos-pt2:~/homelab-os-2$ ssh -T git@github.com
Hi milanoid! You've successfully authenticated, but GitHub does not provide shell access.
```


### Mischa's project files in the VM

`~/homelab-os-2` - with Mischa's project files

```bash
milan@homelabos-pt2:~/homelab-os-2$ ls
README.md  kubeconfig  kured  mise.toml  scripts  terraform

mise trust
castra up

# connect to container
castra ssh homelab-os-2
```


### repo

- [x] https://github.com/milanoid-labs/homelab-os-2
- [x] init project files pushed


### dev env in the devcontainer

- [x] neovim with my config https://github.com/milanoid-labs/homelab-os-2/pull/2

+

```bash
# ~/.config/castra/config.yaml in the vm where 
dotfiles:
  repo: git@github.com:you/dotfiles.git
  install: sudo apt-get update && sudo apt-get install -y stow && stow -t ~ nvim
```



```shell
castra up homelab-os-2 --recreate
```

fixing up nvim (errors on Mac) + updates

- [x] https://github.com/milanoid/dotfiles/pull/2
- [x] https://github.com/milanoid-labs/homelab-os-2/pull/3

### ai system prompt

- [x] https://github.com/milanoid-labs/homelab-os-2/blob/main/homelab-os-2-support-prompt.md

```bash

```

----





