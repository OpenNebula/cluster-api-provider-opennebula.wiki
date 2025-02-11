# Overview
A workload cluster consists of three main components:

* **Virtual Router (VNF)**: Connects the Kubernetes cluster to external networks.
* **Control Plane (CP)**: Hosts the Kubernetes management services and exposes the Kubernetes API.
* **Worker Nodes**: Run the service containers from your applications.

Each of these components is implemented using one or more virtual machines (VMs). The following diagram provides an overview of how these VMs are deployed across public and private networks.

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

From an OpenNebula point of view you'll see something like this for the example above:
```
ID USER     GROUP    NAME                                                 STAT  CPU     MEM HOST                                     TIME
 344 oneadmin oneadmin capone-md-0-ccxpl-wj2fl                              runn    1      3G localhost                            0d 00h00
 343 oneadmin oneadmin capone-md-0-ccxpl-64hpl                              runn    1      3G localhost                            0d 00h51
 342 oneadmin oneadmin capone-md-0-ccxpl-z54rl                              runn    1      3G localhost                            0d 00h51
 341 oneadmin oneadmin capone-4q6tn                                         runn    1      3G localhost                            0d 00h53
 340 oneadmin oneadmin vr-capone-cp-0                                       runn    1    512M localhost                            0d 00h53
```

In this case, the component to VM mapping is as follows:
* The virtual router is VM 340 (vr-capone-cp-0)
* The k8s control plane is VM 341 (capone-4q6tn)
* The k8s worker nodes are VMs 342, 343, 344 (capone-md-0-ccxpl-*)