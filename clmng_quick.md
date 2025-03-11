# **CAPONE: A CAPI implementation for OpenNebula**

## **Quick Start Guide: Deploying Kubernetes with CAPONE**

This guide provides a streamlined approach to deploying and managing **Kubernetes clusters on OpenNebula** using **CAPONE** (Cluster API Provider for OpenNebula). CAPONE leverages the **Kubernetes Cluster API (CAPI)** to automate the provisioning of **virtual machines (VMs)**, simplifying cluster lifecycle management.

### **What You’ll Deploy**

With CAPONE, you can quickly spin up a **Kubernetes cluster** on OpenNebula, including:

- **Virtual Network Functions (VNFs):** A virtual router for external connectivity.
- **Control Plane:** Manages the cluster and runs the Kubernetes API.
- **Worker Nodes:** Run containerized workloads.

<div align="center">
    <img src="https://github.com/user-attachments/assets/56d1a7d0-d375-4217-95fa-e62a28b6e623" width="60%">
</div>

---

## Step 1: Prerequisites

Before you begin, verify that your environment meets the following requirements:

- **OpenNebula:** Version ≥ 6.10 with OneGate enabled.
- **Docker:** Installed and running on your host.
- **KinD:** Installed for setting up the local management cluster.
- **clusterctl:** Installed for interacting with the Cluster API.
- **kubectl:** Installed to manage Kubernetes clusters.

Additionally, ensure that your VM resource allocations meet these recommendations (16GB RAM in the host - 8 vCPUs):

- **VNF VM:** 512 MB memory, 1 VCPU.
- **Kubernetes Nodes:** 3 GB memory, 1 VCPU each.

---

## Step 2: Installing and Upgrading Dependencies

<details>
<summary><strong>2.1 Install Docker</strong></summary>

Follow these steps to install Docker on an Ubuntu-based system:

```bash
# Update package lists and install prerequisites
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg

# Set up Docker’s official GPG key and keyring
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo tee /etc/apt/keyrings/docker.asc > /dev/null
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the Docker repository dynamically based on your Ubuntu version
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Update package lists and install the latest Docker version
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Verify installation
docker --version
```
</details>

<details>
<summary><strong>2.2 Install KinD, clusterctl and kubectl</strong></summary>

**Install KinD:**

KinD (Kubernetes in Docker) makes it easy to run a local Kubernetes cluster using Docker container “nodes.”

```bash
# Get the latest version dynamically from GitHub
LATEST_KIND_VERSION=$(curl -s https://api.github.com/repos/kubernetes-sigs/kind/releases/latest | grep '"tag_name":' | cut -d '"' -f 4)

# Download and install KinD
curl -Lo ./kind "https://kind.sigs.k8s.io/dl/${LATEST_KIND_VERSION}/kind-linux-amd64"
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

# Verify installation
kind version
```


**Install clusterctl:**

clusterctl is a CLI tool for managing the lifecycle of Cluster API components.

```bash
# Get the latest clusterctl version dynamically from GitHub
LATEST_CLUSTERCTL_VERSION=$(curl -s https://api.github.com/repos/kubernetes-sigs/cluster-api/releases/latest | grep '"tag_name":' | cut -d '"' -f 4)

# Download and install clusterctl
curl -L "https://github.com/kubernetes-sigs/cluster-api/releases/download/${LATEST_CLUSTERCTL_VERSION}/clusterctl-linux-amd64" -o clusterctl
sudo install -o root -g root -m 0755 clusterctl /usr/local/bin/clusterctl

# Verify installation
clusterctl version
```

**Install kubectl:**

On Ubuntu/Debian, you can install `kubectl` using snap:

```bash
sudo snap install kubectl --classic

# Verify the installation
kubectl version --client
```
</details>


---

## Step 3: CAPONE Installation and Configuration

CAPONE deployment requires two main pre-deployment configurations: setting up the required appliances and configuring the networking.

