# Task 1 – Multi-Tier Microservice Fleet Labeling:
Create a dedicated Namespace named `fintech-grid` and launch **6 standalone Pods** inside it with the exact images and labels below:
- `gateway-prod` (`nginx:1.27-alpine`) -> `app=gateway`, `tier=edge`, `env=prod`, `pci=compliant`
- `gateway-stage` (`nginx:1.27-alpine`) -> `app=gateway`, `tier=edge`, `env=stage`
- `ledger-prod` (`httpd:2.4-alpine`) -> `app=ledger`, `tier=core`, `env=prod`, `pci=compliant`
- `ledger-dev` (`httpd:2.4-alpine`) -> `app=ledger`, `tier=core`, `env=dev`
- `fraud-prod` (`httpd:2.4-alpine`) -> `app=fraud-engine`, `tier=core`, `env=prod`, `pci=compliant`, `gpu=enabled`
- `session-cache` (`redis:7.2-alpine`) -> `app=cache`, `tier=data`, `env=prod`
Display all 6 Pods in a table that shows dedicated columns for `APP`, `TIER`, `ENV`, and `PCI`.
# Command
```
# Create the namespace
kubectl create namespace fintech-grid

# Launch all 6 standalone Pods with exact images and labels
kubectl run gateway-prod -n fintech-grid --image=nginx:1.27-alpine \
  --labels="app=gateway,tier=edge,env=prod,pci=compliant"

kubectl run gateway-stage -n fintech-grid --image=nginx:1.27-alpine \
  --labels="app=gateway,tier=edge,env=stage"

kubectl run ledger-prod -n fintech-grid --image=httpd:2.4-alpine \
  --labels="app=ledger,tier=core,env=prod,pci=compliant"

kubectl run ledger-dev -n fintech-grid --image=httpd:2.4-alpine \
  --labels="app=ledger,tier=core,env=dev"

kubectl run fraud-prod -n fintech-grid --image=httpd:2.4-alpine \
  --labels="app=fraud-engine,tier=core,env=prod,pci=compliant,gpu=enabled"

kubectl run session-cache -n fintech-grid --image=redis:7.2-alpine \
  --labels="app=cache,tier=data,env=prod"

# Verify all 6 Pods with dedicated columns for APP, TIER, ENV, and PCI
kubectl get pods -n fintech-grid -L app,tier,env,pci
```
# Output
![](./task1.png)
# Task 2 – Precision Equality & Set-Based Queries:
Write and execute **5 separate** `kubectl` query commands against `fintech-grid` to return:
1. Only Pods that are in `prod` **and** belong to the `core` tier.
2. All Pods whose `env` is either `dev` or `stage` (using a set-based selector).
3. All `prod` Pods whose `tier` is neither `edge` nor `data`.
4. Only Pods that carry the `pci` label key (regardless of value).
5. Only Pods in `prod` that **do not** have the `pci` label key (identifying non-compliant production workloads).
# Command
```
# Only Pods in prod AND core tier
kubectl get pods -n fintech-grid -l 'env=prod,tier=core' --show-labels

# All Pods whose env is either dev or stage (set-based selector)
kubectl get pods -n fintech-grid -l 'env in (dev,stage)' --show-labels

# All prod Pods whose tier is neither edge nor data
kubectl get pods -n fintech-grid -l 'env=prod,tier notin (edge,data)' --show-labels

# Only Pods that carry the pci label key (regardless of value)
kubectl get pods -n fintech-grid -l 'pci' --show-labels

# Only Pods in prod that do NOT have the pci label key
kubectl get pods -n fintech-grid -l 'env=prod,!pci' --show-labels
```
# Output
![](task2.png)
# Task 3 – Live Label Remediation & Tagging:
 During a security audit, `session-cache` passed compliance review: add `pci=compliant` to `session-cache` without restarting it.
 Reassign `ledger-dev` so its `env` label changes from `dev` to `qa`.
 Remove the `gpu` label completely from `fraud-prod`.
 Add `team=fintech-sre` to every Pod in `fintech-grid` that has `pci=compliant` in a **single command**.
