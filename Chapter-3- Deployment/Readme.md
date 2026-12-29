# Task 1 – Production Deployment Manifest in Custom Namespace
   Create a Namespace named `retail-prod`. Write a declarative YAML manifest named `catalog-deploy.yaml` 
   that creates a Deployment named `catalog-api` inside `retail-prod` with the following specifications:
   * Container name `catalog-server` running image `nginx:1.25-alpine` on port `80`
   * 4 replicas
   * RollingUpdate strategy configured so at most 1 Pod can be unavailable and at most 1 Pod can surge during updates.
# Commands
```
# Create namespace first, "retail-prod".
kubectl create namespace retail-prod
# Create yaml file of Deployment 
vi catalog-deploy.yaml 
# Apply YAML file and verify the deployment.
kubectl apply -f catalog-deploy.yaml
kubectl get deployments,pods -n retail-prod
```
[View catalog-deploy.yaml](./catalog-deploy.yaml)
# Output
![](./task1.png)
