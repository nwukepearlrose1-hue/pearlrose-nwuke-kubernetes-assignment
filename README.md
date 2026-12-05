# Kubernetes Basics – Lab Assignment 1.6

**Student:** Pearlrose Nwuke
**Course:** COURSE CODE – COURSE NAME
**Instructor:** Dr Kishor Gupta
**Date:** December 5, 2026
**Environment:** Windows, Docker Desktop with Kubernetes enabled (node: `desktop-control-plane`)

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
git clone https://github.com/nwukepearlrose1-hue/pearlrose-nwuke-kubernetes-assignment.git
cd pearlrose-nwuke-kubernetes-assignment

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
kubectl port-forward service/student-web-service 8080:80

# Part 4 – Scaling
kubectl scale deployment student-web-deployment --replicas=4
kubectl get pods
kubectl scale deployment student-web-deployment --replicas=2

# Part 5 – Recovery
kubectl get pods
kubectl delete pod student-web-deployment-76b6d487f6-z9fh4
kubectl get pods
kubectl get pods

# Part 6 – Inspection
kubectl describe pod student-web-deployment-76b6d487f6-zkm8d
kubectl logs student-web-deployment-76b6d487f6-zkm8d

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
| Pod name | `student-web-deployment-76b6d487f6-zkm8d` |
| Namespace | `default` |
| Container name | `nginx-container` |
| Container image | `nginx:alpine` |
| Pod status | `Running` (Ready: True, Restart Count: 0) |
| Pod IP address | `10.244.0.5` |
| Node name | `desktop-control-plane` |
| Controlled by | `ReplicaSet/student-web-deployment-76b6d487f6` |
| Number of application replicas | `2` |

## 6. What Happened When a Pod Was Deleted

Before the test, two Pods were running: `student-web-deployment-76b6d487f6-z9fh4` and `student-web-deployment-76b6d487f6-zkm8d`. I deleted `z9fh4` with `kubectl delete pod`, and the next `kubectl get pods` showed a new Pod, `student-web-deployment-76b6d487f6-xh66k`, already `Running` with an age of only 10 seconds, while `zkm8d` (8m28s old) kept running.

This happened because the Deployment is configured with `replicas: 2`. Its ReplicaSet noticed that only one Pod was left and immediately created a replacement to return to the desired state. The application stayed available the whole time because the remaining Pod continued to serve traffic through the Service.

### Scaling results (Part 4)
Running `kubectl scale ... --replicas=4` added two new Pods (`45sz6` and `z46pc`, 7 seconds old) next to the two original Pods (6m52s old), all `1/1 Running`. Scaling back to `--replicas=2` removed the two newest Pods and kept the originals.

### Update results (Part 7)
Running `kubectl set image` changed the container image from `nginx:alpine` to `nginx:stable-alpine`. `kubectl rollout status` reported that the deployment was successfully rolled out, and `kubectl rollout history` showed two revisions: revision 1 (`nginx:alpine`) and revision 2 (`nginx:stable-alpine`). `kubectl describe deployment` confirmed `Image: nginx:stable-alpine`. Kubernetes did a rolling update, replacing the old Pods with new ones without taking the application down.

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

- **Problem:** `kubectl apply -f deployment.yaml` returned `error: the path "deployment.yaml" does not exist`.
  **Resolution:** After unzipping, the project files were inside an extra subfolder. I ran `dir /s /b *.yaml*` to find them and used `cd` to move into the folder that contained `deployment.yaml`.

- **Problem:** While trying to move the files up a folder, I accidentally typed `kubectl move` instead of `move`, so the files did not move. The next command then deleted the subfolder with the files still inside it.
  **Resolution:** I re-extracted the project from the zip file and worked directly inside the folder that contained the files. I learned to check `dir` before deleting anything.

- **Problem:** Right after deploying, both Pods showed `Pending` with no node or IP assigned.
  **Resolution:** Kubernetes in Docker Desktop had not finished starting. After waiting for the node to become ready, both Pods changed to `Running`.

- **Problem:** The browser showed `localhost refused to connect` (`ERR_CONNECTION_REFUSED`) at http://localhost:8080.
  **Resolution:** The `kubectl port-forward` command had not been started yet. Once I ran it and left the terminal open, the Nginx welcome page loaded.

- **Problem:** `git push` returned `remote: Repository not found`.
  **Resolution:** The GitHub repository had been created as `Pearlrose-Nwuke-Kubernetes`, which did not match the remote URL. I renamed it to the required `pearlrose-nwuke-kubernetes-assignment` (or updated the remote URL to match) and pushed again.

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

---

**Repository:** https://github.com/nwukepearlrose1-hue/pearlrose-nwuke-kubernetes-assignment
