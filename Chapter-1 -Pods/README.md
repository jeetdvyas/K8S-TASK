# Chapter 01 – Pods & Multi-Container Pods 
# Task 1 – Specific Image Tag & Metadata Extraction
Create a Pod named `cache-node` using the official `redis:7.2-alpine` image exposing port `6379`. 
Wait until it enters the `Running` state, then extract and display only the Pod's internal IP address and the worker node name it is scheduled on.
### Commands
```bash
# To create cache-node imperatively method.
kubectl run cache-node --image=redis:7.2-alpine --port=6379  
# To extact Ip address, Node name.
kubectl get pod cache-node -o wide  
```
# Output
![Task 1 Output](./Task-1OP.png)
  
