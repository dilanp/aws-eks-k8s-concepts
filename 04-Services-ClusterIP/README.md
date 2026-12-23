# Kubernetes ClusterIP Services using Catalog Microservice
Let's create a Kubernetes ClusterIP Service for the Catalog microservice. We will use a very similar deployment YAML manifest to the one we used in the `03-Deployments` guide. This deployment should spin up 3 replicas.

If there are no EKS clusters available for you to follow this guide then, you must first deploy one to get started. Please follow the instructions in the `README.md` file at the root directory of this repository to get one deployed onto your AWS account.

## Review the ClusterIP Service manifest
**04-Services-ClusterIP/catalog_clusterip_service.yaml**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: catalog-service
  labels:
    app.kubernetes.io/name: catalog
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: catalog
  ports:
    - name: http
      port: 8080
      targetPort: 8080
      protocol: TCP
```
The secret of services is the `selector`. It matches the pods using the selector.
## Deploy the service
We must first start with the deployment.
```bash
cd ./04-Services-ClusterIP/
kubectl apply -f catalog_deployment.yaml
```
Notice the confirmation:
```
deployment.apps/catalog created
```
## Inspections of Service related Kubernetes object
Let's inspect the pods first.
```bash
kubectl get pods
```
Confirms 3 pods are running.
```
NAME                       READY   STATUS    RESTARTS   AGE
catalog-5478695567-4g7sz   1/1     Running   0          65s
catalog-5478695567-gp98m   1/1     Running   0          65s
catalog-5478695567-vkv8g   1/1     Running   0          65s
```
Inspect the replicaset.
```bash
kubectl get rs
```
We should see a replicaset with 3 pods.
```
NAME                 DESIRED   CURRENT   READY   AGE
catalog-5478695567   3         3         3       3m45s
```
And, inspect the deployment.
```bash
kubectl get deploy
```
The catalog deployment should be available.
```
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
catalog   3/3     3            3           5m22s
```
Everything is available as expected so, we can go ahead and deploy the ClusterIP service.
```bash
kubectl apply -f catalog_clusterip_service.yaml
```
And we get the confirmation.
```
service/catalog-service created
```
Time to inspect the service.
```bash
kubectl get svc
```
And, the `catalog-service` is there!
```
NAME              TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
catalog-service   ClusterIP   172.20.50.61   <none>        8080/TCP   89s
kubernetes        ClusterIP   172.20.0.1     <none>        443/TCP    8h
```
Let's figure out the private IP addresses of the pods.
```bash
kubectl get pods -o wide
```
The pod IPs are: **10.0.12.249**, **10.0.10.65** and **10.0.11.244**.
```
NAME                       READY   STATUS    RESTARTS   AGE   IP            NODE                          NOMINATED NODE   READINESS GATES
catalog-5478695567-4g7sz   1/1     Running   0          13m   10.0.12.249   ip-10-0-12-80.ec2.internal    <none>           <none>
catalog-5478695567-gp98m   1/1     Running   0          13m   10.0.10.65    ip-10-0-10-17.ec2.internal    <none>           <none>
catalog-5478695567-vkv8g   1/1     Running   0          13m   10.0.11.244   ip-10-0-11-191.ec2.internal   <none>           <none>
```
You can use the following `kubectl` command to figure out endpoint IPs of a service.
```bash
kubectl get endpointslices
```
As expected the `catalog-service` has same IP address endpoints pointing to.
```
NAME                    ADDRESSTYPE   PORTS   ENDPOINTS                            AGE
catalog-service-qfm7k   IPv4          8080    10.0.10.65,10.0.11.244,10.0.12.249   7m55s
kubernetes              IPv4          443     10.0.10.88,10.0.12.157               8h
```
Now, let's scale up the deployment to 8 replicas.
```bash
kubectl scale deploy catalog --replicas=8
```
Let's verify the pod details again.
```bash
kubectl get pods -o wide
```
Note the private IP addresses of the pods.
```
NAME                       READY   STATUS    RESTARTS   AGE   IP            NODE                          NOMINATED NODE   READINESS GATES
catalog-5478695567-4g7sz   1/1     Running   0          21m   10.0.12.249   ip-10-0-12-80.ec2.internal    <none>           <none>
catalog-5478695567-dtq4n   1/1     Running   0          43s   10.0.10.119   ip-10-0-10-17.ec2.internal    <none>           <none>
catalog-5478695567-gp98m   1/1     Running   0          21m   10.0.10.65    ip-10-0-10-17.ec2.internal    <none>           <none>
catalog-5478695567-jhrrb   1/1     Running   0          43s   10.0.11.213   ip-10-0-11-191.ec2.internal   <none>           <none>
catalog-5478695567-kgpzc   1/1     Running   0          43s   10.0.12.169   ip-10-0-12-80.ec2.internal    <none>           <none>
catalog-5478695567-nf6j6   1/1     Running   0          43s   10.0.11.184   ip-10-0-11-191.ec2.internal   <none>           <none>
catalog-5478695567-vkv8g   1/1     Running   0          21m   10.0.11.244   ip-10-0-11-191.ec2.internal   <none>           <none>
catalog-5478695567-zqp88   1/1     Running   0          43s   10.0.10.34    ip-10-0-10-17.ec2.internal    <none>           <none>
```
Then we run the `endpointslices` command again.
```bash
kubectl get endpointslices
```
The endpoint IP addresses do match!
```
NAME                    ADDRESSTYPE   PORTS   ENDPOINTS                                        AGE
catalog-service-qfm7k   IPv4          8080    10.0.10.65,10.0.11.244,10.0.12.249 + 5 more...   14m
kubernetes              IPv4          443     10.0.10.88,10.0.12.157                           8h
```
We can run the describe kubectl command on the endpointslices to see more details of the service endpoints.
```bash
kubectl describe endpointslices <endpointslice-name>
kubectl describe endpointslices catalog-service-qfm7k
```

## Inspection of Service connectivity
In order to check we need to make use of a curl test pod. Let's get a curl test pod running in our EKS cluster and interactively go inside its shell.
```bash
kubectl run test --image=curlimages/curl -it --rm -- sh
```
Now, we are inside the interactice shell of the curl test pod. Let's call the `topology` endpoint of the app at `catalog-service` service - port `8080`. We found the service name and port by running `kubectl get svc` command already.
```bash
curl http://catalog-service:8080/topology
```
And, we get the expected output!
```json
{"databaseEndpoint":"N/A","persistenceProvider":"in-memory"}
```
Next, we can try the health endpoint.
```bash
curl http://catalog-service:8080/health
```
And, it comes back with `OK` as expected.
Exit the curl test pod shell by typing `exit`.
```bash
exit
```

## Inspection of Service DNS resolution
By default every ClusterIP services get a DNS record that is local to the cluster. Let's run a `busybox` pod to in the EKS cluster to verify the service DNS.
```bash
kubectl run dns-test --image=busybox:1.28 -it --rm
```
Now, we are inside the pod. Let's run a basic nslookup on the `catalog-service`.
```bash
nslookup catalog-service
```
It reveals the DNS record of the service! The DNS record IP address matches with the one we saw after running the `kubectl get svc` command.
```
Server:    172.20.0.10
Address 1: 172.20.0.10 kube-dns.kube-system.svc.cluster.local

Name:      catalog-service
Address 1: 172.20.50.61 catalog-service.default.svc.cluster.local
```
So, the DNS record of any Kubernetes service would be: **`<service-name>.<namespace>.svc.cluster.local`**

Again, exit the pod shell by typing `exit`.
```bash
exit
```

## Cleanup Kubernetes objects
First, delete the service.
```bash
kubectl delete svc catalog-service
```
Next, delete the deployment.
```bash
kubectl delete deploy catalog
```
Finally, make sure all objects are gone.
```bash
kubectl get svc
kubectl get deploy
kubectl get pods
```
You may now destroy your EKS cluster to save could costs. Please use scripts and instructions in the `README.md` file at the root directory of this repository to destroy your EKS cluster.