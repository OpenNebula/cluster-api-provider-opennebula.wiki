# Requirements

This section outlines the key requirements for deploying CAPONE. Please ensure the following prerequisites are met:

- OpenNebula version: >= 6.10
- [OneGate](https://docs.opennebula.io/6.10/management_and_operations/multivm_service_management/onegate_usage.html) enabled
- Docker installed and enabled
- Recommended Memory per VM:
    * VNF: 512 MB
    * K8s nodes: 3 GB
- Minimum Cores (VCPU) per VM:
    * VNF: 1
    * K8s nodes: 1

# Installation

This section provides a step-by-step guide to installing CAPONE.

### Appliances

CAPONE uses two appliances during its deployment process. Both are available at the [community marketplace](https://community-marketplace.opennebula.io/).

* CAPONE K8s node: Image and template for K8s nodes
* CAPONE VNF: Provide several Virtual Network Functions required by the project

To export the appliances, use the following commands:
```bash
onemarketapp export "CAPONE VNF" capone131-vr -d 1
onemarketapp export "CAPONE K8s node" capone131 -d 1
```

### Networking
Deployment requires two virtual networks that will be referred as: ``public`` and ``private``.

* ``public`` This network should provide Internet access to the VMs and to the services deployed in the k8s cluster. This network requires two address ranges (AR) to be configured.
  - IPv4: This range will include the set of public IPs, such as the `CONTROL_PLANE_HOST` address. 
  - ETHER: Additionally, since VR instances do not currently support NIC alias attachments (i.e., multiple floating IPs), an ETHER-type AR must be added. Ensure that a single **MAC ETHER AR** is configured at index 1 within your public VNET.  

* ``private`` This network should provide complete isolation from the public internet and is used for internal communication between the nodes of the k8s cluster.

Consider the following network settings:

* ``public`` VNET/subnet: 172.20.0.0/24
  - IPv4 range: 172.20.0.200-172.20.0.249
  - ETHER range: 02:00:3c:f0:4d:f9-02:00:3c:f0:4e:08
  - Provides Internet access via NAT.
* ``private`` VNET/subnet: 10.2.11.0/24
  - IPv4 range: 10.2.11.100-10.2.11.199
  - No connection to the public Internet


Below is an example configuration of the address ranges for the public network:

```
"AR": [
  {
    "AR_ID": "0",
    "IP": "172.20.0.200",
    "MAC": "02:00:ac:14:00:c8",
    "SIZE": "49",
    "TYPE": "IP4",
    "MAC_END": "02:00:ac:14:00:f8",
    "IP_END": "172.20.0.248",
    "USED_LEASES": "0",
    "LEASES": {}
  },
  {
    "AR_ID": "1",
    "MAC": "02:00:3c:f0:4d:f9",
    "SIZE": "16",
    "TYPE": "ETHER",
    "MAC_END": "02:00:3c:f0:4e:08",
    "USED_LEASES": "0",
    "LEASES": {}
  }
]
```

### Environment Variables

Prior to beginning the deployment, create an environment file (.env) containing the following information:

```dosini
CCM_IMG=ghcr.io/opennebula/cloud-provider-opennebula:latest

CLUSTER_NAME=one
ONE_XMLRPC=http://<OpenNebula cluster endpoint>:2633/RPC2
ONE_AUTH=oneadmin:<password>

MACHINE_TEMPLATE_NAME=capone131
ROUTER_TEMPLATE_NAME=capone131-vr

PUBLIC_NETWORK_NAME=public
PRIVATE_NETWORK_NAME=private

# If empty, OpenNebula assigns the IP (from the public network)
CONTROL_PLANE_HOST=
CONTROL_PLANE_MACHINE_COUNT=1
WORKER_MACHINE_COUNT=2
```
This file contains the key environment variables required for deployment. Below is a description of each variable:

| Variable Name                 | Description                                                           |
|-------------------------------|-----------------------------------------------------------------------|
| `CCM_IMG`                     | The container image for the OpenNebula Kubernetes Cloud Provider.     |
| `CLUSTER_NAME`                | Name of the cluster to be deployed.                                   |
| `ONE_XMLRPC`                  | OpenNebula XML-RPC endpoint URL.                                      |
| `ONE_AUTH`                    | Authentication credentials for OpenNebula (`user:password`).          |
| `MACHINE_TEMPLATE_NAME`       | Name of the OpenNebula template used for K8s nodes.                   |
| `ROUTER_TEMPLATE_NAME`        | Name of the OpenNebula template used for VNF.                         |
| `PUBLIC_NETWORK_NAME`         | Name of the public network where external connectivity is available.  |
| `PRIVATE_NETWORK_NAME`        | Name of the private network for internal communication between nodes. |
| `CONTROL_PLANE_HOST`          | IP address assigned to the control plane node in the public network.  |
| `CONTROL_PLANE_MACHINE_COUNT` | Number of control plane nodes.                                        |
| `WORKER_MACHINE_COUNT`        | Number of worker nodes in the cluster.                                |

### Deployment

Note that the local management cluster is provisioned using Kind, with Docker serving as the underlying infrastructure.

1. Create local management cluster:
    ```shell
    make ctlptl-apply
    ```
2. Initialize the management cluster.:
    ```shell
    make clusterctl-init-full
    ```
3. Generate workload cluster:
    ```shell
    make one-apply
    ```
4. Set up Flannel in the workload cluster:
    ```shell
    make one-flannel
    ```


#### Obtain CONTROL_PLANE_HOST IPs

Since the CONTROL_PLANE_HOST IP was not specified in the .env file, it is necessary to retrieve the public and private IPs for cluster access.

First, list the VMs:

```shell
$ onevm list
ID USER      GROUP     NAME                    STAT  CPU     MEM HOST        IP            TIME
4  oneadmin  oneadmin  one-md-0-rlbnk-74ngl    runn    1      3G localhost   10.2.11.104   0d 00h02
3  oneadmin  oneadmin  one-md-0-rlbnk-rtx2k    runn    1      3G localhost   10.2.11.103   0d 00h02
2  oneadmin  oneadmin  one-8l7c6               runn    1      3G localhost   10.2.11.102   0d 00h04
1  oneadmin  oneadmin  vr-one-cp-0             runn    1    512M localhost   10.2.11.101   0d 00h04
```

Then, obtain the public IP by executing the following command (replace 1 with the appropriate VM ID):

```shell
$ onevm show 1 -j | jq -r --arg public_network "$PUBLIC_NETWORK_NAME" '.VM.TEMPLATE.NIC[] | select(.NETWORK == $public_network) | .VROUTER_IP'
172.20.0.200
```

Finally, the private IP can be retrieved from the onevm list output. For instance, in this case, it is `10.2.11.102`, associated to `one-8l7c6`.

### Deployment Diagram

The following diagram provides a simple overview of the deployed VMs across the public and private networks.

```
Public Network
─────────────────────────────┬────────────────────────────────────
                             │ PUBLIC_IP (172.20.0.200) (ep0.eth0.vr)
                     ┌ ─ ─ ─ ┼ ─ ─ ─ ┐
                     │  CAPONE vnf   │
                     │       │       │
                     │  ┌──eth0──┐   │
                     │  │        │   │
                     │  │  VM-1  │   │
                     │  │        │   │
                     │  └──eth1──┘   │
                     │       │       │
                     │  10.2.11.101  │
                     │ (ep0.eth1.vr) │
                     │       │       │
                     └ ─ ─ ─ ┼ ─ ─ ─ ┘
                             │
─────────┬───────────────────┼───────────────────┬────────────────
Private Network              │                   │
         │                   │                   │
 ┌ ─ ─ ─ ┼ ─ ─ ─ ─┐  ┌ ─ ─ ─ ┼ ─ ─ ─ ─┐  ┌ ─ ─ ─ ┼ ─ ─ ─ ─┐
 │    CAPONE cp   │  │  CAPONE worker │  │ CAPONE worker  │
 │       │        │  │       │        │  │       │        │
 │  10.2.11.102   │  │  10.2.11.103   │  │  10.2.11.104   │
 │       │        │  │       │        │  │       │        │
 │   ┌──eth0──┐   │  │   ┌──eth0──┐   │  │   ┌──eth0──┐   │
 │   │        │   │  │   │        │   │  │   │        │   │
 │   │  VM-2  │   │  │   │  VM-3  │   │  │   │  VM-4  │   │
 │   │        │   │  │   │        │   │  │   │        │   │
 │   └────────┘   │  │   └────────┘   │  │   └────────┘   │
 └ ─ ─ ─ ─ ─ ─ ─ ─┘  └ ─ ─ ─ ─ ─ ─ ─ ─┘  └ ─ ─ ─ ─ ─ ─ ─ ─┘
```

### Accessing the cluster

Once the workload cluster is set up, you can access it after obtaining the kubeconfig file:
```shell
$ install -d ~/.kube/
$ scp -J root@172.20.0.200 root@10.2.11.102:/etc/kubernetes/admin.conf ~/.kube/config
```
To check the status of nodes and pods, run:

```shell
$ kubectl get nodes,pods -A
NAME                        STATUS   ROLES           AGE     VERSION
node/one-md-0-2mhsn-tbt7w   Ready    <none>          7m7s    v1.31.4
node/one-md-0-2mhsn-zz8mw   Ready    <none>          7m22s   v1.31.4
node/one-s8qck              Ready    control-plane   7m54s   v1.31.4

NAMESPACE      NAME                                    READY   STATUS    RESTARTS       AGE
kube-flannel   pod/kube-flannel-ds-fzx7q               1/1     Running   0              119s
kube-flannel   pod/kube-flannel-ds-h7vbq               1/1     Running   0              119s
kube-flannel   pod/kube-flannel-ds-jxb2t               1/1     Running   0              119s
kube-system    pod/cloud-controller-manager-lbkbm      1/1     Running   1 (7m9s ago)   7m47s
kube-system    pod/coredns-7c65d6cfc9-85k6x            1/1     Running   0              7m46s
kube-system    pod/coredns-7c65d6cfc9-nndtz            1/1     Running   0              7m46s
kube-system    pod/etcd-one-s8qck                      1/1     Running   0              7m53s
kube-system    pod/kube-apiserver-one-s8qck            1/1     Running   0              7m53s
kube-system    pod/kube-controller-manager-one-s8qck   1/1     Running   0              7m53s
kube-system    pod/kube-proxy-9xg5q                    1/1     Running   0              7m22s
kube-system    pod/kube-proxy-kzwxf                    1/1     Running   0              7m47s
kube-system    pod/kube-proxy-p4bwx                    1/1     Running   0              7m7s
kube-system    pod/kube-scheduler-one-s8qck            1/1     Running   0              7m53s
```

