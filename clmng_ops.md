# Kubernetes Cluster Management with CAPONE

## Overview

This guide provides detailed instructions for managing Kubernetes clusters using CAPONE. The goal is to offer a clear, step-by-step approach for:
 - Initializing a management cluster.
 - Creating and managing workload clusters.
 - Deleting workload clusters.

### Prerequisites
It is assumed that the management cluster is already deployed and the networking configured. If you need to set up your local environment from scratch, please refer to the [Installation and Requirements](https://github.com/OpenNebula/cluster-api-provider-opennebula/wiki/capi_install) section for detailed instructions.


### Management Cluster Deployment Methods

The management cluster can be deployed using different methods, including OneKE or alternatives such as Kind. Access to the cluster is required for all operations, and this needs the kubeconfig file for connecting to the management cluster's Kubernetes API.

#### Option 1: Deploying OneKE

If you choose to deploy the management cluster using OneKE, please refer to the [Operating OneKE](https://github.com/OpenNebula/one-apps/wiki/oneke_ops#operating-oneke) guide for detailed instructions on configuring access to the cluster.

#### Option 2: Deploying with Kind

Alternatively, you can deploy the management cluster using Kind. To do so, run the following command from the root directory of this repository:

```shell
make ctlptl-apply
```
This command will create the management cluster and provide you with access to it.

## Initialize the Management Cluster

To initialize the management cluster, run the following command:

```shell
$ clusterctl init --config=clusterctl-config.yaml --infrastructure=opennebula:v0.1.7
```

The system will proceed with the installation process:
```shell
Fetching providers
Installing cert-manager version="v1.16.1"
Waiting for cert-manager to be available...
Installing provider="cluster-api" version="v1.10.6" targetNamespace="capi-system"
Installing provider="bootstrap-kubeadm" version="v1.10.6" targetNamespace="capi-kubeadm-bootstrap-system"
Installing provider="control-plane-kubeadm" version="v1.10.6" targetNamespace="capi-kubeadm-control-plane-system"
Installing provider="infrastructure-opennebula" version="v0.1.7" targetNamespace="capone-system"

Your management cluster has been initialized successfully!

You can now create your first workload cluster by running the following:

  clusterctl generate cluster [name] --kubernetes-version [version] | kubectl apply -f -
```

## Creating a Workload Cluster

Once the management cluster has been successfully initialized, you can proceed with creating your first workload cluster. To begin, you need to set the environment variables for the OpenNebula cluster configuration.

For detailed information on each variable, please refer to the [Cluster Definition File Guide](https://github.com/OpenNebula/cluster-api-provider-opennebula/wiki/clmng_quick#step-0-cluster-definition-file) Guide.

### Set the Environment Variables

```shell
export CCM_IMG=ghcr.io/opennebula/cloud-provider-opennebula:latest
export CLUSTER_NAME=one
export ONE_XMLRPC=http://<OpenNebula cluster endpoint>:2633/RPC2
export ONE_AUTH=oneadmin:<password>
export CONTROL_PLANE_HOST=
export CONTROL_PLANE_MACHINE_COUNT=1
export WORKER_MACHINE_COUNT=2
export MASTER_TEMPLATE_NAME=capone131-master
export ROUTER_TEMPLATE_NAME=capone131-router
export WORKER_TEMPLATE_NAME=capone131-worker
export PUBLIC_NETWORK_NAME=public
export PRIVATE_NETWORK_NAME=private
```

### Define the Cluster Images and Templates

Create a JSON definition (cluster.json) that includes the images and templates for your cluster:

```json
{
  "clusterImages": [
    {
      "imageName": "router",
      "devPrefix": "vd",
      "path": "https://d24fmfybwxpuhu.cloudfront.net/service_VRouter-6.10.0-3-20250424.qcow2"
    },
    {
      "imageName": "node",
      "devPrefix": "vd",
      "path": "https://d24fmfybwxpuhu.cloudfront.net/capone-6.10.0-3-20250205.qcow2"
    }
  ],
  "clusterTemplates": [
    {
      "templateName": "$ROUTER_TEMPLATE_NAME",
      "templateContent": [
        "CONTEXT = [",
        "NETWORK = YES,",
        "ONEAPP_VNF_DNS_ENABLED = YES,",
        "ONEAPP_VNF_DNS_NAMESERVERS = \"1.1.1.1,8.8.8.8\",",
        "ONEAPP_VNF_DNS_USE_ROOTSERVERS = NO,",
        "ONEAPP_VNF_NAT4_ENABLED = YES,",
        "ONEAPP_VNF_NAT4_INTERFACES_OUT = eth0,",
        "ONEAPP_VNF_ROUTER4_ENABLED = YES,",
        "SSH_PUBLIC_KEY = \"$USER[SSH_PUBLIC_KEY]\",",
        "TOKEN = YES]",
        "CPU = 1",
        "DISK = [IMAGE = router]",
        "GRAPHICS = [LISTEN = 0.0.0.0, TYPE = vnc]",
        "LXD_SECURITY_PRIVILEGED = true",
        "MEMORY = 512",
        "NIC_DEFAULT = [MODEL = virtio]",
        "OS = [ARCH = x86_64, FIRMWARE_SECURE = YES]",
        "VROUTER = YES"
      ]
    },
    {
      "templateName": "$MASTER_TEMPLATE_NAME",
      "templateContent": [
        "CONTEXT = [",
        "BACKEND = YES,",
        "NETWORK = YES,",
        "GROW_FS = /,",
        "SET_HOSTNAME = $NAME,",
        "SSH_PUBLIC_KEY = \"$USER[SSH_PUBLIC_KEY]\",",
        "TOKEN = YES ]",
        "CPU = 1",
        "DISK = [IMAGE = node, SIZE = 16384]",
        "GRAPHICS = [LISTEN = 0.0.0.0, TYPE = vnc]",
        "HYPERVISOR = kvm",
        "LXD_SECURITY_PRIVILEGED = true",
        "MEMORY = 3072",
        "OS = [ARCH = x86_64, FIRMWARE_SECURE = YES]",
        "SCHED_REQUIREMENTS = \"HYPERVISOR=kvm\"",
        "VCPU = 2"
      ]
    },
    {
      "templateName": "$WORKER_TEMPLATE_NAME",
      "templateContent": [
        "CONTEXT = [",
        "BACKEND = YES,",
        "NETWORK = YES,",
        "GROW_FS = /,",
        "SET_HOSTNAME = $NAME,",
        "SSH_PUBLIC_KEY = \"$USER[SSH_PUBLIC_KEY]\",",
        "TOKEN = YES ]",
        "CPU = 1",
        "DISK = [IMAGE = node, SIZE = 16384]",
        "GRAPHICS = [LISTEN = 0.0.0.0, TYPE = vnc]",
        "HYPERVISOR = kvm",
        "LXD_SECURITY_PRIVILEGED = true",
        "MEMORY = 3072",
        "OS = [ARCH = x86_64, FIRMWARE_SECURE = YES]",
        "SCHED_REQUIREMENTS = \"HYPERVISOR=kvm\"",
        "VCPU = 2"
      ]
    }
  ]
}
```

### Export Templates and Images as Environment Variables

Process the JSON with envsubst and jq to make it consumable by the controller:

```bash
export CLUSTER_TEMPLATES=$(
  envsubst '$ROUTER_TEMPLATE_NAME $MASTER_TEMPLATE_NAME $WORKER_TEMPLATE_NAME' < cluster.json | \
  jq -c '
    .clusterTemplates
    | map({
        templateName: .templateName,
        templateContent: (.templateContent | join("\n"))
      })
  '
)

export CLUSTER_IMAGES=$(
  jq -c '
    .clusterImages
    | map({
        imageName: .imageName,
        imageContent: "PATH = \"\(.path)\"\nDEV_PREFIX = \"\(.devPrefix)\""
      })
  ' cluster.json
)
```

### Generate and Apply the Cluster Configuration
Next, generate the cluster configuration and apply it using kubectl:

```shell
clusterctl generate cluster one --infrastructure=opennebula --config=clusterctl-config.yaml | kubectl apply -f -
```

### Retrieve the Kubeconfig for the Workload Cluster

Retrieve the kubeconfig for the newly created cluster:

```shell
clusterctl get kubeconfig one > kubeconfig.yaml
```

### Add a Container Network Interface (CNI) to the Workload Cluster

Optionally, you may choose to add a Container Network Interface (CNI) to your workload cluster. For example, to deploy Flannel:

```shell
kubectl --kubeconfig <(clusterctl get kubeconfig one) apply -f test/e2e/kubeadm/data/cni/kube-flannel.yml
```

### Verify the Cluster Nodes

Finally, verify the nodes in the cluster:

```shell
$ kubectl --kubeconfig=kubeconfig.yaml get node
NAME                   STATUS   ROLES           AGE     VERSION
one-g89nf              Ready    control-plane   5m      v1.31.4
one-md-0-cmq95-djz7d   Ready    <none>          4m27s   v1.31.4
one-md-0-cmq95-kjrrm   Ready    <none>          4m12s   v1.31.4
```

## Adding Nodes to the Workload Cluster

Initially, check the status of the MachineDeployment. At this point, the ``one-md-0`` machine deployment has 2 replicas, both of which are running and up to date.

```shell
$ kubectl get md
NAME       CLUSTER   REPLICAS   READY   UPDATED   UNAVAILABLE   PHASE     AGE    VERSION
one-md-0   one       2          2       2         0             Running   8m4s   v1.31.4
```
To add a new node to the cluster, scale the deployment by updating the replica count. Execute the following command to scale the deployment from 2 to 3 replicas:

```shell
$ kubectl patch md one-md-0 -n default --type merge -p '{"spec":{"replicas": 3}}'
```

After applying the patch, verify the updated machine deployment:

```shell
$ kubectl get md
NAME       CLUSTER   REPLICAS   READY   UPDATED   UNAVAILABLE   PHASE     AGE   VERSION
one-md-0   one       3          3       3         0             Running   13m   v1.31.4
```

Lastly, list the virtual machines to confirm that the new node has been successfully provisioned and integrated into the cluster:

```shell
$ onevm list
ID USER     GROUP    NAME                    STAT  CPU     MEM HOST         TIME
5  oneadmin oneadmin one-md-0-lcbxd-ghfcq    runn    1      3G localhost    0d 00h00
4  oneadmin oneadmin one-md-0-lcbxd-c6kht    runn    1      3G localhost    0d 00h11
3  oneadmin oneadmin one-md-0-lcbxd-p5m7q    runn    1      3G localhost    0d 00h11
2  oneadmin oneadmin one-qlbtz               runn    1      3G localhost    0d 00h13
1  oneadmin oneadmin vr-one-cp-0             runn    1    512M localhost    0d 00h13
```

**Note**: The most recent node, ``one-md-0-lcbxd-ghfcq``, has just been created, while the other nodes, such as ``one-md-0-lcbxd-c6kht`` and ``one-md-0-lcbxd-p5m7q``, were provisioned earlier. This confirms the successful addition of the new node.

## Deleting the Workload Cluster

Follow the steps below to safely remove a workload cluster:

1. **Verify Cluster Status and Resources**

    Begin by verifying the status and resources of the cluster. This will provide a detailed description of the cluster's components and their current state.

    ```shell
    $ clusterctl describe cluster one
    NAME                                                READY  SEVERITY  REASON  SINCE
    Cluster/one                                         True                     36m
    ├─ClusterInfrastructure - ONECluster/one
    ├─ControlPlane - KubeadmControlPlane/one            True                     36m
    │ └─Machine/one-qlbtz                               True                     36m
    │   └─MachineInfrastructure - ONEMachine/one-qlbtz
    └─Workers
    └─MachineDeployment/one-md-0                        True                     24m
        └─3 Machines...                                 True                     36m
    ```

2. **Delete the Cluster**

    To delete the cluster, execute the following command:
    ```shell
    kubectl delete cluster one
    ```

3. **Confirm Cluster Deletion**

    After the deletion process is complete, confirm that the cluster has been successfully removed by attempting to describe it once more. The expected output should indicate that the cluster no longer exists, and the VMs will have been deleted as well.

    ```shell
    $ clusterctl describe cluster one
    Error: clusters.cluster.x-k8s.io "one" not found
    ```