# Command
```
# Add pci=compliant to session-cache without restarting
kubectl label pod session-cache -n fintech-grid pci=compliant

# Reassign ledger-dev env label from dev to qa (--overwrite required)
kubectl label pod ledger-dev -n fintech-grid env=qa --overwrite

# Remove the gpu label completely from fraud-prod (trailing minus '-')
kubectl label pod fraud-prod -n fintech-grid gpu-

# Add team=fintech-sre to every Pod with pci=compliant in a single command
kubectl label pods -n fintech-grid -l 'pci=compliant' team=fintech-sre

# Display updated labels across all Pods
kubectl get pods -n fintech-grid --show-labels
```
# Output
![](./task3.png)
# Task 4 – Deployment with `matchExpressions` & Canary Traffic Routing:
Inside `fintech-grid`, create:
- A Deployment named `payment-v1` (2 replicas, `httpd:2.4-alpine`) whose Pods carry labels `service=payment`, `track=stable`, `env=prod` (custom homepage: `"Payment v1 Stable"`).
- A Deployment named `payment-canary` (1 replica, `httpd:2.4-alpine`) whose Pods carry labels `service=payment`, `track=canary`, `env=prod` (custom homepage: `"Payment v2 Canary"`).
- A single ClusterIP Service named `payment-svc` on port `80` whose selector routes traffic to **both** `payment-v1` and `payment-canary` simultaneously (3 total endpoints).
Verify the Service has all 3 Pod IPs registered as endpoints and send multiple HTTP requests from a test client Pod inside `fintech-grid` to demonstrate responses arriving from both Stable and Canary Pods.
# Command
```
#Firtsly create yaml file
kubectl apply -f payment-stack.yaml
# Wait for deployments to be ready
kubectl rollout status deployment/payment-v1 -n fintech-grid
kubectl rollout status deployment/payment-canary -n fintech-grid

# Verify payment-svc has 3 Pod IP endpoints
kubectl get endpoints payment-svc -n fintech-grid

# Send multiple HTTP requests from a temporary client Pod
kubectl run test-client -n fintech-grid --rm -it --restart=Never --image=busybox:1.36 -- \
  sh -c 'for i in $(seq 1 10); do wget -qO- http://payment-svc; done'
```
[view payment-stack.yaml](./payment-stack.yaml)
# Output
![](./task4.png)

# Task 5 – Pod Quarantine Simulation:
Select **one running Pod** from `payment-v1` and remove it from `payment-svc` load balancing and from `payment-v1` management **without deleting or stopping that Pod**, while labeling it `debug=isolated`. Prove that:
`payment-v1` automatically spun up a replacement Pod so `payment-svc` still has `3` healthy endpoints.
Your isolated Pod is still `Running` with `debug=isolated` and is **not** listed in `payment-svc` endpoints.
# Command
```
# Pick one running Pod from payment-v1
POD_NAME=$(kubectl get pods -n fintech-grid -l 'service=payment,track=stable' -o jsonpath='{.items[0].metadata.name}')
echo "Isolating pod: $POD_NAME"

# Remove it from payment-svc (remove service/track labels) and add debug=isolated
kubectl label pod "$POD_NAME" -n fintech-grid service- track- debug=isolated

# Verify payment-v1 spun up a replacement Pod (3 total running Pods matching service=payment)
kubectl get pods -n fintech-grid -l 'service=payment' -o wide

# Verify payment-svc still has 3 healthy endpoints (isolated Pod IP is excluded)
kubectl get endpoints payment-svc -n fintech-grid

# Verify isolated Pod is still Running with debug=isolated
kubectl get pod "$POD_NAME" -n fintech-grid --show-labels -o wide
```
# Output
![](./task5.png)
# Task 6 – Targeted Bulk Deletion & Final Cleanup:
First, delete **only Pods** in `fintech-grid` whose `env` is in `(qa, stage)` using a single selector-based delete command and confirm `prod` Pods were unaffected. Finally, delete the entire `fintech-grid` Namespace and verify your cluster is clean.
# Command
```
# Delete only Pods whose env is in (qa, stage) using a single selector-based command
kubectl delete pods -n fintech-grid -l 'env in (qa,stage)'

# Confirm prod Pods are unaffected
kubectl get pods -n fintech-grid -L env

# Delete the entire fintech-grid Namespace
kubectl delete namespace fintech-grid

# Verify the cluster is clean
kubectl get ns fintech-grid
```
# Output
![](./task6.png)