### 3.1 Configure Appliances

<details>
  <summary><strong>1. Add the OpenNebula Community Marketplace</strong></summary>

In OpenNebula, navigate to **Storage → Marketplaces**, then:

1. Click the **“+”** button.
2. Fill in:
   - **Name:** e.g., `OpenNebula Community`
   - **Description:** e.g., `OpenNebula Community MarketPlace`
   - **Storage backend:** Select **“OpenNebula Systems”**
3. Click **Next** and add the URL:  
https://community-marketplace.opennebula.io/
4. Allow approximately **10 minutes** for the marketplace to populate.

</details>

<details>
<summary><strong>2. Export CAPONE Appliances</strong></summary>

CAPONE uses **two appliances** from the marketplace:

- **CAPONE VNF:** For the virtual router.
- **CAPONE K8s Node:** For Kubernetes node VMs.

To export them, run the following commands:

```bash
onemarketapp export "CAPONE VNF" capone131-vr -d 1
onemarketapp export "CAPONE K8s node" capone131 -d 1
```
</details>


### 3.2 Configure Networking

<details>
  <summary><strong>A. Create Two Private VNETs in OpenNebula</strong></summary>

CAPONE uses **two private VNETs**:

1. **“Public” VNET (NAT-ed):**
    - **Bridge:** `onebr-public`
    - **IPv4 Range:** `172.20.0.100 - 172.20.0.199`
    - **Ethernet addresses range:** 16 
    - **Network Address / Mask:** `172.20.0.0` / `255.255.255.0`
    - **Gateway:** `172.20.0.1`
    - **Purpose:** Provides NAT-ed access to the internet.
2. **Private VNET:**
    - **Bridge:** `onebr-private`
    - **IPv4 Range:** `10.2.11.100 - 10.2.11.199`
    - **Network Address / Mask:** `10.2.11.0` / `255.255.255.0`
    - **Purpose:** Facilitates internal communication between VMs.
</details>

<details>
  <summary><strong>B. Set Up Network Bridges on the KVM Host</strong></summary>

Before deploying CAPONE, ensure the required bridges exist on your KVM host

There are 2 different ways to do this:

1. **Create and Configure Bridges:**
    
    ```bash
    # Create the bridges
    sudo ip link add onebr-public type bridge
    sudo ip link add onebr-private type bridge
    
    # Assign IP addresses to the bridges
    sudo ip addr add 172.20.0.1/24 dev onebr-public
    sudo ip addr add 10.2.11.1/24 dev onebr-private
    
    # Bring the bridges up
    sudo ip link set onebr-public up
    sudo ip link set onebr-private up
    ```
    
2. **Persist Bridge Configuration with Netplan:**
    
    Edit `/etc/netplan/50-cloud-init.yaml` to include:
    
    ```yaml
    network:
      version: 2
      ethernets:
        ens2:
          dhcp4: true
          
    # Add this part
      bridges:
        onebr-public:
          interfaces: []
          addresses: [172.20.0.1/24]
          parameters:
            stp: false
            forward-delay: 0
          dhcp4: no
        onebr-private:
          interfaces: []
          addresses: [10.2.11.1/24]
          parameters:
            stp: false
            forward-delay: 0
          dhcp4: no
    ```
    
    Then apply the configuration:
    
    ```bash
    sudo netplan apply
    ```
</details>

<details>
  <summary><strong>C. Enable NAT and Port Forwarding</strong></summary>

To allow VMs on the public network to access the Internet:

1. **Enable IP Forwarding:**
    
    ```bash
    echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
    sudo sysctl -p
    ```
    
2. **Configure NAT with iptables:**
    
    ```bash
    sudo iptables -t nat -A POSTROUTING -s 172.20.0.0/24 -o ens2 -j MASQUERADE
    ```
    
