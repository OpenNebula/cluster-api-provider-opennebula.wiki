# LoadBalancer Service Example
This guide provides an example of deploying applications within a workload cluster. Specifically, it demonstrates how to set up a Nginx application with multiple instances, exposing it through a LoadBalancer Service

## Deploying a Nginx Application with a LoadBalancer Service

### Step 1: Create a Deployment

The following YAML defines a Deployment for a Nginx application with two replicas:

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
```

Apply the Deployment using:
```shell
kubectl apply -f deployment.yaml
```

### Step 2: Create a LoadBalancer Service

Now, define a LoadBalancer Service to expose the Nginx deployment externally:

```yaml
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

Apply the Service using:
```shell
kubectl apply -f service.yaml
```

### Step 3: Verify the Deployment and Service

To ensure that the Deployment is running correctly, execute:
```shell
$ kubectl get deployments
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   2/2     2            2           4h19m
```

Next, verify the status of the LoadBalancer Service:
```shell
$ kubectl get services
NAME            TYPE           CLUSTER-IP      EXTERNAL-IP      PORT(S)        AGE
kubernetes      ClusterIP      10.96.0.1       <none>           443/TCP        4h39m
nginx-service   LoadBalancer   10.96.243.105   <EXTERNAL-IP>    80:30591/TCP   3h36m
```

Once the LoadBalancer Service is created, it will provide a public-facing IP that directs incoming traffic to the Nginx deployment. Look for the EXTERNAL-IP column in the output and access the application in your browser or via curl:

```shell
curl http://<EXTERNAL-IP>
```