# Overview

This repository implements the Kubernetes Cluster API [CAPI](https://github.com/kubernetes-sigs/cluster-api) for OpenNebula. CAPI offers a standardized API and tooling to simplify the provisioning and lifecycle management of Kubernetes clusters, supporting multiple infrastructure providers through an extensible architecture.

CAPONE integrates with an existing OpenNebula installation, enabling the automated provisioning of dedicated virtual machines (VMs) for building a Kubernetes workload cluster, including both the nodes and control plane.