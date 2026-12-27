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