3. **Persist iptables Rules:**
    
    ```bash
    sudo apt install iptables-persistent -y
    sudo netfilter-persistent save
    sudo netfilter-persistent reload
    ```    
</details>

<details>
  <summary><strong>D. Keep Bridges Permanent in OpenNebula</strong></summary>

After a VM deletion, bridges may be removed. To preserve them:

1. Navigate to `/var/lib/one/remotes/etc/vnm` and open `OpenNebulaNetwork.conf`.
2. Set `keep_empty_bridge` to `true`.
3. As `oneadmin` user, run:
    
    ```bash
    onehost sync -f
    ```
</details>

<details>
  <summary><strong>E. Fix OneGate Assigned IP</strong></summary>

1. **Edit Configuration Files:**
    - In `/etc/one/oned.conf`, set the OneGate Endpoint IP to the public Bridge IP: `172.20.0.1`.
    - In `/etc/one/onegate-server.conf`, also set thehost IP to the public Brdige IP to `172.20.0.1`.
2. **Restart Services:**
    
    ```bash
    sudo systemctl restart opennebula
    sudo systemctl restart opennebula-gate
    ```
    
3. **Verify OneGate Binding (OneGate port is 5030):**
    
    ```bash
    ss -tlnp
    ```
   
</details>

---

## Step 4: Deploying Your First Workload Cluster

The CAPONE deployment process is divided into two main parts: setting up a local management cluster and creating the workload cluster.

### 4.1 Prepare the Environment File

Create a file named `.env` in your working directory and replace the placeholder values with your installation details:

```bash
# .env file
CCM_IMG=ghcr.io/opennebula/cloud-provider-opennebula:latest
CLUSTER_NAME=one
ONE_XMLRPC=http://212.47.235.99:2633/RPC2
ONE_AUTH=oneadmin:oneadmin
MACHINE_TEMPLATE_NAME=capone131
ROUTER_TEMPLATE_NAME=capone131-vr
PUBLIC_NETWORK_NAME=public
PRIVATE_NETWORK_NAME=private

# If left empty, OpenNebula will assign the IP automatically
CONTROL_PLANE_HOST=

CONTROL_PLANE_MACHINE_COUNT=1
WORKER_MACHINE_COUNT=2
```

Load and verify the environment variables:

```bash
set -a
source .env
set +a

env | grep -E 'CCM_IMG|CLUSTER_NAME|ONE_XMLRPC|ONE_AUTH|MACHINE_TEMPLATE_NAME|ROUTER_TEMPLATE_NAME|PUBLIC_NETWORK_NAME|PRIVATE_NETWORK_NAME'
```

### 4.2 Create the Management Cluster with KinD

In this step, you will deploy a KinD Kubernetes cluster with a single control plane node. This local management cluster will be used to initialize and manage your CAPONE workload cluster.

1. **Create a KinD Configuration File:**
    
    Create a file called `kind-config.yaml` with the following content:
    
    ```yaml
    kind: Cluster
    apiVersion: kind.x-k8s.io/v1alpha4
    nodes:
      - role: control-plane
    ```
    
    This configuration ensures that KinD creates a cluster with just one control plane node.
    
2. **Deploy the KinD Cluster:**
    
    ```bash
    kind create cluster --name one --config kind-config.yaml
    ```
    
    Verify the cluster is running:
    
    ```bash
    kubectl cluster-info --context kind-one
    ```
    

### 4.3 Initialize the Management Cluster

- Create the `clusterctl-config.yaml`:
    
    ```yaml
    providers:
      - name: opennebula
        type: InfrastructureProvider
        url: "https://github.com/OpenNebula/cluster-api-provider-opennebula/releases/download/latest/infrastructure-components.yaml"
    ```
    

Initialize the management cluster using `clusterctl` with your configuration file:

```bash
clusterctl init --config=clusterctl-config.yaml --infrastructure=opennebula:v0.1.0
```

### 4.4 Generate and Deploy the Workload Cluster

