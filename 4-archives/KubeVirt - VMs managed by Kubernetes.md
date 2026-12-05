with GitHub Action self-hosted runners


# Plan

To an existing runner group (pod based via [ARC](https://github.com/actions/actions-runner-controller)) add another group of self-hosted runners on an ephemeral VMs.

Create a new K3s node `kubevirt01` on a large Proxmox VM (4 vCPU, 12 GB). On this node install [KubeVirt](https://kubevirt.io/), custom Autoscaler (based on [ScaleSet library](https://github.com/actions/scaleset)).


The runner VM image to be built and stored in Nexus registry (if not possible fallback to ghcr).


### Side-quests

- [ ] nexus-config-terraform repo



---

## Step 1a: Create the VM on Proxmox


**What**: one Ubuntu 24.04 VM that will become a k3s worker. KubeVirt will later start the runner VMs inside it.

**Why** a VM inside Proxmox: KubeVirt runs VMs as pods on a Kubernetes node, and that node needs /dev/kvm. Proxmox has nested virtualisation turned on (I checked: kvm_intel nested=Y). If we pass the CPU's virtualisation feature through to this VM, it can run its own VMs. The Proxmox host itself stays a plain hypervisor.


```bash
# ssh proxmox
# 1. Download the Ubuntu cloud image. It is already in qcow2 format; naming it .qcow2 makes that explicit.
wget -O /var/lib/vz/import/noble-server-cloudimg-amd64.qcow2 \
  https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
  
  
# 2. Create the empty VM shell
qm create 300 --name kubevirt01 --ostype l26 --machine q35 \
  --cpu host --cores 4 --memory 12288 --balloon 0 \
  --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-single \
  --agent enabled=1 --onboot 1 --serial0 socket --vga serial0

# - --cpu host is the key flag. It passes Intel VT-x (vmx) through so the guest gets /dev/kvm. The default x86-64-v2-AES CPU type hides it.

# - --balloon 0 gives the VM a fixed 12 GB. If Proxmox reclaimed memory from it, the nested runner VMs would be the ones to suffer, and badly.

# - --serial0 socket --vga serial0 lets qm terminal 300 work if networking breaks.


# 3. Attach the disk (imported from the cloud image) and grow it to 100 GB
qm set 300 --scsi0 local-lvm:0,import-from=/var/lib/vz/import/noble-server-cloudimg-amd64.qcow2,discard=on,ssd=1,iothread=1
# scsi0: successfully created disk 'local-lvm:vm-300-disk-0,discard=on,iothread=1,size=3584M,ssd=1'

qm resize 300 scsi0 100G

# Size of logical volume pve/vm-300-disk-0 changed from 3.50 GiB (896 extents) to 100.00 GiB (25600 extents). Logical volume pve/vm-300-disk-0 successfully resized.

qm set 300 --boot order=scsi0

# update VM 300: -boot order=scsi0


# 4. Cloud-init: user, SSH key, static IP

# copy my Mac's pub key to proxmox first
scp ~/.ssh/id_rsa.pub root@192.168.1.200:/root/kubevirt01.pub

qm set 300 --ide2 local-lvm:cloudinit
qm set 300 --ciuser milan --sshkeys /root/kubevirt01.pub \
  --ipconfig0 ip=192.168.1.234/24,gw=192.168.1.1 \
  --nameserver "192.168.1.232 8.8.4.4"
qm start 300
```


Access the VM `kubevirt01` 

```bash
# IP: 192.168.234, assigned via mac address in router
ssh kubevirt01
```


cloud-init

```bash
# cloud-config
sudo cat /var/lib/cloud/instance/user-data.txt

# logs
sudo cat /var/log/cloud-init*.log

# cloud-init managed via systemd serviec
sudo systemctl status cloud-init.service
```



## Step 1b: Prepare the OS (before it joins k3s)

```bash
# Fix 1: qemu-guest-agent
sudo apt-get update && sudo apt-get install -y qemu-guest-agent
sudo systemctl start qemu-guest-agent

# Fix 2: a unique iSCSI initiator name
sudo systemctl start iscsid
sudo grep -v '^#' /etc/iscsi/initiatorname.iscsi   # should now show InitiatorName=iqn.2004-10.com.ubuntu:01:<random>

# InitiatorName=iqn.2004-10.com.ubuntu:01:5bec92359e9a

# Why: CLAUDE.md requires every node to have a unique /etc/iscsi/initiatorname.iscsi. The synology-csi node plugin (a DaemonSet) will start on this node, and if two nodes shared an IQN, the NAS would treat them as one initiator. The cloud image ships the placeholder GenerateName=yes, and the first iscsid start replaces it with a random IQN. Runner VMs don't use iSCSI, but this keeps the node consistent with the rest of the cluster.

# Fix 3: static /etc/resolv.conf (the pi-hole trap)
sudo rm /etc/resolv.conf
printf '# Static on purpose: bypasses the systemd-resolved stub (127.0.0.53), which\n# pi-hole klipper-lb iptables rules hijack; see homelab-cluster memory/pihole trap.\nnameserver 1.1.1.1\nnameserver 1.0.0.1\nsearch milanoid.net\n' | sudo tee /etc/resolv.conf

getent hosts github.com


# reboot
ls /var/run/reboot-required && sudo reboot
```


## Step 1c: install k3s agent v1.37.1+k3s1, join the cluster



```bash
# 1. On hpmini01:
ssh -t hpmini01 'sudo k3s token create --ttl 1h --description kubevirt01-join'

# 2. Write the k3s config (on kubevirt01)
sudo mkdir -p /etc/rancher/k3s
sudo nano /etc/rancher/k3s/config.yaml     # paste the content below, insert the token

---
server: https://192.168.1.231:6443
token: <agent-token>
node-label:
  - homelab.milanoid.net/kubevirt-runners=true
node-taint:
  - homelab.milanoid.net/kubevirt-runners=true:NoSchedule
---

sudo chmod 600 /etc/rancher/k3s/config.yaml



# 3. Install the agent, same version as the cluster
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.37.1+k3s1 INSTALL_K3S_EXEC=agent sh -
systemctl status k3s-agent --no-pager | head -5


# 4. Add the worker role label (from your Mac, admin context)
kubectl label node kubevirt01 node-role.kubernetes.io/worker=worker
```


fix for system-upgrade-controller - so the new node gets updated



---


## Step 2: install kubevirt operator

vendored CRD: copy the code from upstream to my repo

- [x] https://github.com/milanoid-labs/homelab-cluster/pull/689
- [x] https://github.com/milanoid-labs/homelab-cluster/pull/690


smoke test: `smoke-cirros.yaml`
```yaml
# Throwaway KubeVirt smoke test. Not for git.
#   kubectl apply -f smoke-cirros.yaml   ...   kubectl delete -f smoke-cirros.yaml
apiVersion: kubevirt.io/v1
# VirtualMachineInstance = one running VM, like a bare Pod: gone when it stops.
# (A VirtualMachine is the Deployment-like wrapper that restarts it; runners won't need that.)
kind: VirtualMachineInstance
metadata:
  name: smoke-cirros
  namespace: default
spec:
  # The CR's workloads.nodePlacement only placed virt-handler. Each VMI needs its own
  # selector + toleration to reach the tainted node. The scaler will set these too.
  nodeSelector:
    homelab.milanoid.net/kubevirt-runners: "true"
  tolerations:
    - key: homelab.milanoid.net/kubevirt-runners
      operator: Exists
      effect: NoSchedule
  terminationGracePeriodSeconds: 0
  domain:                       # "domain" = libvirt's word for the virtual machine's hardware
    cpu:
      cores: 1
    memory:
      guest: 128Mi              # RAM the guest sees; the pod requests a bit more for QEMU itself
    devices:
      disks:
        - name: rootdisk
          disk:
            bus: virtio         # paravirtual disk: fast, guest knows it's virtual
        - name: cloudinit
          disk:
            bus: virtio
      interfaces:
        - name: default
          masquerade: {}        # VM gets NAT'd behind the pod IP (simplest, works with flannel)
  networks:
    - name: default
      pod: {}
  volumes:
    - name: rootdisk
      containerDisk:            # the disk image shipped inside a container image
        image: quay.io/kubevirt/cirros-container-disk-demo:v1.9.1@sha256:ebdb8d8b9b480f6ee7664ed3fdde8428767664f507d98f94090edeff04d7ebf2
    - name: cloudinit
      cloudInitNoCloud:         # same NoCloud mechanism Proxmox used for kubevirt01 in step 1a
        # Inline only because it's harmless. Runner VMs will use secretRef (JIT token).
        userData: |
          #!/bin/sh
          echo "kubevirt smoke test: cloud-init ran" > /dev/console
```


```bash
kubectl apply -f smoke-cirros.yaml
```

- starts a VM in VM :)
- managed by K3s Kubevirt Operator

#### virtctl

https://kubevirt.io/user-guide/user_workloads/virtctl_client_tool/

- allows to manage the vms running the GHA jobs
- these are short-lived
- do not confuse kubevirt VM with the Node VM running on Proxmox (`ssh kubevirt01`)

```bash
brew install virtctl

# or
kubectl krew install virt
```


to see console logs of the throwaway vm:

```bash
# didn't work
virtctl console smoke-cirros
```



---



## Step 3a: nexus-config


- [x] [nexus-config-terraform](https://github.com/milanoid-labs/nexus-config-terraform) repo https://github.com/milanoid-labs/milanoid-labs-terraform/pull/47
- [ ] side quest: make OIDC global for all tf repos: https://github.com/milanoid-labs/milanoid-labs-terraform/pull/48
- [ ] requires to apply OIDC (global) manually (can't be run in CI)

```bash
# in milanoid-labs-terraform/bootstrap/aws-oidc
tofuenv use 1.12.2
tofu plan
tofu apply
```



## 3b: Bootstrap the Nexus tofu user

setup nexus user `tofu` for the CI

```bash
read -rs -p "Nexus admin password: " NEXUS_ADMIN_PW; echo
TOFU_PW=$(openssl rand -base64 32 | tr -d '/+=' | cut -c1-32)

curl -sf -u "admin:${NEXUS_ADMIN_PW}" -X POST \
  http://192.168.1.204:8081/service/rest/v1/security/users \
  -H 'Content-Type: application/json' \
  -d "{\"userId\":\"tofu\",\"firstName\":\"OpenTofu\",\"lastName\":\"nexus-config-terraform\",
       \"emailAddress\":\"tofu@nexus.local\",\"password\":\"${TOFU_PW}\",
       \"status\":\"active\",\"roles\":[\"nx-admin\"]}" && echo "created"

# Local credentials file (same convention as ~/.config/milanoid-tailscale-terraform.env)
( chmod 600; cat > ~/.config/nexus-config-terraform.env <<EOF
export TF_VAR_nexus_username=tofu
export TF_VAR_nexus_password=${TOFU_PW}
export AWS_PROFILE=milanoid
EOF
)
unset NEXUS_ADMIN_PW TOFU_PW
```

- `read -rs` keeps the admin password out of your shell history and off the screen.
- The tofu password is random and never typed. It exists only in the env file, which umask 077 makes readable by you alone (mode 600).
- `TF_VAR_*` is the same convention as the tailscale repo. Tofu maps `TF_VAR_nexus_password` to `var.nexus_password` automatically.



```bash
source ~/.config/nexus-config-terraform.env
curl -s -o /dev/null -w '%{http_code}\n' -u "tofu:${TF_VAR_nexus_password}" \
  http://192.168.1.204:8081/service/rest/v1/security/users?userId=tofu    # expect 200
```




## 3c: nexus-config-terraform scaffolding


- [ ] PR https://github.com/milanoid-labs/nexus-config-terraform/pull/1

nexus provider [datadrivers/nexus](https://registry.terraform.io/providers/datadrivers/nexus/latest/docs)

```bash
# create repo secrets
source ~/.config/nexus-config-terraform.env
gh secret set TF_VAR_NEXUS_USERNAME -R milanoid-labs/nexus-config-terraform --body "$TF_VAR_nexus_username"
gh secret set TF_VAR_NEXUS_PASSWORD -R milanoid-labs/nexus-config-terraform --body "$TF_VAR_nexus_password"

# check
gh secret list -R milanoid-labs/nexus-config-terraform

```



## 3d: a push/pull test from my Mac


The test proves five things: login works through the Bearer/Basic path, ci-push can push, k8s-pull can pull, k8s-pull can't push, and a tag can't be overwritten.


- get password from tf state: `tofu output -raw ci_push_password`

```bash
source ~/.config/nexus-config-terraform.env
cd ~/repos/nexus-config-terraform && git switch main && git pull
tofuenv use 1.12.2 && tofu init -input=false >/dev/null

REG=192.168.1.204:8081
IMG=$REG/docker-hosted/smoke/busybox:test-1

# 1. ci-push: log in and push (password goes straight from state to stdin, never printed)
tofu output -raw ci_push_password | podman login --tls-verify=false -u ci-push --password-stdin $REG
podman pull docker.io/library/busybox:1.37.0
podman tag docker.io/library/busybox:1.37.0 $IMG
podman push --tls-verify=false $IMG                 # expect: success

# 2. ALLOW_ONCE: pushing the same tag again must be refused
podman tag docker.io/library/alpine:3.22 $IMG 2>/dev/null || { podman pull docker.io/library/alpine:3.22 && podman tag docker.io/library/alpine:3.22 $IMG; }
podman push --tls-verify=false $IMG                 # expect: error (repository does not allow updating assets)

# 3. k8s-pull: may pull, must NOT push
podman logout $REG
tofu output -raw k8s_pull_password | podman login --tls-verify=false -u k8s-pull --password-stdin $REG
podman rmi $IMG
podman pull --tls-verify=false $IMG                 # expect: success (the busybox one)
podman tag docker.io/library/busybox:1.37.0 $REG/docker-hosted/smoke/busybox:test-2
podman push --tls-verify=false $REG/docker-hosted/smoke/busybox:test-2   # expect: error (denied/403)

podman logout $REG
```


-  issue with podman login - Nexus Realms didn't have active _Docker Bearer Token Realm_
- [x] fix: https://github.com/milanoid-labs/nexus-config-terraform/pull/3



## 3e: Let containerd on kubevirt01 pull from Nexus

What: `/etc/rancher/k3s/registries.yaml` on `kubevirt01`. On every start, k3s turns this file into containerd's registry config.

Why it's needed:
- containerd defaults to HTTPS, and Nexus speaks HTTP. A mirror entry with an http:// endpoint tells it to use plain HTTP for this registry.
- When the scaler starts a runner VMI, it's containerd that pulls the containerDisk, not podman, not you. It needs the k8s-pull credentials.
- Only on kubevirt01: runner VMs only run there, so the other nodes don't need the credentials. Least privilege again.

Run from my Mac

```bash
cd ~/repos/nexus-config-terraform && source ~/.config/nexus-config-terraform.env
PW=$(tofu output -raw k8s_pull_password)

ssh kubevirt01 'sudo install -m 600 -o root -g root /dev/stdin /etc/rancher/k3s/registries.yaml' <<EOF
# containerd registry config for kubevirt01 (rendered by k3s at start). Not in git: holds the
# k8s-pull password (nexus-config-terraform: tofu output -raw k8s_pull_password).
mirrors:
  "192.168.1.204:8081":
    endpoint:
      - "http://192.168.1.204:8081"
configs:
  "192.168.1.204:8081":
    auth:
      username: k8s-pull
      password: "${PW}"
EOF
unset PW

ssh kubevirt01 'sudo systemctl restart k3s-agent && sleep 5 && systemctl is-active k3s-agent'
```

K3s agent after restart generates `hosts.toml` from the `/etc/rancher/k3s/registries.yaml` I have created in the previous step.


```bash
sudo cat /var/lib/rancher/k3s/agent/etc/containerd/certs.d/192.168.1.204:8081/hosts.toml
# File generated by k3s. DO NOT EDIT.
server = "https://192.168.1.204:8081/v2"
capabilities = ["pull", "resolve", "push"]

[host]

[host."http://192.168.1.204:8081/v2"]
  capabilities = ["pull", "resolve"]
```


- [ ] the same settings needed for other nodes, if I want to pull/push to docker registry on Nexus




The real test: you pull the image as containerd:

```bash
ssh kubevirt01 'sudo k3s crictl pull 192.168.1.204:8081/docker-hosted/smoke/busybox:test-1'
```




## step 4, the runner VM image


Unlike homelab-runner pod image, we need to build a VM image. 

Using [virt-customize](https://libguestfs.org/virt-customize.1.html) we start a helper VM, boot, install extra tools (gh tool ... etc) and save it as VM image with baked in tooling.


A new repo [kubevirt-scaleset](https://github.com/milanoid-labs/kubevirt-scaleset) + VM image build.

- [x] PR https://github.com/milanoid-labs/milanoid-labs-terraform/pull/49


give the new repo the Nexus push credentials. The workflow logs in as ci-push:


```bash
cd ~/repos/nexus-config-terraform && source ~/.config/nexus-config-terraform.env
tofu output -raw ci_push_password | gh secret set NEXUS_PUSH_PASSWORD -R milanoid-labs/kubevirt-scaleset
gh variable set NEXUS_PUSH_USERNAME -R milanoid-labs/kubevirt-scaleset --body ci-push
gh variable set NEXUS_REGISTRY      -R milanoid-labs/kubevirt-scaleset --body 192.168.1.204:8081
gh secret list -R milanoid-labs/kubevirt-scaleset   # check it really landed this time
```


- [x] PR with the image build https://github.com/milanoid-labs/kubevirt-scaleset/pull/1
- using [crane](https://michaelsauter.github.io/crane/index.html)
- pre-baked image - a disk the throwaway VM boot from
- the disk is built and tools (docker, gh tool... etc) installed without ever booting it! (`virt-customize`)
- it uses ubuntu cloud image (system installed, unlike the regular ubuntu image with install wizard)

- 1st build assigned to `hpmini01` - could take 40 - 120 minutes ...



On push to master - push containerImage to my nexus

- uses https://github.com/google/go-containerregistry
- push docker image w/o docker daemon, to avoid error on push to http only Nexus


Login/Pull docker image from my Nexus

using direnv's `.envrc` in `~/repos/kubevirt-scaleset`:

- password in Mac keychain
- also in tf state (must be in `~/.repos/nexus-config-terraform`):
   `tofu output -raw k8s_pull_password` 


```bash
# .envrc

# Nexus access for local work: pulling and inspecting runner VM images.
# The password lives in the macOS Keychain (item "nexus-k8s-pull"), never in this file.
export NEXUS_REGISTRY=192.168.1.204:8081
export NEXUS_USERNAME=k8s-pull

if NEXUS_PASSWORD=$(security find-generic-password -a k8s-pull -s nexus-k8s-pull -w 2>/dev/null); then
  export NEXUS_PASSWORD
else
  log_error "Keychain item nexus-k8s-pull not found (see the add-generic-password step)"
fi
```

```bash
# login
echo "$NEXUS_PASSWORD" | podman login --tls-verify=false -u "$NEXUS_USERNAME" --password-stdin "$NEXUS_REGISTRY"

# pull a test image
podman pull --tls-verify=false "$NEXUS_REGISTRY/docker-hosted/smoke/busybox:test-1"

# pull first VM image I built
podman pull --tls-verify=false 192.168.1.204:8081/docker-hosted/homelab-runner-vm:20261018-312c244-6.1@sha256:1b51dcf00a27b43d2fe6256afead8a1cc3491e20948bb0747d3585142c7165d6
```




##  step 5, a new GitHub App for the scaler



What it is and why: the scaler needs to talk to GitHub as your org. It has to:
- create the scale set homelab-vm;
- hold the long-poll session that reports queued jobs;
- create one-time runner registrations (JIT configs);
- remove runners that never came online.


- Name: `milanoid-labs-kubevirt-runners`
- Homepage URL: https://github.com/milanoid-labs/kubevirt-scaleset
- Permissions: only one: Organization permissions → Self-hosted runners: Read and write.

https://github.com/organizations/milanoid-labs/settings/apps/milanoid-labs-kubevirt-runners

- GH app private key in `~/.config/kubevirt-scaleset/github-app.pem`
- Also in LastPassword


optional - check that the key belongs to the app
```bash
KEY=$HOME/.config/kubevirt-scaleset/github-app.pem
b64() { openssl base64 -A | tr '+/' '-_' | tr -d '='; }
now=$(date +%s)
header=$(printf '{"alg":"RS256","typ":"JWT"}' | b64)
payload=$(printf '{"iat":%d,"exp":%d,"iss":"5366536"}' $((now-60)) $((now+540)) | b64)
sig=$(printf '%s.%s' "$header" "$payload" | openssl dgst -sha256 -sign "$KEY" | b64)
curl -s -H "Authorization: Bearer $header.$payload.$sig" https://api.github.com/app | jq '.slug, .permissions'


"milanoid-labs-kubevirt-runners"
{
  "organization_self_hosted_runners": "write"
}
```





## step6: Go Scaler/Listener


The listener connects to GH API and listens for requests for a runner. Starts a throwaway VM to run job in it.

In Workflow use: `runs-on: homelab-runners-vm`


- [ ] https://github.com/milanoid-labs/kubevirt-scaleset/pull/7


### Manual test


#### vm can-boot-test

- [ ] test the VM runner: https://github.com/milanoid-labs/kubevirt-scaleset/pull/6


```bash
cd ~/repos/kubevirt-scaleset && git checkout main && git pull
IMAGE='192.168.1.204:8081/docker-hosted/homelab-runner-vm:20261018-312c244-6.1@sha256:1b51dcf00a27b43d2fe6256afead8a1cc3491e20948bb0747d3585142c7165d6'
JIT_CONFIG=$(gh api -X POST orgs/milanoid-labs/actions/runners/generate-jitconfig \
  -f name=vm-test-1 -F runner_group_id=1 -f 'labels[]=homelab-runners-vm-test' -f work_folder=_work \
  -q .encoded_jit_config)
  
kubectl create namespace vm-test
sed "s|\${JIT_CONFIG}|$JIT_CONFIG|" test/vm/user-data.tmpl |
  kubectl -n vm-test create secret generic vm-test-1-userdata --from-file=userdata=/dev/stdin
sed "s|IMAGE|$IMAGE|" test/vm/vmi.yaml | kubectl apply -f -
unset JIT_CONFIG

kubectl -n vm-test get vmi -w     # wait for Running

# 3. Check that vm-test-1 shows up Idle on the Runners page, then:
gh workflow run vm-smoke.yaml -R milanoid-labs/kubevirt-scaleset -f runs-on=homelab-runners-vm-test
# 4. Watch the VMI go to Succeeded once the job is done. Then clean up with
kubectl -n vm-test delete vmi vm-test-1 && kubectl -n vm-test delete secret vm-test-1-userdata. 

# Keep the namespace for the end-to-end test.

# 5. Then the end-to-end test with the scaler (steps 2–5 of my previous message). Since it's the same namespace, only the scaler command and the -f runs-on=homelab-runners-vm input change.

```


##### Issues:

VM didn't boot - get screenshot `virtctl -n vm-test vnc screenshot vm-test-1 --file=/tmp/vm-test-1.png && open /tmp/vm-test-1.png` - with UEFI it boots 

- [x] fix https://github.com/milanoid-labs/kubevirt-scaleset/pull/8

- using https://github.com/milanoid-labs/kubevirt-scaleset/pull/6 
- manually invokes the VM runner w/o the Scaler
- to proof VM can boot and register and accepts jobs



#### e2e tests

the Scaler should pickup the job and start VM for that job

```bash
# Terminal 1: start the scaler. Run it from the kubevirt-scaleset repo with your admin kubeconfig:
git checkout feat/scaler-skeleton && git pull
NAMESPACE=vm-test MAX_RUNNERS=1 LOG_LEVEL=debug \
VM_IMAGE=192.168.1.204:8081/docker-hosted/homelab-runner-vm:20261018-f827303-9.1@sha256:90dd091e4b2e57aa3f1df3aa1dc88d708cb7bdc887861a9b3d3002e52de641fd \
GITHUB_APP_CLIENT_ID=5366536 GITHUB_APP_INSTALLATION_ID=172636334 \
GITHUB_APP_PRIVATE_KEY_FILE=~/.config/kubevirt-scaleset/github-app.pem \
go run ./cmd/scaler


# Terminal 2: watch the VMs.
kubectl -n vm-test get vmi -w


# Terminal 3: queue a job.
gh workflow run vm-smoke.yaml -R milanoid-labs/kubevirt-scaleset -f runs-on=homelab-runners-vm
```

- all ok: locally running Scaler registered, accepted a new job and created VM to run the job


### Reaper (sekacka)

like a garbage collector - cleanup

#### E2E test of the reaper

```bash
# Terminal 1 - run scaler
git pull
NAMESPACE=vm-test MAX_RUNNERS=1 MIN_RUNNERS=1 RUNNER_IDLE_TIMEOUT=3m LOG_LEVEL=debug \
VM_IMAGE=192.168.1.204:8081/docker-hosted/homelab-runner-vm:20261018-f827303-9.1@sha256:90dd091e4b2e57aa3f1df3aa1dc88d708cb7bdc887861a9b3d3002e52de641fd \
GITHUB_APP_CLIENT_ID=5366536 GITHUB_APP_INSTALLATION_ID=172636334 \
GITHUB_APP_PRIVATE_KEY_FILE=~/.config/kubevirt-scaleset/github-app.pem \
go run ./cmd/scaler


# Terminal 2:
kubectl -n vm-test get vmi -w

```

- [x] test case A - an idle runner gets removed after ~ 3 minutes

```bash
{"time":"2026-10-18T15:28:11.973494+02:00","level":"INFO","msg":"starting","version":"dev","url":"https://github.com/milanoid-labs","scaleSet":"homelab-runners-vm","minRunners":1,"maxRunners":1,"namespace":"vm-test","image":"192.168.1.204:8081/docker-hosted/homelab-runner-vm:20261018-f827303-9.1@sha256:90dd091e4b2e57aa3f1df3aa1dc88d708cb7bdc887861a9b3d3002e52de641fd","idleTimeout":180000000000} {"time":"2026-10-18T15:28:13.53789+02:00","level":"INFO","msg":"using existing scale set","id":4,"name":"homelab-runners-vm","runnerGroupID":1} {"time":"2026-10-18T15:28:13.537925+02:00","level":"INFO","msg":"scale set ready","id":4} {"time":"2026-10-18T15:28:14.093645+02:00","level":"INFO","msg":"listening for jobs"} {"time":"2026-10-18T15:28:14.093661+02:00","level":"INFO","msg":"Handling initial session statistics","listener":{"totalAssignedJobs":0}} {"time":"2026-10-18T15:28:14.12405+02:00","level":"INFO","msg":"scaling up","scaler":{"assignedJobs":0,"current":0,"desired":1}} {"time":"2026-10-18T15:28:14.656399+02:00","level":"INFO","msg":"created runner VM","scaler":{"name":"homelab-runners-vm-b7dab6mk"}} {"time":"2026-10-18T15:28:14.656452+02:00","level":"INFO","msg":"Getting next message","listener":{"lastMessageID":0}} {"time":"2026-10-18T15:29:04.980733+02:00","level":"INFO","msg":"Getting next message","listener":{"lastMessageID":0}} {"time":"2026-10-18T15:29:55.161508+02:00","level":"INFO","msg":"Getting next message","listener":{"lastMessageID":0}} {"time":"2026-10-18T15:30:45.376567+02:00","level":"INFO","msg":"Getting next message","listener":{"lastMessageID":0}} {"time":"2026-10-18T15:31:14.662766+02:00","level":"INFO","msg":"deleted runner VM","scaler":{"name":"homelab-runners-vm-b7dab6mk","phase":"Running","reason":"idle"}}
```


- [x] test case B - a busy runner is kept, and a finished one is deleted


```bash
# queue a job
gh workflow run vm-smoke.yaml -R milanoid-labs/kubevirt-scaleset -f runs-on=homelab-runners-vm
```



## step7: Go Scaler/Listener metrics


- [x] Prometheus Metrics

The scaler now serves an HTTP endpoint on :8080 with two paths:
- `/metrics`: what Prometheus scrapes.
- `/healthz`: answers ok, for the Kubernetes liveness probe in the deploy step.

```bash
# metrics
curl -s localhost:8080/metrics | grep -E '^(gha_|kubevirt_scaleset_)'

gha_assigned_jobs{name="homelab-runners-vm"} 0 gha_available_jobs{name="homelab-runners-vm"} 0 gha_busy_runners{name="homelab-runners-vm"} 0 gha_desired_runners{name="homelab-runners-vm"} 1 gha_idle_runners{name="homelab-runners-vm"} 0 gha_max_runners{name="homelab-runners-vm"} 1 gha_min_runners{name="homelab-runners-vm"} 1 gha_registered_runners{name="homelab-runners-vm"} 0 gha_running_jobs{name="homelab-runners-vm"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="10"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="14.077091909894845"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="19.81645166396269"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="27.895801140159143"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="39.26917565501697"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="55.2795794921479"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="77.81757212513043"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="109.54451150103321"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="154.20681566245776"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="217.07835172126298"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="305.58319088286987"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="430.17226641771003"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="605.5574531449876"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="852.4487924643831"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="1199.9999999999998"} 0 kubevirt_scaleset_vm_boot_duration_seconds_bucket{name="homelab-runners-vm",le="+Inf"} 0 kubevirt_scaleset_vm_boot_duration_seconds_sum{name="homelab-runners-vm"} 0 kubevirt_scaleset_vm_boot_duration_seconds_count{name="homelab-runners-vm"} 0 kubevirt_scaleset_vms{name="homelab-runners-vm",phase="Running"} 1

```




## Step 8 - Dockerfile/CI


## Step 9 - Deployment to my homelab



- [x] https://github.com/milanoid-labs/homelab-cluster/pull/695


secret - GH APP

```bash
git checkout feat/kubevirt-runners-scaler && git pull

kubectl create secret generic github-app -n kubevirt-runners --dry-run=client -o yaml \
  --from-literal=github_app_id=5366536 \
  --from-literal=github_app_installation_id=172636334 \
  --from-file=github_app_private_key=$HOME/.config/kubevirt-scaleset/github-app.pem \
  > infrastructure/controllers/staging/kubevirt-runners/github-app-secret.yaml

sops -e -i infrastructure/controllers/staging/kubevirt-runners/github-app-secret.yaml
grep -c 'ENC\[' infrastructure/controllers/staging/kubevirt-runners/github-app-secret.yaml

git add infrastructure/controllers/staging/kubevirt-runners/github-app-secret.yaml
git commit -m "feat(kubevirt-runners): GitHub App secret (SOPS)" && git push

```