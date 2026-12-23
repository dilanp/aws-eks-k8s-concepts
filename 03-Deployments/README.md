# Kubernetes Deployments using Catalog Microservice
Let's create a Kubernetes Deployment for the Catalog microservice. We'll explore how Deployments manage Pods using ReplicaSets, perform rolling updates for zero downtime, and how to scale the application up and down with simple commands.

If there are no EKS clusters available for you to follow this guide then, you must first deploy one to get started. Please follow the instructions in the `README.md` file at the root directory of this repository to get one deployed onto your AWS account.

## Why Deployments?
* Ensures the desired number of Pods are always running
* Automatically replaces unhealthy Pods via its ReplicaSet
* Supports **rolling updates** for version upgrades
* Allows **easy rollback** to previous versions
* Provides **horizontal scaling** with a single command

### The Flow:
`Deployment` → manages → `ReplicaSet` → creates → `Pods`

## Review the Deployment Manifest
**03-Deployments/catalog_deployment.yaml**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalog
  labels:
    app.kubernetes.io/name: catalog
spec:
  replicas: 1
  strategy:
    rollingUpdate:
      maxUnavailable: 1
    type: RollingUpdate
  selector:
    matchLabels:
      app.kubernetes.io/name: catalog
  template:
    metadata:
      labels:
        app.kubernetes.io/name: catalog
    spec:
      securityContext:
        fsGroup: 1000
      containers:
        - name: catalog
          securityContext:
            capabilities:
              drop:
              - ALL
            readOnlyRootFilesystem: true
            runAsNonRoot: true
            runAsUser: 1000
          image: "public.ecr.aws/aws-containers/retail-store-sample-catalog:1.0.0"
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
          livenessProbe:
            httpGet:
              path: /health
              port: 8080                 
          resources:
            limits:
              cpu: 200m
              memory: 256Mi
            requests:
              cpu: 100m
              memory: 256Mi
```

### Probes

| Probe Type          | Purpose                                   | Example Path | Behavior                                                       |
| ------------------- | ----------------------------------------- | ------------ | -------------------------------------------------------------- |
| **Readiness Probe** | Checks if Pod is *ready* to serve traffic | `/health`    | If it fails, Pod is temporarily removed from Service endpoints |
| **Liveness Probe**  | Checks if container is *alive*            | `/health`    | If it fails repeatedly, kubelet restarts the container         |

> **Tip:** Liveness probes can detect deadlocks or hung processes.
>
> Use `initialDelaySeconds` or a `startupProbe` to delay early liveness checks.

### Rolling Update Strategy

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
```

* **RollingUpdate** → replaces Pods gradually without downtime
* **maxUnavailable: 1** → ensures at most one Pod is down during rollout

**Result:** Users experience **zero downtime** while updates roll out.

### Security Context Highlights

| Setting                        | Description                                                 |
| ------------------------------ | ----------------------------------------------------------- |
| `runAsNonRoot: true`           | Runs container as non-root user                             |
| `readOnlyRootFilesystem: true` | Prevents writes to filesystem                               |
| `capabilities.drop: [ALL]`     | Removes unnecessary Linux capabilities                      |
| `fsGroup: 1000`                | Ensures shared volume files are accessible to non-root user (1000) |

## Deploy the Catalog Microservice
We must first run the deployment.
```bash
cd ./03-Deployments
kubectl apply -f catalog_deployment.yaml
```
You should see the following result.
```
deployment.apps/catalog created
```
## Explore the Deployment related Kubernetes objects
### 1 - Verify Deployment
```bash
kubectl get deploy
```
Should give you a result like the following:
```
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
catalog   1/1     1            1           74s
```

### 2 - Verify ReplicaSet
```bash
kubectl get rs
```
Should give you a result like the following:
```
NAME                 DESIRED   CURRENT   READY   AGE
catalog-557c8fcf84   1         1         1       3m36s
```

### 3 - Verify Pods
```bash
kubectl get pods -o wide
```
Should give you a result like the following:
```
NAME                       READY   STATUS    RESTARTS   AGE     IP           NODE                         NOMINATED NODE   READINESS GATES
catalog-557c8fcf84-vfbvf   1/1     Running   0          7m36s   10.0.10.65   ip-10-0-10-17.ec2.internal   <none>           <none>
```

### 4 - Check rollout status
```bash
kubectl rollout status deployment/catalog
```
Should give output:
```
deployment "catalog" successfully rolled out
```

### 5 - Describe the Pod to view probes and security context

```bash
kubectl describe pod <pod-name>
kubectl describe pod catalog-557c8fcf84-vfbvf
```
Results a lot of details about the pod including logs!

### 6 - Describe the Deployment

```bash
kubectl describe deploy catalog
```
Results a lot of details about the deployment!

### 7 - Describe the Replicaset

```bash
kubectl describe rs catalog-557c8fcf84
```
Results a lot of details about the replicaset!

### 8 - Access the Application via Port Forwarding
```bash
# Expose the Pod locally using:
kubectl port-forward deploy/catalog 7080:8080

# Topology Endpoint
http://localhost:7080/topology

# Health Endpoint
http://localhost:7080/health

# Catalog - Get Products
http://localhost:7080/catalog/products

# Catalog - Get Products By ID
http://localhost:7080/catalog/products/d77f9ae6-e9a8-4a3e-86bd-b72af75cbc49

# Catalog - Get Size
http://localhost:7080/catalog/size

# Catalog - Get Tags
http://localhost:7080/catalog/tags
```

