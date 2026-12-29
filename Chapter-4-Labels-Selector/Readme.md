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
![](task2.png)
# Task 3 – Live Label Remediation & Tagging:
 During a security audit, `session-cache` passed compliance review: add `pci=compliant` to `session-cache` without restarting it.
 Reassign `ledger-dev` so its `env` label changes from `dev` to `qa`.
 Remove the `gpu` label completely from `fraud-prod`.
 Add `team=fintech-sre` to every Pod in `fintech-grid` that has `pci=compliant` in a **single command**.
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
![](./task3.png)
