<div align="center">

# ☸️ Kubernetes Installation Guide (kubeadm)

### Production-style cluster bootstrap using `kubeadm`, `containerd`, and `Flannel`

</div>

---

## 📋 Table of Contents

- [🧭 Overview](#-overview)
- [🔐 Security Group / Firewall Ports](#-security-group--firewall-ports)
- [⚙️ Step 1 — Common Setup (All Nodes)](#️-step-1--common-setup-run-on-both-master-and-worker-nodes)
- [🎛️ Step 2 — Initialize Master](#️-step-2--initialize-master-node-run-only-on-master)
- [✅ Step 3 — Verify Master](#-step-3--verify-master-is-ready)
- [🔗 Step 4 — Join Worker Node](#-step-4--join-worker-node-to-cluster-run-only-on-workerslave)
- [🩺 Step 5 — Verify Full Cluster](#-step-5--verify-full-cluster-run-on-master)
- [🗺️ Execution Order Summary](#️-order-of-execution-summary)
- [📝 Notes](#-notes)
- [🧩 Troubleshooting](#-troubleshooting)

---

## 🧭 Overview

This guide provisions a Kubernetes cluster with **1 master (control-plane) node** and **1 or more worker nodes**, using:

| Component | Choice |
|---|---|
| 🎯 Kubernetes version | `v1.29` |
| 🐳 Container runtime | `containerd` |
| 🌐 CNI plugin | `Flannel` (`10.244.0.0/16`) |
| 💻 OS target | Ubuntu (Debian-based) |

### Cluster Topology

| Node | Role | Description |
|---|---|---|
| 🎛️ `K8S-master` | **Control Plane** | Runs the API server, scheduler, controller-manager, and etcd |
| ⚙️ `K8S-slave` | **Worker Node** | Runs application workloads (pods) |

> 💡 **Tip:** You can add as many worker nodes as you like — just repeat Step 1 and Step 4 for each new node.

---

## 🔐 Security Group / Firewall Ports

> ⚠️ **Before installing anything**, open these ports in your security group (AWS EC2 or equivalent firewall).
> Rules marked **Master only** go on the master's security group; **Worker only** go on the worker's; rules marked **All nodes** must be open on both — ideally sourced from each other's security group, **not** `0.0.0.0/0`.

### 🎛️ Master Node — Inbound Rules

| Port | Protocol | Purpose | Source |
|:---:|:---:|---|---|
| `6443` | TCP | Kubernetes API server | Worker nodes + your IP (`kubectl` access) |
| `2379-2380` | TCP | etcd server client API | Master node(s) only |
| `10250` | TCP | Kubelet API | Master + Worker nodes |
| `10259` | TCP | kube-scheduler | Master node(s) only |
| `10257` | TCP | kube-controller-manager | Master node(s) only |

### ⚙️ Worker Node — Inbound Rules

| Port | Protocol | Purpose | Source |
|:---:|:---:|---|---|
| `10250` | TCP | Kubelet API | Master node |
| `30000-32767` | TCP | NodePort Services | Anywhere / Load balancer |

### 🌐 All Nodes — Flannel CNI

| Port | Protocol | Purpose | Source |
|:---:|:---:|---|---|
| `8472` | UDP | Flannel VXLAN overlay network | All cluster nodes (each other) |

### 🗝️ Also Required

- ✅ Port **22 (TCP)** — SSH access to all nodes from your IP.
- ✅ All nodes must reach each other on **every** port above — in AWS, the simplest approach is to set the rule's **Source** to the cluster's own security group ID, not individual IPs.
- ✅ **Outbound traffic:** allow all (default in most security groups) so nodes can pull images and packages.

---

## ⚙️ Step 1 — Common Setup (Run on BOTH Master and Worker nodes)

This step installs `containerd`, `kubeadm`, `kubelet`, and `kubectl`. **Run the exact same script on every node** in the cluster.

Save this as `k8s-common-containerd.sh`:

```bash
#!/bin/bash
set -e

echo "==== COMMON: Starting Kubernetes base setup (containerd + kubeadm) ===="

# ------------------------------------
# Disable Swap
# ------------------------------------
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
echo "Swap disabled."

# ------------------------------------
# Load Kernel Modules
# ------------------------------------
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# ------------------------------------
# Configure sysctl
# ------------------------------------
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system

# ------------------------------------
# Install Required Packages
# ------------------------------------
sudo apt-get update -y
sudo apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    gpg \
    lsb-release

# ------------------------------------
# Remove Old Versions (if any)
# ------------------------------------
sudo apt-get remove -y docker docker-engine docker.io containerd runc || true

# ------------------------------------
# Add Docker Repository
# ------------------------------------
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
| sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update -y

# ------------------------------------
# Install containerd
# ------------------------------------
sudo apt-get install -y containerd.io

# ------------------------------------
# Configure containerd
# ------------------------------------
sudo mkdir -p /etc/containerd

containerd config default | sudo tee /etc/containerd/config.toml > /dev/null

sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' \
/etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable --now containerd

echo "Containerd configured successfully."

# ------------------------------------
# Add Kubernetes Repository
# ------------------------------------
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key \
| sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" \
| sudo tee /etc/apt/sources.list.d/kubernetes.list > /dev/null

sudo apt-get update -y

# ------------------------------------
# Install Kubernetes Components
# ------------------------------------
sudo apt-get install -y \
    kubelet \
    kubeadm \
    kubectl \
    cri-tools

sudo apt-mark hold kubelet kubeadm kubectl

# ------------------------------------
# Enable kubelet
# ------------------------------------
sudo systemctl enable kubelet

echo "==== COMMON: Kubernetes base setup completed successfully ===="
```

**Run it:**
```bash
chmod +x k8s-common-containerd.sh
./k8s-common-containerd.sh
```

> ❗ **Important:** Run this exact script on the master node **and** every worker/slave node.

---

## 🎛️ Step 2 — Initialize Master Node (Run ONLY on Master)

Save this as `k8s-master-init.sh` on the master node:

```bash
#!/bin/bash
set -e

echo "==== MASTER: Initializing Kubernetes Control Plane ===="

# Initialize Kubernetes
sudo kubeadm init \
  --cri-socket unix:///run/containerd/containerd.sock \
  --pod-network-cidr=10.244.0.0/16

# Configure kubectl for current user
mkdir -p $HOME/.kube

sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config

echo "Kubeconfig setup complete."

# Install Flannel CNI
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml

echo ""
echo "========================================"
echo " Kubernetes Control Plane is Ready!"
echo "========================================"
echo ""
echo "Run the following command to generate the worker join command:"
echo ""
echo "kubeadm token create --print-join-command"
```

**Run it:**
```bash
chmod +x k8s-master-init.sh
./k8s-master-init.sh
```

At the end, generate the join command:
```bash
kubeadm token create --print-join-command
```

📋 Copy the full output — you'll paste it into the worker node script in **Step 4**. It looks like:
```
kubeadm join <master-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

---

## ✅ Step 3 — Verify Master is Ready

```bash
kubectl get nodes
```

⏳ The master node should show status `Ready` after **1–2 minutes** (once Flannel pods are running).

---

## 🔗 Step 4 — Join Worker Node to Cluster (Run ONLY on Worker/Slave)

Save this as `k8s-worker-join.sh` on the worker node:

```bash
#!/bin/bash
set -e

echo "==== WORKER: Joining Kubernetes Cluster ===="

read -p "Paste the kubeadm join command from the master node: " joincmd

sudo bash -c "$joincmd --cri-socket unix:///run/containerd/containerd.sock"

echo "==== WORKER: Successfully joined the Kubernetes cluster! ===="
```

**Run it:**
```bash
chmod +x k8s-worker-join.sh
./k8s-worker-join.sh
```

When prompted, paste the join command you copied in **Step 2**.

---

## 🩺 Step 5 — Verify Full Cluster (Run on Master)

```bash
kubectl get nodes
kubectl get pods -A
```

🎉 You should see both the master and worker node(s) listed with status `Ready`, and all system pods in `Running` state.

---

## 🗺️ Order of Execution Summary

| Order | Node | Script / Command |
|:---:|:---:|---|
| 1️⃣ | Master | `k8s-common-containerd.sh` |
| 2️⃣ | Worker | `k8s-common-containerd.sh` |
| 3️⃣ | Master | `k8s-master-init.sh` |
| 4️⃣ | Master | `kubeadm token create --print-join-command` |
| 5️⃣ | Worker | `k8s-worker-join.sh` |
| 6️⃣ | Master | `kubectl get nodes` (verify) |

---

## 📝 Notes

- 🎯 Kubernetes version used: **v1.29**
- 🐳 Container runtime: **containerd** (installed via Docker's official repository)
- 🌐 Network plugin (CNI): **Flannel** with pod network `10.244.0.0/16`
- 🔁 Run the common script on **every** node, including any additional worker nodes you add later
- ⏳ If `kubectl get nodes` shows `NotReady`, wait a minute for Flannel pods to start, then check again
- ☁️ On AWS, security group rules should reference the **cluster's own security group** as the source, not a public CIDR, for all internal cluster ports

---

## 🧩 Troubleshooting

<details>
<summary><strong>Node stuck in <code>NotReady</code> state</strong></summary>

- Confirm Flannel pods are running: `kubectl get pods -n kube-flannel`
- Check kubelet logs: `journalctl -u kubelet -f`
- Ensure port `8472/UDP` is open between all nodes

</details>

<details>
<summary><strong><code>kubeadm join</code> fails or token expired</strong></summary>

- Tokens expire after 24 hours by default — generate a new one on the master:
  ```bash
  kubeadm token create --print-join-command
  ```

</details>

<details>
<summary><strong>containerd / kubelet won't start</strong></summary>

- Verify swap is disabled: `swapon --show` (should return nothing)
- Check containerd status: `sudo systemctl status containerd`
- Check kubelet status: `sudo systemctl status kubelet`

</details>

---

<div align="center">

**Made for repeatable, security-conscious Kubernetes cluster bootstraps** ☸️

</div>
