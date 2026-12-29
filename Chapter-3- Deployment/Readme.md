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
# Task 2 – Self-Healing Proof
  Record the exact names and ages of all 4 Pods belonging to `catalog-api`. Delete two of those Pods simultaneously.
  Immediately capture the Pod list to demonstrate that Kubernetes automatically spun up two new replacement Pods 
  to restore the desired replica count of 4.
# Command
```
# Get all 4 pods recode of exact names and ages.
kubectl get pods -n retail-prod -o wide

# Delete two pods simultaneously 
 kubectl delete -n retail-prod pod catalog-api-67d6f59b7d-cg28z catalog-api-67d6f59b7d-dqbqq  

# Immediately capture the pod list to show new replacement.
kubectl get pods -n retail-prod
```
# Output
![](./task2.png)

# Task 3 – Traffic Spike Horizontal Scaling
 Scale `catalog-api` up from 4 replicas to 7 replicas to handle a simulated flash-sale traffic spike. 
 Verify all 7 Pods are scheduled and running, then scale the Deployment back down to 3 replicas after the spike ends.
# Command
```
# Scale-up pod to 7 
kubectl scale deployment/catalog-api --replicas=7 -n retail-prod

# Check Pod number increase from 4 to 7 (-w = Watch)
kubectl get pods -n retail-prod -w
kubectl get pods -n retail-prod 

# Scale Down replicas to 3
kubectl scale deployment/catalog-api --replicas=3 -n retail-prod

# Check Pod number increase from 4 to 7 (-w = Watch)
kubectl get pods -n retail-prod 
```
# Output
![](./task3.png)
# Task 4 – Multi-Stage Rolling Upgrade with Change Annotations
Perform two sequential rolling updates on `catalog-api` (recording clear change-cause descriptions for each revision):
   Revision 2: Upgrade `catalog-server` image to `nginx:1.26-alpine` and wait until rollout finishes completely.
   Revision 3: Upgrade `catalog-server` image to `nginx:1.27-alpine` and wait until rollout finishes completely.

   Display the rollout history showing all 3 revisions along with their recorded change descriptions, and list all ReplicaSets in `
   retail-prod` showing which ReplicaSet currently owns the 3 active Pods.
   # Command
```
# Upgrade to nginx:1.26-alpine , 
kubectl set image deployment/catalog-api catalog-server=nginx:1.26-alpine -n retail-prod
kubectl annotate deployment/catalog-api kubernets.io/change-cause="Upgrade catalog-server to nginx:1.26-alpine"  --overwrite -n retail-prod
kubectl rollout status deployment/catalog-api -n retail-prod

# Upgrade to nginx:1.27-alpine
kubectl set image deployment/catalog-api catalog-server=nginx:1.27-alpine -n retail-prod
kubectl annotate deployment/catalog-api kubernets.io/change-cause="Upgrade catalog-server to nginx:1.27-alpine"  --overwrite -n retail-prod
kubectl rollout status deployment/catalog-api -n retail-prod

# Display all history of revision and list all replicasets
kubectl rollout history deployment/catalog-api -n retail-prod
kubectl get rs -n retail-prod -o wide
```
# Output
![](task44.png)

# Task 5 – Faulty Release Recovery & Specific Revision Rollback:
Attempt to update `catalog-api` to an invalid image `nginx:1.99-nonexistent`. Observe and capture the Deployment/Pod status proving that existing healthy Pods continue serving traffic without full outage despite the failed new Pod(s). Then roll `catalog-api` directly back to **Revision 2** (`nginx:1.26-alpine`)—not Revision 3—and verify that all active Pods are running `nginx:1.26-alpine`.
# Commands
```
# Attempt to update pod with invalid image of nginx.
kubectl set image deployment/catalog-api catalog-server=nginx:1.99-nonexisting -n retail-prod
kubectl annotate deployment/catalog-api kubernetes.io/change-cause="Faulty update" --overwrite -n retail-prod

# Observe Deployment and pod status
kubectl get deployment/catalog-api -n retail-prod
kubectl get pods -n retail-prod

# Rollback revison
kubectl rollout undo deployment/catalog-api --to-revision=2 -n retail-prod
kubectl rollout status deployment/catalog-api -n retail-prod
kubectl get pods -n retail-prod -o wide
```
# Command
![](./task5.png)

# Task 6 – Complete Environment Cleanup:
Delete the `catalog-api` Deployment and the `retail-prod` Namespace, remove any temporary local manifest files if desired (after saving them for submission),
and confirm no resources from this assessment remain on the cluster.
# Command
```
# Delete TEh catalog-api Deployment and name space retail-prod.
kubectl delete deployment catalog-api -n retail-prod
kubectl delete namespace retail-prod
rm -f catalog-deploy.yaml

# confirm no resource remain in cluster.
kubectl get ns retial-prod
```
# Output
![](task6.png)
