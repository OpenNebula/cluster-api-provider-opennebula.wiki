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