### 9 - Scale up the Deployment
Scale Up (1 → 3 replicas)
```bash
kubectl scale deployment catalog --replicas=3
```

**Check scaling**
```bash
kubectl get pods -o wide
```
You should now see 3 pods return:
```
NAME                       READY   STATUS    RESTARTS   AGE   IP            NODE                          NOMINATED NODE   READINESS GATES
catalog-557c8fcf84-84rlm   1/1     Running   0          56s   10.0.12.249   ip-10-0-12-80.ec2.internal    <none>           <none>
catalog-557c8fcf84-vfbvf   1/1     Running   0          29m   10.0.10.65    ip-10-0-10-17.ec2.internal    <none>           <none>
catalog-557c8fcf84-vjjv5   1/1     Running   0          56s   10.0.11.213   ip-10-0-11-191.ec2.internal   <none>           <none>
```

### 10 - Scale down the Deployment
Scale down (3 → 1 replicas)
```bash
kubectl scale deployment catalog --replicas=1
```
**Check again**
```bash
kubectl get pods
```
Kubernetes terminates extra Pods gracefully.

## Test rolling updates
We can test this by upgrading the app/container version.

Let's first scale up (1 → 3 replicas)
```bash
kubectl scale deployment catalog --replicas=3
```

We’ll now simulate a **version upgrade** from `1.0.0` to `1.3.0`.
```bash
# List Deployment Revisions
kubectl rollout history deployment/catalog

# Update the Deployment
kubectl set image deployment/catalog catalog=public.ecr.aws/aws-containers/retail-store-sample-catalog:1.3.0

# List Deployment Revisions
kubectl rollout history deployment/catalog
```

Verify rollout status:
```bash
kubectl rollout status deployment/catalog
```
You’ll see Pods being updated **one by one** (rolling update).

Verify the replicaset:
```bash
kubectl get rs
```
You should see the old replicaset has been replaced with a new replicaset of 3 pods in it. The old replicaset now has 0 pods init.
```
NAME                 DESIRED   CURRENT   READY   AGE
catalog-5478695567   3         3         3       2m48s
catalog-557c8fcf84   0         0         0       43m
```
Confirm the pods are now using the new image version:
```bash
kubectl get pods -o wide
kubectl describe pod <pod-name> | grep Image             # Linux
kubectl describe pod <pod-name> | Select-String 'Image:' # Windows
```
You should see version 1.3.0:
```
Image:          public.ecr.aws/aws-containers/retail-store-sample-catalog:1.3.0
```

## Test rolling back to the previous version
Let's rollback to version 1.0.0 from 1.3.0
```bash
kubectl rollout undo deployment/catalog
```
Verify the replicaset:
```bash
kubectl get rs
```
As you can notice, the older replicaset now has 3 pods and the newer one has 0.
```
NAME                 DESIRED   CURRENT   READY   AGE
catalog-5478695567   0         0         0       29m
catalog-557c8fcf84   3         3         3       71m
```

### You can also rollback to a specific revision

First, list Deployment Revisions
```bash
kubectl rollout history deployment/catalog
```
You should see the rollout revision history.
```
deployment.apps/catalog 
REVISION  CHANGE-CAUSE
2         <none>
3         <none>
```
Remember our revision history?
- Revision 1: v1.0.0
- Revision 2: v1.3.0
- Revision 3: v1.0.0

Now, you can rollback to a specific revision.
```bash
kubectl rollout undo deployment/catalog --to-revision=<X>
kubectl rollout undo deployment/catalog --to-revision=2
```
Verify the replicaset:
```bash
kubectl get rs
```
As you can notice, the newer replicaset now has 3 pods and the older one has 0.
```
NAME                 DESIRED   CURRENT   READY   AGE
catalog-5478695567   3         3         3       47m
catalog-557c8fcf84   0         0         0       88m
```
Now, if you try to list the rollout revision history again.
```
kubectl rollout history deployment/catalog
```
you should see revision 2 is gone and revision 4 has appeared.
```
deployment.apps/catalog 
REVISION  CHANGE-CAUSE
3         <none>
4         <none>
```
So, our revision history becomes...
- Revision 1: v1.0.0
- Revision 2: v1.3.0
- Revision 3: v1.0.0
- Revision 3: v1.3.0

Check the pods to verify what image version is used.
```bash
kubectl get pods -o wide
kubectl describe pod <pod-name> | grep Image             # Linux
kubectl describe pod <pod-name> | Select-String 'Image:' # Windows
```
You should see version 1.3.0 which relates to the revision 2 deployment.
```
Image:          public.ecr.aws/aws-containers/retail-store-sample-catalog:1.3.0
```
### Now, it's time to cleanup the deployment
You can use `kubectl delete` command to delete the deployment. 
```bash
kubectl delete deployment catalog
kubectl delete -f catalog_deployment.yaml
```
Verify the deployment, replicaset and pods are all gone.
```bash
kubectl get deploy
kubectl get rs
kubectl get pods
```
You may now destroy your EKS cluster to save could costs. Please use scripts and instructions in the `README.md` file at the root directory of this repository to destroy your EKS cluster.