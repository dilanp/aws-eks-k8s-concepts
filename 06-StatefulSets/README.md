# Kubernetes StatefulSets for Catalog Microservice data persistence
Let's deploy a MySQL database using Kubernetes StatefulSet for our Catalog microservice. We’ll explore StatefulSet behavior, Headless Service DNS, Pod identity, scaling order, and connect to MySQL directly inside the cluster.

If there are no EKS clusters available for you to follow this guide then, you must first deploy one to get started. Please follow the instructions in the `README.md` file at the root directory of this repository to get one deployed onto your AWS account.
## ConfigMap for MySQL connection
Update the Catalog ConfigMap to point to the new MySQL StatefulSet.

**06-StatefulSets/catalog_configmap.yaml**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: catalog
data:
  RETAIL_CATALOG_PERSISTENCE_PROVIDER: "mysql"
  #RETAIL_CATALOG_PERSISTENCE_ENDPOINT: "catalog-mysql:3306"
  RETAIL_CATALOG_PERSISTENCE_ENDPOINT: "catalog-mysql-0.catalog-mysql.default.svc.cluster.local:3306" 
  RETAIL_CATALOG_PERSISTENCE_DB_NAME: "catalogdb"
  RETAIL_CATALOG_PERSISTENCE_USER: "catalog_user"
  RETAIL_CATALOG_PERSISTENCE_PASSWORD: "dilandb101"
  RETAIL_CATALOG_PERSISTENCE_CONNECT_TIMEOUT: "5"
```
> Note: Even with a Headless Service (clusterIP: None), catalog-mysql:3306 works Kubernetes DNS resolves the Pod IP directly.
## Create Headless Service
**06-StatefulSets/catalog_mysql_headless_service.yaml**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: catalog-mysql
  labels:
    app.kubernetes.io/name: catalog
    app.kubernetes.io/instance: catalog
    app.kubernetes.io/component: mysql
    app.kubernetes.io/owner: retail-store-sample
spec:
  clusterIP: None   # Headless service
  ports:
    - port: 3306
      targetPort: mysql # Or 3306
      name: mysql
  selector:
    app.kubernetes.io/name: catalog
    app.kubernetes.io/instance: catalog
    app.kubernetes.io/component: mysql
    app.kubernetes.io/owner: retail-store-sample
```
Headless Services don't have ClusterIP. So, it enables stable DNS names like catalog-mysql-0.catalog-mysql.default.svc.cluster.local. The stable pod names even make connectivity among pods possible.
## Configure MySQL StatefulSet
**06-StatefulSets/catalog_statefulset.yaml**
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: catalog-mysql
  labels:
    app.kubernetes.io/name: catalog
    app.kubernetes.io/instance: catalog
    app.kubernetes.io/component: mysql
    app.kubernetes.io/owner: retail-store-sample
spec:
  replicas: 1
  serviceName: catalog-mysql
  selector:
    matchLabels:
      app.kubernetes.io/name: catalog
      app.kubernetes.io/instance: catalog
      app.kubernetes.io/component: mysql
      app.kubernetes.io/owner: retail-store-sample
  template:
    metadata:
      labels:
        app.kubernetes.io/name: catalog
        app.kubernetes.io/instance: catalog
        app.kubernetes.io/component: mysql
        app.kubernetes.io/owner: retail-store-sample
    spec:
      containers:
        - name: mysql
          image: "public.ecr.aws/docker/library/mysql:8.0"
          imagePullPolicy: IfNotPresent
          env:
            - name: MYSQL_ROOT_PASSWORD
              value: my-secret-pw
            - name: MYSQL_DATABASE
              value: catalogdb
            - name: MYSQL_USER
              value: catalog_user
            - name: MYSQL_PASSWORD
              value: dilandb101
          ports:
            - name: mysql
              containerPort: 3306
              protocol: TCP
          volumeMounts:
            - name: data
              mountPath: /var/lib/mysql
      volumes:
        - name: data
          emptyDir: {}
