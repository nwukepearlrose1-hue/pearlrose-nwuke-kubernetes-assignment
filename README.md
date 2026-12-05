# Kubernetes Basics – Lab Assignment 1.6

**Student:** FIRSTNAME LASTNAME
**Course:** COURSE CODE – COURSE NAME
**Instructor:** INSTRUCTOR NAME
**Date:** DATE

---

## 1. What is Kubernetes?

Kubernetes is an open-source container orchestration platform that automates the deployment, scaling, and management of containerized applications. Instead of starting containers by hand, you describe the desired state of your application in YAML files, and Kubernetes continuously works to make the cluster match that state.

## 2. Key Concepts

- **Pod:** The smallest deployable unit in Kubernetes. A Pod wraps one or more containers that share the same network IP address and storage. In this assignment each Pod runs a single Nginx container.
- **Deployment:** A controller that manages a set of identical Pods. It keeps the requested number of replicas running, replaces Pods that fail, and handles rolling updates and rollbacks.
- **Service:** A stable network endpoint (name, IP, and port) that sends traffic to all Pods matching a label selector. Pods come and go with changing IPs, but the Service address stays the same.

## 3. Installation and Execution Instructions

### Prerequisites
Install Docker, kubectl, Git, and one local cluster (Docker Desktop with Kubernetes enabled, Minikube, or Kind).

Verify the installation:
```bash
kubectl version --client
kubectl get nodes
```

### Run the project
```bash
git clone https://github.com/<your-username>/firstname-lastname-kubernetes-assignment.git
cd firstname-lastname-kubernetes-assignment

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### Access the application
Minikube:
```bash
minikube service student-web-service
```
Docker Desktop / Kind:
```bash
kubectl port-forward service/student-web-service 8080:80
```
Then open http://localhost:8080 in a browser.

## 4. Commands Used

```bash
# Verify environment
kubectl version --client
kubectl get nodes

# Part 2 – Deployment
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get pods
kubectl get pods -o wide

# Part 3 – Service
kubectl apply -f service.yaml
kubectl get services
kubectl port-forward service/student-web-service 8080:80   # or: minikube service student-web-service

# Part 4 – Scaling
kubectl scale deployment student-web-deployment --replicas=4
kubectl get pods
kubectl scale deployment student-web-deployment --replicas=2

# Part 5 – Recovery
kubectl get pods
kubectl delete pod <pod-name>
kubectl get pods
kubectl get pods

# Part 6 – Inspection
kubectl describe pod <pod-name>
kubectl logs <pod-name>

# Part 7 – Update
kubectl set image deployment/student-web-deployment nginx-container=nginx:stable-alpine
kubectl rollout status deployment/student-web-deployment
kubectl rollout history deployment/student-web-deployment
kubectl describe deployment student-web-deployment

# Part 8 – Clean up
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
kubectl get deployments
kubectl get pods
kubectl get services
```

## 5. Pod Inspection Results (Part 6)

| Field | Value |
|---|---|
| Pod name | `student-web-deployment-XXXXXXXXXX-XXXXX` |
| Container name | `nginx-container` |
| Container image | `nginx:alpine` |
| Pod status | `Running` |
| Pod IP address | `10.X.X.X` |
| Node name | `NODE-NAME` (e.g. `docker-desktop` or `minikube`) |
| Number of application replicas | `2` |

## 6. What Happened When a Pod Was Deleted

After I deleted Pod `<deleted-pod-name>`, the next `kubectl get pods` showed a new Pod with a different name being created (status `ContainerCreating`, then `Running`). This happened because the Deployment's ReplicaSet saw that only one Pod was running while two were requested, so it automatically created a replacement. The application stayed available the whole time because the other Pod kept serving traffic through the Service.

## 7. Why Multiple Replicas Are Useful

Running several replicas means the application stays available if one Pod crashes, is deleted, or its node fails, because the Service keeps sending traffic to the healthy Pods. Replicas also spread incoming requests across Pods, which lets the application handle more load, and they allow rolling updates to replace Pods one at a time without downtime.

## 8. Screenshots

| Step | Screenshot |
|---|---|
| Two running Nginx Pods (Part 2) | ![Two pods](screenshots/01-two-pods.png) |
| Nginx welcome page (Part 3) | ![Welcome page](screenshots/02-nginx-welcome.png) |
| Four running Pods (Part 4) | ![Four pods](screenshots/03-four-pods.png) |
| Pod deletion (Part 5) | ![Pod deletion](screenshots/04-pod-deleted.png) |
| Replacement Pod (Part 5) | ![Replacement pod](screenshots/05-replacement-pod.png) |
| Successful rollout and updated image (Part 7) | ![Rollout](screenshots/06-rollout-updated-image.png) |
| Clean up verification (Part 8) | ![Cleanup](screenshots/07-cleanup.png) |

## 9. Problems Encountered and Resolutions

- **Problem:** _Describe any issue you hit, e.g. `kubectl get nodes` returned "connection refused"._
  **Resolution:** _e.g. Kubernetes was not enabled in Docker Desktop; enabled it under Settings → Kubernetes and waited for the green status._
- **Problem:** _e.g. Port 8080 was already in use when running port-forward._
  **Resolution:** _e.g. Used a different local port: `kubectl port-forward service/student-web-service 8081:80`._

_(Replace with what actually happened to you. If you had no problems, say so.)_

## 10. Questions

**1. What is Kubernetes?**
Kubernetes is an open-source platform for orchestrating containers across one or more machines. It automates deploying, scaling, networking, and healing containerized applications. You declare the desired state in configuration files, and Kubernetes keeps the actual state matching it.

**2. What is the difference between a Docker container and a Kubernetes Pod?**
A Docker container is a single running instance of an image with its own isolated process and filesystem. A Pod is a Kubernetes object that wraps one or more containers and gives them a shared IP address, network namespace, and storage volumes. Kubernetes schedules and manages Pods, not individual containers.

**3. What is the purpose of a Deployment?**
A Deployment declares how many replicas of a Pod should run and which container image they use. It keeps that number of Pods running, replaces any that fail, and supports rolling updates and rollbacks. This removes the need to create or repair Pods manually.

**4. What is the purpose of a Service?**
A Service gives a group of Pods a stable name, IP address, and port, and load-balances traffic across them. Because Pods are temporary and their IPs change when they are recreated, clients connect to the Service instead of individual Pods. A NodePort Service, like the one in this lab, also exposes the application outside the cluster.

**5. Why did Kubernetes recreate the deleted Pod?**
The Deployment specifies `replicas: 2`, and its ReplicaSet constantly compares the actual number of Pods to that desired number. When one Pod was deleted, only one remained, so the controller immediately created a new Pod to restore the count to two. This self-healing is a core feature of Kubernetes.

**6. What is meant by scaling an application?**
Scaling means changing the number of running instances of an application to match demand. In this lab I scaled horizontally from two Pods to four with `kubectl scale`, then back down to two. More replicas give more capacity and availability, while fewer replicas save resources.

**7. What is the difference between `kubectl apply` and `kubectl delete`?**
`kubectl apply -f <file>` creates the resources described in a file or updates them if they already exist. `kubectl delete -f <file>` removes the resources described in that file from the cluster. Apply brings resources into the desired state, and delete tears them down.

**8. Why are multiple replicas useful?**
Multiple replicas provide high availability, because if one Pod fails the others keep serving requests. They also share incoming traffic, which improves performance under load. Finally, they make zero-downtime rolling updates possible, since Pods can be replaced one at a time.
