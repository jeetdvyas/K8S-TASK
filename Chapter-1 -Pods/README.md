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
# Port forwarding 
kubectl port-forward pod/student-portal 9091:80 &
# chechk local host terminal using curl command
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

# Task 5 – Multi-Container Pod with Shared Volume
Write a YAML manifest named monitor-pod.yaml that creates a single Pod named app-with-agent containing two containers 
(main-app and log-reader) sharing an emptyDir volume. Verify 2/2 Ready status, generate at least 3 HTTP requests to main-app,
and read the access logs from log-reader.
# create monitor-pod.yaml file.
vi monitor-pod.yaml
[view monitor-pod.yaml](./monitor-pod.yaml)
# Commands
```
# Create a pod using yaml file.
kubectl apply -f monitor-pod.yaml
# Check Pod running status with ip and node details.
kubectl get pod app-with-agent -o wide
# Generate 3 http request to main-app using ip address
curl -s http://172.16.168.149 > /dev/null;
# Generate nginx access log entries inside log-reader container.
kubectl exec app-with-agent -c log-reader -- cat /shared-logs/access.log
```
# Output
![](./task5op.png)

# Task 6 – Resource Limits & Event Troubleshooting
Create limited-pod.yaml for a Pod named api-worker using httpd:2.4-alpine with CPU requests 100m, memory requests 64Mi, 
CPU limits 250m, and memory limits 128Mi. Verify the configured resource metadata and capture scheduling/startup events.
# create limited-pod.yaml file.
vi limited-pod.yaml
[view limited-pod.yaml](./limited-pod.yaml) 
# Command
```
# Create a pod using yaml file.
kubectl apply -f limited-pod.yaml
# Check Pod running status with ip and node details.
kubectl get pod api-worker -o wide
# Configured resource metadata and capture scheduling/startup events.
```
# Output
![](./task6.png)

# Task 7 – Complete Environment Cleanup
Delete cache-node, student-portal, app-with-agent, and api-worker, stop any active port-forwarding processes,
and confirm zero Pods remain in the default namespace.
# Command
```
# Delete cache-node, student-portal, app-with-agent, and api-worker.
kubectl delete pod cache-node student-portal app-with-agent api-worker
# Stop any active port-forwarding processes,
pkill -f "kubectl port-forward"
# Check active/Running pods
kubectl get pods
```
# Output
![](task7op.png)
