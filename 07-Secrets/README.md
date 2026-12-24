# Kubernetes Secrets for Catalog Microservice database credentials
Let's see how to use Kubernetes Secrets to store and manage sensitive information such as database usernames and passwords securely for our Catalog microservice and its MySQL StatefulSet.

If there are no EKS clusters available for you to follow this guide then, you must first deploy one to get started. Please follow the instructions in the `README.md` file at the root directory of this repository to get one deployed onto your AWS account.
## Secrets for MySQL Credentials
**07-Secrets/catalog_mysql_secrets.yaml**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: catalog-db
data:
  RETAIL_CATALOG_PERSISTENCE_USER: "Y2F0YWxvZw=="
  RETAIL_CATALOG_PERSISTENCE_PASSWORD: "ZGlsYW5kYjEwMQ=="
```
> Secrets must store values in **Base64** encoded.
> You can use an [Online Base64 Converter](https://www.base64encode.org/) to verify the encoded values.

The decoded values are:
- RETAIL_CATALOG_PERSISTENCE_USER: *catalog*
- RETAIL_CATALOG_PERSISTENCE_PASSWORD: *dilandb101*
## Reference Secret values in MySQL StatefulSet
**07-Secrets/catalog_statefulset.yaml**
```yaml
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
              valueFrom:
                secretKeyRef:
                  name: catalog-db
                  key: RETAIL_CATALOG_PERSISTENCE_USER
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: catalog-db
                  key: RETAIL_CATALOG_PERSISTENCE_PASSWORD
```
> Secrets are injected directly as environment variables.
## Update the ConfigMap
**07-Secrets/catalog_configmap.yaml**

The username and password can now be removed from the config map.
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: catalog
data:
  RETAIL_CATALOG_PERSISTENCE_PROVIDER: "mysql"
  RETAIL_CATALOG_PERSISTENCE_ENDPOINT: "catalog-mysql-0.catalog-mysql.default.svc.cluster.local:3306"   
  RETAIL_CATALOG_PERSISTENCE_DB_NAME: "catalogdb"
  #RETAIL_CATALOG_PERSISTENCE_USER: "catalog_user"
  #RETAIL_CATALOG_PERSISTENCE_PASSWORD: "dilandb101"
  RETAIL_CATALOG_PERSISTENCE_CONNECT_TIMEOUT: "5"
```
## Reference Secret in Deployment
Update the Catalog Deployment to load both ConfigMap and Secret as environment sources.

**07-Secrets/catalog_deployment.yaml**
```yaml
    spec:
      securityContext:
        fsGroup: 1000
      containers:
        - name: catalog
          envFrom:
            - configMapRef:
                name: catalog
            - secretRef:
                name: catalog-db
```
> Application Pods can now securely read DB credentials via environment variables.
## Deploy the K8s setup
Now we can go ahead and deploy the setup.
```bash
cd ./07-Secrets/
kubectl apply -f .
```
It should get created.
```
service/catalog-service created
configmap/catalog created
deployment.apps/catalog created
service/catalog-mysql created
secret/catalog-db created
statefulset.apps/catalog-mysql created
```
Make sure the secret is created.
```bash
kubectl get secret
```
It's there.
```
NAME         TYPE     DATA   AGE
catalog-db   Opaque   2      43s
```
Describe the secret.
```bash
kubectl describe secret catalog-db
```
It shows the 2 secrets but not the values. The YAML output format should show you the secret values.
```bash
kubectl get secret catalog-db -o yaml
```
## Access the application
First get the service name of the application.
```bash
kubectl get svc
```
The service name is: `catalog-service`
```
NAME              TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
catalog-mysql     ClusterIP   None           <none>        3306/TCP   20m
catalog-service   ClusterIP   172.20.51.90   <none>        8080/TCP   20m
kubernetes        ClusterIP   172.20.0.1     <none>        443/TCP    30m
```
Let's use port-forwarding to make the app available locally.
```bash
# Port-forward Catalog Pod
kubectl port-forward svc/catalog-service 7080:8080
```
### Test Endpoints
| Endpoint                                              | Description            |
| ----------------------------------------------------- | ---------------------- |
| `http://localhost:7080/topology`                      | Check service topology |
| `http://localhost:7080/health`                        | Health check           |
| `http://localhost:7080/catalog/products`              | List all products      |
| `http://localhost:7080/catalog/products/<product-id>` | Get product by ID      |
| `http://localhost:7080/catalog/size`                  | Product count          |
| `http://localhost:7080/catalog/tags`                  | List tags              |
Press Ctrl+C to end port forwarding session once you finish testing the endpoints.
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
secret "catalog-db" deleted from default namespace
statefulset.apps "catalog-mysql" deleted from default namespace
```
You may now destroy your EKS cluster to save could costs. Please use scripts and instructions in the `README.md` file at the root directory of this repository to destroy your EKS cluster.
