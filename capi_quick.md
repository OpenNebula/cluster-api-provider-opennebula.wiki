# Quick Start Guide

In this section, we will focus on the rapid deployment of CAPONE, assuming that a management cluster has already been deployed and is accessible.

For a detailed, step-by-step guide on how to deploy CAPONE from scratch, please refer to the [Installation and Requirements](https://github.com/OpenNebula/cluster-api-provider-opennebula/wiki/capi_install) section.



### Initialize the Management Cluster

To initialize the management cluster, run the following command:

```shell
$ clusterctl init --config=clusterctl-config.yaml --infrastructure=opennebula:v0.1.0
```

The system will proceed with the following installation process:
```shell
Fetching providers
Installing cert-manager version="v1.16.1"
Waiting for cert-manager to be available...
Installing provider="cluster-api" version="v1.9.4" targetNamespace="capi-system"
Installing provider="bootstrap-kubeadm" version="v1.9.4" targetNamespace="capi-kubeadm-bootstrap-system"
Installing provider="control-plane-kubeadm" version="v1.9.4" targetNamespace="capi-kubeadm-control-plane-system"
Installing provider="infrastructure-opennebula" version="v0.1.0" targetNamespace="capone-system"

Your management cluster has been initialized successfully!

You can now create your first workload cluster by running the following:

  clusterctl generate cluster [name] --kubernetes-version [version] | kubectl apply -f -
```
Once the management cluster is successfully initialized, you can move on to creating your first workload cluster. For more details, refer to the [Installation and Requirements](https://github.com/OpenNebula/cluster-api-provider-opennebula/wiki/capi_install) section section.