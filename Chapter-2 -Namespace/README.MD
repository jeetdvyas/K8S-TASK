# Task 1 — Hybrid Namespace Provisioning
Create three Namespaces in your cluster:
• ecommerce-dev (created imperatively from the command line)
• ecommerce-stage (created declaratively using a YAML manifest with labels team=platform and tier=staging)
• ecommerce-prod (created declaratively using a YAML manifest with labels team=platform and tier=production)

Verify all three Namespaces exist and display their labels.
# Command
```
# Created namespce (ns) imperatively.
kubectl create ns ecommerce-dev
# Created namespace declaratively with labels.
vi namespace.yaml
# Apply the yaml file 
kubectl apply -f namespace.yaml
# All three namespace with labels
kubectl get namespace --show-labels
```
[view namespace.yaml](./namespace.yaml)
# Output
![](./task1.png)

# Task 2 – Identical Workload Names Across Environments:
Deploy a Pod named checkout-pod inside all three Namespaces 
(ecommerce-dev, ecommerce-stage, and ecommerce-prod), each running nginx:1.27-alpine:
• Customize the homepage of checkout-pod in ecommerce-dev to say "Checkout Service - DEV"
• Customize the homepage of checkout-pod in ecommerce-stage to say "Checkout Service - STAGING"
• Customize the homepage of checkout-pod in ecommerce-prod to say "Checkout Service - PRODUCTION"
List all three checkout-pod instances together in a single command output showing their respective Namespaces and internal IPs.
# Command
```
# Deploy a pod checkout-pod inside all namespace.
kubectl run checkout-pod --image=nginx:1.27-alpine -n ecommerce-dev
kubectl run checkout-pod --image=nginx:1.27-alpine -n ecommerce-stage
kubectl run checkout-pod --image=nginx:1.27-alpine -n ecommerce-prod
# Customize the homepage of pod in every namespace.
kubectl exec -n ecommerce-dev checkout-pod -- sh -c 'echo "Checkout Service - DEV" > /usr/share/nginx/html/index.html'
kubectl exec -n ecommerce-stage checkout-pod -- sh -c 'echo "Checkout Service - STAGING" > /usr/share/nginx/html/index.html'
kubectl exec -n ecommerce-prod checkout-pod -- sh -c 'echo "Checkout Service - PRODUCTION" > /usr/share/nginx/html/index.html'
# List all namespace details in single command.
kubectl get pods -A -o wide | grep checkout-pod
```
# Output
![](./task2.png)

# Task 3 – Context Switching Workflow:
Modify your current kubeconfig context so ecommerce-stage becomes your active default Namespace. 
Run a Pod listing command without passing any namespace flag to prove only ecommerce-stage Pods are returned. Afterward, 
switch your context back to default, and prove default is active again.
# Command
```
# Switching active context default namespace to ecommerce-stage.
kubectl config set-context --current --namespace=ecommerce-stage
# Check pod
kubectl get pods
# Switching the context to default namespace back
kubectl config set-context --current --namespace=default
# Verify
kubectl config view --minify | grep namespace
```
# Output
![](./task3.png)

# Task 4 – Cross-Namespace Service Discovery:
Expose checkout-pod in ecommerce-prod internally on port 80 under the Service name checkout-svc. 
From a temporary diagnostic container launched inside ecommerce-dev, query checkout-svc in ecommerce-prod using 
its full Kubernetes DNS name and confirm it returns "Checkout Service - PRODUCTION". 
(Short DNS name alone must fail—test both short name and FQDN to observe the difference!)
# Commands
```
# Expose checkout-pod in ecommerce-prod internally o port 80 as chechkout-svc
kubectl expose pod checkout-pod -n ecommerce-prod --name=checkout-svc --port=80 --target-port=80
# A temporary dignostic container inside ecommerce-dev and test both DNS name.
kubectl run net-check --rm -it --image=busybox:1.36 -n ecommerce-dev -- sh -c "
echo '--- Short Name Test ---';
wget -qO- --timeout=5 http://checkout-svc || echo 'Short name failed as expected';
echo '--- FQDN Test ---';
wget -qO- --timeout=5 http://checkout-svc.ecommerce-prod.svc.cluster.local
"
```
# Output
![](./task4.png)

# Task 5 – Enforcing Namespace Pod & Compute Quotas:
Apply a ResourceQuota named stage-limits to the ecommerce-stage Namespace that restricts the total number of Pods to a maximum of 3, 
total CPU requests to 500m, and total Memory requests to 512Mi. Inspect ecommerce-stage to show both the configured hard limits and 
the current usage count.
# Command
```
# Create a Resource-Quota yaml file name stage-limits.
vi stage-quota.yaml
# Apply yaml file to tun
kubectl apply -f stage-limits.yaml
# Display hard limits and current usage.
kubectl describe quota stage-limits -n ecommerce-stage
```
[stage-quota.yaml](./stage-quota.yaml)
# Output
![](./task5.png)
# Task 6 – Complete Environment Cleanup:
Ensure your current kubeconfig context is set to default, delete ecommerce-dev, ecommerce-stage, and ecommerce-prod, 
and verify that all Pods, Services, and Quotas inside those Namespaces have been completely removed.
# Command
```
# All Context to default
kubectl config set-context --current --namespace=default
# Delete all namespace
kubectl delete namespace ecommerce-dev ecommerce-dev ecommerce-prod
# ALL Resources remove
kubectl get all,resourcequota -A | grep ecommerce || echo "All ecommerce resources removed"
```
# Output
![](./task6.png)
