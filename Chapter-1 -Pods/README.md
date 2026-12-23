# Chapter 01 – Pods & Multi-Container Pods 
# Task 1 – Specific Image Tag & Metadata Extraction
Create a Pod named `cache-node` using the official `redis:7.2-alpine` image exposing port `6379`. 
Wait until it enters the `Running` state, then extract and display only the Pod's internal IP address and the worker node name it is scheduled on.
# Commands
kubectl run cache-node --image=redis:7.2-alpine --port=6379  <-- To create cache-node imperatively method.
kubectl get pod cache-node -o wide  <-- To extact Ip address, Node name.  