Generate the workload cluster manifest and apply it with `kubectl`:

```bash
clusterctl generate cluster ${CLUSTER_NAME} --infrastructure=opennebula --config=clusterctl-config.yaml | kubectl apply -f -
```

Retrieve the kubeconfig for your new workload cluster:

```bash
clusterctl get kubeconfig ${CLUSTER_NAME} > kubeconfig-${CLUSTER_NAME}.yaml
```

### 4.5 Deploy the Flannel CNI
Flannel is required to enable pod-to-pod communication across nodes, as Kubernetes clusters lack a default networking solution.

```bash
kubectl --kubeconfig=kubeconfig-${CLUSTER_NAME}.yaml apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml
```

### 4.6 Verify the Workload Cluster

Check the status of your nodes:

```bash
kubectl --kubeconfig=kubeconfig-${CLUSTER_NAME}.yaml get nodes
```

You should see a list similar to:

```
NAME                   STATUS   ROLES           AGE     VERSION
one-g89nf              Ready    control-plane   5m      v1.31.4
one-md-0-cmq95-djz7d   Ready    <none>          4m27s   v1.31.4
one-md-0-cmq95-kjrrm   Ready    <none>          4m12s   v1.31.4
```

### 4.7 Connect to the Master Node

With `oneadmin` user, execute commands directly on the master (control plane) node:

```bash
ssh -A -J root@<Public-IP-VR> root@<Private-IP-CP>
```

Then, verify the nodes and pods:

```bash
kubectl get nodes
```

---

## Step 5: Understanding Cluster Components

A CAPONE-deployed cluster typically consists of:

- **Virtual Router (VNF):** Provides external connectivity.
- **Control Plane (CP):** Runs Kubernetes management services.
- **Worker Nodes:** Execute your containerized applications.

An example mapping might look like:

<div align="center">
    <img src="https://github.com/user-attachments/assets/d109131f-dc86-49bb-af7d-ea325fca5193" width="60%">
</div>

---

# **Step 6: Scaling and Maintenance**

CAPONE provides an easy way to manage Kubernetes clusters by clearly distinguishing between:

- **Management Clusters**: Local KinD clusters responsible for deploying and controlling workload clusters.
- **Workload Clusters**: Kubernetes clusters deployed on OpenNebula infrastructure.

## **6.1 Management Cluster Operations**

The **Management Cluster (KinD)** controls the lifecycle of your Kubernetes workload clusters.

### **List Existing Management Clusters**

To see all KinD management clusters:

```bash
kind get clusters

```

To get more details about a specific cluster (e.g., `one`):

```bash
kubectl cluster-info --context kind-one
```

This will provide information about the cluster nodes, including their status, roles, and IPs.

### **Create a New Management Cluster**

To add another management cluster (e.g., named `mgmt-2`):

1. **Create a KinD configuration file** (`management-cluster.yaml`):
    
    ```yaml
    kind: Cluster
    apiVersion: kind.x-k8s.io/v1alpha4
    nodes:
      - role: control-plane
    
    ```
    
2. **Deploy the new KinD cluster**:
    
    ```bash
    kind create cluster --name mgmt-2 --config management-cluster.yaml
    
    ```
    

### **Switch `kubectl` Context to Another Management Cluster**

To manage a different KinD management cluster (e.g., `mgmt-2`):

```bash
kubectl config use-context kind-mgmt-2

```

### **Delete a Management Cluster**

To remove an existing KinD management cluster (e.g., `mgmt-2`):

```bash
kind delete cluster --name mgmt-2

```

---

## **6.2 Workload Cluster Operations**

Workload Clusters are Kubernetes clusters deployed on **OpenNebula**. Here’s how to manage them:

### **List All Workload Clusters**

To list all workload clusters managed by your current KinD Management Cluster:

```bash
kubectl get clusters --all-namespaces

```

### **Deploy a New Workload Cluster**

