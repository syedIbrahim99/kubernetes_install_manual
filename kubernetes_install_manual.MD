
## 🖥️ **STEP-BY-STEP: MASTER NODE COMMANDS**

Run the following **only on the master node**:

```bash
# 1. Update and upgrade packages
sudo apt update
sudo apt upgrade

# 2. Disable swap
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# 3. Enable kernel modules and configure sysctl
sudo tee /etc/modules-load.d/containerd.conf <<EOF
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

sudo tee /etc/sysctl.d/kubernetes.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system

# 4. Install required packages
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# 5. Add Kubernetes repo
sudo mkdir -p /etc/apt/keyrings/
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update

# 6. Install Kubernetes components
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

# 7. Initialize the cluster
sudo kubeadm init
```

Once the cluster initialization is successful, you’ll get a `kubeadm join` command — **copy that**, it’s used for the worker nodes.

---

### 🧑‍💻 As your normal user (not root), run:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

---

### 🕸️ Add network plugin (Calico)

Run this **only on the master node**:

```bash
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```

---

## ⚙️ **WORKER NODE COMMANDS**

Run these **on each worker node**:

```bash
# 1. Update and upgrade packages
sudo apt update
sudo apt upgrade

# 2. Disable swap
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# 3. Enable kernel modules and sysctl
sudo tee /etc/modules-load.d/containerd.conf <<EOF
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

sudo tee /etc/sysctl.d/kubernetes.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system

# 4. Install Kubernetes packages
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p /etc/apt/keyrings/
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

---

### 🔗 Join the worker to the master cluster

Use the **join command** shown on the master after initialization, like this:

```bash
sudo kubeadm join 192.168.0.118:6443 --token tn8mqr.4j3e48qwt088i6sh \
    --discovery-token-ca-cert-hash sha256:e04e84e66fbf0f52a4c0ade76aff7abd328068cac69537927585919459aa17ec
```

---

### ✅ Enable kubelet

Run this on **both master and worker nodes**:

```bash
sudo systemctl enable --now kubelet
```