```
The config map databasee connection details (database name, username and password) must match with the MySQL statefulset environment variables to enable the application-database connectivity.

Also, Notice the `spec.selector` in headless service and the `spec.selector.matchLabels` in MySQL stateful set are matching. This creates the connection between the two.

## Deploy Kubernetes mainfests
```bash
cd ./06-StatefulSets/
kubectl apply -f .
```
All K8s objects should get created at once.
```
service/catalog-service created
configmap/catalog created
deployment.apps/catalog created
service/catalog-mysql created
statefulset.apps/catalog-mysql created
```
Inspect the statefulset.
```bash
kubectl get sts
```
It has been created.
```
NAME            READY   AGE
catalog-mysql   1/1     2m17s
```
Next, check the services.
```bash
kubectl get svc
```
We see 2 services. The first is the headless service `catalog-service` for catalog MySQL with Cluster-IP set to **None** just as we defined. The second is the cluster ip service for the catalog app pods.
```
NAME              TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
catalog-mysql     ClusterIP   None             <none>        3306/TCP   17m
catalog-service   ClusterIP   172.20.205.126   <none>        8080/TCP   17m
kubernetes        ClusterIP   172.20.0.1       <none>        443/TCP    6h9m
```
Get pod details. Give it some time if the application pod status comes back with **CrashLoopBackOff**.
```bash
kubectl get pods -o wide
```
We have both Catalog application and MySQL pods running.
```
NAME                       READY   STATUS    RESTARTS        AGE     IP            NODE                          NOMINATED NODE   READINESS GATES
catalog-5778494868-b7tjl   1/1     Running   3 (2m33s ago)   2m45s   10.0.10.36    ip-10-0-10-116.ec2.internal   <none>           <none>
catalog-mysql-0            1/1     Running   0               2m45s   10.0.12.106   ip-10-0-12-175.ec2.internal   <none>           <none>
```
Check the logs for the application pod or deployment to see any issues.
```bash
kubectl logs -f deploy/catalog
```
It suggests no errors as we see following logs. Press Ctrl+C to break out of the logs.
```
Using mysql database catalog-mysql-0.catalog-mysql.default.svc.cluster.local:3306
Running database migration...
Database migration complete
```
## Test DNS resolution
Let's connecto a running busybox pod in the cluster to inspect the DNS details of our MySQL headless service.
```bash
kubectl run dns-test --image=busybox:1.28 -it --rm
```
Run a basic nslookup command for the MySQL headless service.
```bash
nslookup catalog-mysql
```
We see the following.
```
Server:    172.20.0.10
Address 1: 172.20.0.10 kube-dns.kube-system.svc.cluster.local

Name:      catalog-mysql
Address 1: 10.0.12.106 catalog-mysql-0.catalog-mysql.default.svc.cluster.local
```
>Notice the IP address of catalog-mysql servicve is **10.0.12.106**. It is the same IP address of the **catalog-mysql-0** pod as we saw earlier!

You may exit the busybox interactive shell using the exit command.
```bash
exit
```
if you wish you may update the config map database configuration with this DNS record.
```yaml
  RETAIL_CATALOG_PERSISTENCE_PROVIDER: "mysql"
  #RETAIL_CATALOG_PERSISTENCE_ENDPOINT: "catalog-mysql:3306" 
  RETAIL_CATALOG_PERSISTENCE_ENDPOINT: "catalog-mysql-0.catalog-mysql.default.svc.cluster.local:3306" 
  RETAIL_CATALOG_PERSISTENCE_DB_NAME: "catalogdb"
  RETAIL_CATALOG_PERSISTENCE_USER: "catalog_user"
  RETAIL_CATALOG_PERSISTENCE_PASSWORD: "dilandb101"
  RETAIL_CATALOG_PERSISTENCE_CONNECT_TIMEOUT: "5"
