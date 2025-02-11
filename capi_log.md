# Troubleshooting and Logs

This page provides instructions on how to troubleshoot common issues encountered during the CAPONE deployment process, along with guidance on accessing relevant logs.

## Viewing management cluster logs

To monitor the deployment and configuration of the different VMs, or to investigate any erroneous behavior, follow these steps to access the logs.

### Step 1: Retrieve pod names
Begin by retrieving the list of deployed pods within the management cluster:

```shell
$ kubectl get pods -A
NAMESPACE                           NAME                                                             READY   STATUS    RESTARTS   AGE
capi-kubeadm-bootstrap-system       capi-kubeadm-bootstrap-controller-manager-676545ff7c-mg42k       1/1     Running   0          3h14m
capi-kubeadm-control-plane-system   capi-kubeadm-control-plane-controller-manager-656f587d76-t79dp   1/1     Running   0          3h14m
capi-system                         capi-controller-manager-59c7f9c475-bdndt                         1/1     Running   0          3h14m
capone-system                       capone-controller-manager-6cbc7489bd-72gvl                       1/1     Running   0          3h14m
cert-manager                        cert-manager-74b56b6655-wwr7h                                    1/1     Running   0          3h15m
cert-manager                        cert-manager-cainjector-55d94dc4cc-82x77                         1/1     Running   0          3h15m
cert-manager                        cert-manager-webhook-564f647c66-x24jg                            1/1     Running   0          3h15m
kube-system                         coredns-7c65d6cfc9-djt4g                                         1/1     Running   0          3h15m
kube-system                         coredns-7c65d6cfc9-xpw55                                         1/1     Running   0          3h15m
kube-system                         etcd-kind-control-plane                                          1/1     Running   0          3h15m
kube-system                         kindnet-d44wv                                                    1/1     Running   0          3h15m
kube-system                         kube-apiserver-kind-control-plane                                1/1     Running   0          3h15m
kube-system                         kube-controller-manager-kind-control-plane                       1/1     Running   0          3h15m
kube-system                         kube-proxy-2cd6h                                                 1/1     Running   0          3h15m
kube-system                         kube-scheduler-kind-control-plane                                1/1     Running   0          3h15m
local-path-storage                  local-path-provisioner-57c5987fd4-68p52                          1/1     Running   0          3h15m
```

### Step 2: Access pod logs
To view the logs for a specific pod, such as the `capone-controller-manager` pod (responsible for setting up the initial workload cluster), use the following command:
```shell
kubectl logs -n capone-system capone-controller-manager-6cbc7489bd-72gvl
```