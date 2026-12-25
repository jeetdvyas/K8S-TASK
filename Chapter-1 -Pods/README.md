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
  
# Task 2 - Declarative Web Pod with Environment variable
Write a YAML manifest file named portal-pod.yaml to deploy a Pod named student-portal running nginx:1.27-alpine on container port 80 with three environment variables: INSTITUTE_NAME, COURSE_TRACK, and BATCH_YEAR.

# First Create portal-pod.yaml file using vi editor
vi portal-pod.yaml
- [view portal-pod.yaml](./portal-pod.yaml)
# Commands
```bash
# Create/ update the pod from the yaml file
kubectl apply -f portal-pod.yaml
# verify the pod status
kubectl get pods
kubectl exec student-portal --printenv INSTITUTE_NAME
# Execute command inside running pod
kubectl exec student-portal --printenv | grep -E "INSTITUTE_NAME|COURSE_TRCK|BATCH_YEAR"
```
# Output
![](./task2op.png)