To create a new workload cluster (e.g., `new-workload`):

1. **Update the `.env` file** with the new cluster name:
    
    ```bash
    CLUSTER_NAME=new-workload
    # Update other variables if necessary
    
    ```
    
2. **Load environment variables**:
    
    ```bash
    set -a
    source .env
    set +a
    
    ```
    
3. **Deploy the workload cluster**:
    
    ```bash
    clusterctl generate cluster ${CLUSTER_NAME} --infrastructure=opennebula --config=clusterctl-config.yaml | kubectl apply -f -
    
    ```
    
4. **Retrieve the kubeconfig file**:
    
    ```bash
    clusterctl get kubeconfig ${CLUSTER_NAME} > kubeconfig-${CLUSTER_NAME}.yaml
    
    ```
    

### **Deploy the Flannel CNI**

Flannel is required for pod-to-pod communication. Deploy it with:

```bash
kubectl --kubeconfig=kubeconfig-${CLUSTER_NAME}.yaml apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml

```

### **Verify Cluster Node Status**

Ensure all nodes are up and running:

```bash
kubectl --kubeconfig=kubeconfig-${CLUSTER_NAME}.yaml get nodes

```

---

## **6.3 Scaling Workload Clusters**

### **Scale Worker Nodes**

To scale up worker nodes (e.g., set to 3 replicas):

```bash
kubectl scale machinedeployment ${CLUSTER_NAME}-md-0 --replicas=3

```

**Check the updated scaling status:**

```bash
kubectl get machines -n ${CLUSTER_NAME}

```

### **Scale Control Plane Nodes**

To increase control plane nodes (e.g., set to 3 replicas):

```bash
kubectl scale kubeadmcontrolplane ${CLUSTER_NAME} --replicas=3

```

**Check the updated scaling status:**

```bash
kubectl get machines -n ${CLUSTER_NAME}

```

---

## **6.4 Delete a Workload Cluster**

To completely remove a workload cluster (e.g., `new-workload`):

```bash
kubectl delete cluster ${CLUSTER_NAME}

```

**Verify that the cluster is deleted:**

```bash
kubectl get clusters --all-namespaces

```

---

## Step 7: Load Balancer Integration and Service Exposure

CAPONE can deploy a virtual router as a Load Balancer (LB) to expose Kubernetes services externally.

### 7.1 Architecture Overview with LB

In an LB-enabled setup, you typically have:

- **Control Plane Virtual Router**
- **Load Balancer Virtual Router:** With a dedicated floating IP.
- **Kubernetes Control Plane and Worker Nodes:** Running on the private network.

For example, your VMs may be mapped as:

| ID | Name | Role | IP Address |
| --- | --- | --- | --- |
| 5 | vr-one-lb-0 | Virtual Router (LB) | 172.20.0.201 |
| 4 | one-md-0-* | Worker Nodes | 10.2.11.x |
| 3 | one- | Control Plane | 10.2.11.x |
| 1 | vr-one-cp-0 | Virtual Router (CP) | 172.20.0.200 |

### 7.2 Deploying a Sample Nginx Application

Follow these steps to expose an Nginx deployment via a LoadBalancer service.

#### Step 1: Create an Nginx Deployment - Service

Create a file named `nginx.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
---

apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: LoadBalancer
```

Apply the application:

```bash
kubectl apply -f nginx.yaml
```

### Step 3: Verify the Deployment and Service

Check that the deployment is running:

```bash
kubectl get deployments
```

Then retrieve the external IP of the service:

```bash
kubectl get services
```

The `nginx-service` should now display an EXTERNAL-IP (e.g., `172.20.0.201`). Test access to ensure your service is reachable.

---

By following these steps, you can deploy, scale, and manage your Kubernetes clusters on OpenNebula using CAPONE. This modular approach allows for flexibility, easy upgrades, and integration with load balancing for production workloads.