# Kubernetes Pods using Catalog Microservice
Let's deploy a **Single Pod** for the **Catalog Microservice** from the AWS Retail Store Sample App.

If there are no EKS clusters available for you to follow this guide then, you must first deploy one to get started. Please follow the instructions in the `README.md` file at the root directory of this repository to get one deployed onto your AWS account.

## Review the Pod Manifest
**02-Pods/catalog_pod.yaml**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: catalog-pod
  labels:
    app: catalog
spec:
  containers:
    - name: catalog
      image: "public.ecr.aws/aws-containers/retail-store-sample-catalog:1.3.0"
      ports:
        - name: http
          containerPort: 8080
          protocol: TCP
      resources:
        limits:   
          cpu: "200m"
          memory: "256Mi"
        requests: 
          cpu: "100m"
          memory: "128Mi" 
      readinessProbe:
        httpGet:
          path: /health
          #path: /topology
          port: 8080

```

## Deploy the Pod

```bash
cd ./02-Pods/
kubectl apply -f catalog_pod.yaml
```

✅ Expected output:

```
pod/catalog-pod created
```

## Verify pod status

```bash
kubectl get pods
```

Example output:

```
NAME           READY   STATUS    RESTARTS   AGE
catalog-pod    1/1     Running   0          54s
```

## Describe the pod

```bash
kubectl describe pod catalog-pod
```

This command shows detailed Pod info like:
* Image used
* Events
* Probes
* Resource requests/limits

## View pod logs

```bash
kubectl logs -f catalog-pod
```

Example logs:

```
Using in-memory database
Running database migration...
Database migration complete
```

## Access the application via port forwarding
Note: You might have to use `Ctrl+C` to break free from port forwarding.
```bash
# Expose the Pod locally using:
kubectl port-forward pod/catalog-pod 7080:8080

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

Try the above the above endpoints on a browser after port forwarding. Now check logs of the pods in a new terminal window and you should be able to see new log entries.
```bash
kubectl logs -f catalog-pod
```
Example logs:
```
Using in-memory database
Running database migration...
Database migration complete
[GIN] 2026/12/22 - 16:30:49 | 200 |     186.324µs |       127.0.0.1 | GET      "/topology"
[GIN] 2026/12/22 - 16:30:50 | 404 |      34.858µs |       127.0.0.1 | GET      "/favicon.ico"
[GIN] 2026/12/22 - 16:31:44 | 200 |     849.434µs |       127.0.0.1 | GET      "/catalog/products"
[GIN] 2026/12/22 - 16:32:00 | 200 |     243.447µs |       127.0.0.1 | GET      "/catalog/size"
[GIN] 2026/12/22 - 16:32:10 | 200 |     279.585µs |       127.0.0.1 | GET      "/catalog/tags"
[GIN] 2026/12/22 - 16:34:06 | 200 |     509.711µs |       127.0.0.1 | GET      "/catalog/products/d77f9ae6-e9a8-4a3e-86bd-b72af75cbc49"s
```

## Connect inside the pod

Use `kubectl exec` to open a shell inside the container:

```bash
kubectl exec -it catalog-pod -- sh
```
Run command inside the interactive pod shell. Use `exit` to leave the container shell.

```bash
sh-5.2$ id
uid=1000(appuser) gid=1000(appuser) groups=1000(appuser)
sh-5.2$ ls
LICENSES.md  main
sh-5.2$ cat /etc/os-release 
NAME="Amazon Linux"
VERSION="2023"
ID="amzn"
ID_LIKE="fedora"
VERSION_ID="2023"
PLATFORM_ID="platform:al2023"
PRETTY_NAME="Amazon Linux 2023.8.20250908"
ANSI_COLOR="0;33"
CPE_NAME="cpe:2.3:o:amazon:amazon_linux:2023"
HOME_URL="https://aws.amazon.com/linux/amazon-linux-2023/"
DOCUMENTATION_URL="https://docs.aws.amazon.com/linux/"
SUPPORT_URL="https://aws.amazon.com/premiumsupport/"
BUG_REPORT_URL="https://github.com/amazonlinux/amazon-linux-2023"
VENDOR_NAME="AWS"
VENDOR_URL="https://aws.amazon.com/"
SUPPORT_END="2029-06-30"
sh-5.2$ exit
```

## Step-08: Clean Up

```bash
kubectl delete pod catalog-pod
kubectl delete -f catalog_pod.yaml
```

✅ Output:
```
pod "catalog-pod" deleted from default namespace
```

You may now destroy your EKS cluster to save could costs. Please use scripts and instructions in the `README.md` file at the root directory of this repository to destroy your EKS cluster.
