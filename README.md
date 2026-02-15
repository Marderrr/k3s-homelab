# k3s-homelab
K3s Homelab setup on 3 bare-metal Mini-PCs using Ubuntu 24.04 LTS.
## Requirements for all Nodes
The following things will be needed on all nodes.
### Disable Firewall
```
sudo ufw disable
sudo reboot
```
### Install Dependencies for Longhorn RWX
```
sudo apt update
sudo apt install nfs-common open-iscsi -y
sudo systemctl enable --now iscsid
```
### Kubeconfig, `k` Alias and Auto-Completion
```
echo "export KUBECONFIG=/etc/rancher/k3s/k3s.yaml" >> ~/.bashrc
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -F __start_kubectl k' >> ~/.bashrc
source ~/.bashrc
```
### Place k3s Config
```
sudo mkdir -p /etc/rancher/k3s/
sudo vim /etc/rancher/k3s/config.yaml
```
## First Node
The following things have to be done on the first k3s Node.
### Prepare Cilium
```
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
sudo if [ "$(uname -m)" = "aarch64" ]; then CLI_ARCH=arm64; fi
sudo curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
sudo sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/local/bin
sudo rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
```
### Install k3s
```
sudo curl -sfL https://get.k3s.io | sh -
```
### Auto-Completion updaten
```
source ~/.bashrc
```
### Install Cilium
```
sudo cilium install --version 1.19.0
```
### Place MetalLB & Longhorn HelmCharts
```
sudo vim /var/lib/rancher/k3s/server/manifests/metallb.yaml
sudo vim /var/lib/rancher/k3s/server/manifests/longhorn.yaml
```
### Create MetalLB Config
```
vim metallb-config.yaml
sudo k apply -f metallb-config.yaml
```
### Expose Longhorn UI
```
sudo k -n longhorn-system patch svc longhorn-frontend -p '{"spec": {"type": "NodePort"}}'
sudo k -n longhorn-system describe svc longhorn-frontend
```
## Other Nodes
The following things have to be done on the other k3s Nodes.
### Install k3s
```
sudo curl -sfL https://get.k3s.io | sh -
```
### Auto-Completion updaten
```
source ~/.bashrc
```
