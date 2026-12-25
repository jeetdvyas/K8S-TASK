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

# Task 3 – Live Webpage Customization & Port Forwarding
Without deleting or recreating student-portal, update its default Nginx webpage to return "Welcome to Student Portal - Kubernetes Track", forward local port 9091 to port 80, and prove http://localhost:9091 returns the custom message.
# Commands
```
# Execute command in specific container using -c 
kubectl exec student-portal -- sh -c 'echo "Welcome to Student Portal - Kubernetes Track" > /usr/share/nginx/html/index.html'
#Port forwarding 
kubectl port-forward pod/student-portal 9091:80 &
#chechk local host terminal using curl command
curl http://localhost:9091
```
# Output
![](./task3op.png)

# Task 4 – Ephemeral Diagnostic Pod
Launch a temporary busybox:1.36 Pod named net-check that sends an HTTP request to student-portal using its internal Pod IP, 
prints the response, and automatically deletes itself upon completion.
# Command
```
# A temporary interactive pod that delete itself automatically on exit [Ephemeral pod]
kubectl run net-check --image=busybox:1.36 --rm -it --restart=Never -- wget -qO- http://172.16.168.144
# verify the pod status
kubectl get pods
```
# Output
![](./task4op.png)