```
## Test StatefulSet orderes pod creation
Let's run these 2 commands together. The first command increases the statefulset to 3 replicas from 1 replica and the second command watches the pod creation process.
```bash
kubectl scale statefulset catalog-mysql --replicas=3
kubectl get pods -w
```
As you can observe the `catalog-mysql-2` pod was created only after the `catalog-mysql-1` pod has been created. You'll have to use Ctrl+C to break the pod watching process. 
```
statefulset.apps/catalog-mysql scaled
NAME                       READY   STATUS              RESTARTS        AGE
catalog-5778494868-b7tjl   1/1     Running             3 (4h37m ago)   4h37m
catalog-mysql-0            1/1     Running             0               4h37m
catalog-mysql-1            0/1     ContainerCreating   0               1s
catalog-mysql-1            1/1     Running             0               11s
catalog-mysql-2            0/1     Pending             0               0s
catalog-mysql-2            0/1     Pending             0               0s
catalog-mysql-2            0/1     ContainerCreating   0               0s
catalog-mysql-2            0/1     ContainerCreating   0               1s
catalog-mysql-2            1/1     Running             0               12s
```
Let's try to scale down too. Run the following 2 commands at once.
```bash
kubectl scale statefulset catalog-mysql --replicas=1
kubectl get pods -w
```
As you can see the `catalog-mysql-2`pod was terminated first followed by the pod `catalog-mysql-1`. this is the reverse order to the scale up operation. You'll have to use Ctrl+C to break the pod watching process. 
```
statefulset.apps/catalog-mysql scaled
NAME                       READY   STATUS      RESTARTS        AGE
catalog-5778494868-b7tjl   1/1     Running     3 (4h46m ago)   4h46m
catalog-mysql-0            1/1     Running     0               4h46m
catalog-mysql-1            1/1     Running     0               8m55s
catalog-mysql-2            0/1     Completed   0               8m44s
catalog-mysql-2            0/1     Completed   0               8m44s
catalog-mysql-2            0/1     Completed   0               8m44s
catalog-mysql-1            1/1     Terminating   0               8m55s
catalog-mysql-1            1/1     Terminating   0               8m55s
catalog-mysql-1            0/1     Completed     0               8m57s
catalog-mysql-1            0/1     Completed     0               8m57s
catalog-mysql-1            0/1     Completed     0               8m57s
```
Now let's test the accidental statefulset pod deletion and see what happens. First, check pods.
```bash
kubectl get pods
```
The name of the MySQL pod is: **catalog-mysql-0**. Let's delete that pod now.
```bash
kubectl delete pod catalog-mysql-0
```
The pod deletion is successful.
```
pod "catalog-mysql-0" deleted from default namespace
```
Now, let's check how K8s has replaces the pod.
```bash
kubectl get pods
```
As you can see the replacement pod has the exact same name: **catalog-mysql-0** ✅.
```
NAME                       READY   STATUS    RESTARTS        AGE
catalog-5778494868-b7tjl   1/1     Running   3 (4h56m ago)   4h56m
catalog-mysql-0            1/1     Running   0               101s
```
**Very important note:** Since the MySQL database Pod uses an *emptyDir* volume, the data stored inside the Pod is ephemeral — it exists only for the Pod’s lifetime.

👉 When you delete and recreate the Pod, the entire database is reinitialized, and any previously created data (for example, products, tags, etc.) is lost.  This clearly demonstrates why we need persistent storage — which you must address using **EBS CSI Driver** and **PersistentVolumeClaims**.

**Another important note: StatefulSet Scaling ≠ MySQL Replication**

> Scaling MySQL StatefulSet to multiple replicas only creates **independent MySQL servers**.
> Kubernetes does **not** configure replication automatically.
>
> To build master–replica replication, you’d need:
>
> * Custom **init scripts** or **sidecar containers**
> * Commands like `CHANGE MASTER TO` and `START SLAVE;`
> * Or use **Bitnami MySQL Helm Chart**, which sets up replication automatically.
>
> **StatefulSet gives identity and stability; replication logic must be handled separately.**
## Verify database connection inside the cluster
Connect to MySql client pod.
```bash
# PowerShell
kubectl run mysql-client --rm -it`
  --image=mysql:8.0`
  --restart=Never`
  -- mysql -h catalog-mysql -u catalog_user -p

# Bash
kubectl run mysql-client --rm -it \
  --image=mysql:8.0 \
  --restart=Never \
  -- mysql -h catalog-mysql -u catalog_user -p
```
When the prompt waits enter the password.
```
dilandb101
```
Run some SQL commands to see databases, tables and data.
```sql
SHOW DATABASES;
USE catalogdb;
SHOW TABLES;
SELECT * FROM products;
SELECT * FROM tags;
SELECT * FROM product_tags;
EXIT;
```
## Access the Catalog application via port forwarding
After MySQL StatefulSet is up, we can test our Catalog app which now connects to the MySQL database.
```bash
# Port-forward to Catalog Service
kubectl port-forward svc/catalog-service 7080:8080

# Try in the browser
http://localhost:7080/topology
```
Sample output of the topology endpoint
```json
{
  "databaseEndpoint": "catalog-mysql-0.catalog-mysql.default.svc.cluster.local:3306",
  "persistenceProvider": "mysql"
}
```
### Test endpoints:
| Endpoint                                                                                                                                                   | Description           |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| [http://localhost:7080/topology](http://localhost:7080/topology)                                                                                           | View service topology |
| [http://localhost:7080/health](http://localhost:7080/health)                                                                                               | Health check          |
| [http://localhost:7080/catalog/products](http://localhost:7080/catalog/products)                                                                           | Get all products      |
| [http://localhost:7080/catalog/products/d77f9ae6-e9a8-4a3e-86bd-b72af75cbc49](http://localhost:7080/catalog/products/d77f9ae6-e9a8-4a3e-86bd-b72af75cbc49) | Get product by ID     |
| [http://localhost:7080/catalog/size](http://localhost:7080/catalog/size)                                                                                   | Get catalog size      |
| [http://localhost:7080/catalog/tags](http://localhost:7080/catalog/tags)                                                                                   | Get tags              |

## Cleanup K8s resources
Use the command to cleanup all objects at once.
```bash
kubectl delete -f .
```
Confirms the deletion.
```
service "catalog-service" deleted from default namespace
configmap "catalog" deleted from default namespace
deployment.apps "catalog" deleted from default namespace
service "catalog-mysql" deleted from default namespace
statefulset.apps "catalog-mysql" deleted from default namespace
```
You may now destroy your EKS cluster to save could costs. Please use scripts and instructions in the `README.md` file at the root directory of this repository to destroy your EKS cluster.
