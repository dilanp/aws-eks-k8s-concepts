# Kubernetes ConfigMap for Catalog Microservice
Let's understand how to use a Kubernetes ConfigMap to externalize application configuration for our Catalog microservice. We will use similar deployment and service YAML manifests that we used in the `04-Services-ClusterIP` guide again.

If there are no EKS clusters available for you to follow this guide then, you must first deploy one to get started. Please follow the instructions in the `README.md` file at the root directory of this repository to get one deployed onto your AWS account.
## Review the ConfigMap manifest
**05-Config-Maps/catalog_configmap.yaml**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: catalog
data:
  RETAIL_CATALOG_PERSISTENCE_PROVIDER: "in-memory"
  RETAIL_CATALOG_PERSISTENCE_ENDPOINT: ""
  RETAIL_CATALOG_PERSISTENCE_DB_NAME: "catalogdb"
  RETAIL_CATALOG_PERSISTENCE_USER: "catalog_user"
  RETAIL_CATALOG_PERSISTENCE_PASSWORD: ""
  RETAIL_CATALOG_PERSISTENCE_CONNECT_TIMEOUT: "5"
```
> 🔹 Even though the defaults are already set in the app, we explicitly define them in the ConfigMap.
> This demonstrates *Configuration as Code* — making all runtime configuration visible and manageable via Kubernetes manifests.
## Update the Deployment YAML to link with the ConfigMap
> This tells Kubernetes to load all key-value pairs from the ConfigMap as environment variables inside the container.
> The `configMapRef.name` in Deployment YAML must match with the `metadata.name` in ConfigMap YAML.
```yaml
      containers:
        - name: catalog
          envFrom:
            - configMapRef:
                name: catalog
```
## Deploy and verify
Deploy the deployment, service and config map.
```bash
cd ./05-Config-Maps/
kubectl apply -f catalog_deployment.yaml
kubectl apply -f catalog_clusterip_service.yaml
kubectl apply -f catalog_configmap.yaml
```
All ran successfully.
```
deployment.apps/catalog created
service/catalog-service created
configmap/catalog created
```
Ensure your config map is running.
```bash
kubectl get cm
```
You should see something similar to the following.
```
NAME               DATA   AGE
catalog            6      6m4s
kube-root-ca.crt   1      30m
```
You may also try to describe your config map.
```bash
kubectl describe cm catalog
```
You should be able to view all key-value pairs in the config map.

Let's retrieve the pod details that was deployed.
```bash
kubectl get pods
```
Note the **pod name**.
```
NAME                       READY   STATUS    RESTARTS   AGE
catalog-6f755c7d7f-95pfp   1/1     Running   0          9m12s
```
Now, we should be able to verify whether the settings that we configured in the config map are available as environnment variables in the pod. We must interactively connect to pod to test this.
```bash
kubectl exec -it <pod-name> -- env | grep RETAIL_               # Linux/MacOS
kubectl exec -it <pod-name> -- env | Select-String 'RETAIL_'    # Windows

kubectl exec -it catalog-6f755c7d7f-95pfp -- env | Select-String 'RETAIL_'
```
All 6 config map settings are available.
```
RETAIL_CATALOG_PERSISTENCE_USER=catalog_user
RETAIL_CATALOG_PERSISTENCE_CONNECT_TIMEOUT=5
RETAIL_CATALOG_PERSISTENCE_DB_NAME=catalogdb
RETAIL_CATALOG_PERSISTENCE_ENDPOINT=
RETAIL_CATALOG_PERSISTENCE_PASSWORD=
RETAIL_CATALOG_PERSISTENCE_PROVIDER=in-memory
```
## Clean up Kubernetes object
You may delete all resources at once by running the following command inside the directory where all your K8s manifests reside.
```bash
kubectl delete -f .
```
Confirms the deletion of k8s objects.
```
service "catalog-service" deleted from default namespace
configmap "catalog" deleted from default namespace
deployment.apps "catalog" deleted from default namespace
```
You may now destroy your EKS cluster to save could costs. Please use scripts and instructions in the `README.md` file at the root directory of this repository to destroy your EKS cluster.
