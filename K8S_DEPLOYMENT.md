# Week 11 Containerization & Kubernetes Deployment Evidence

Fill out every field below after deploying `ccd-cloud-deployment` (3 replicas) on **minikube** and/or **AWS EKS**, testing self-healing, and cleaning up the cluster.

- **Student Name:** Kushal Timalsena
- **Student ID:** 7576188
- **Cluster Type Used:** minikube (v1.39.0, Docker driver, Kubernetes v1.37.0 — free local cluster, zero AWS EKS charges)
- **Container Image Built:** `ccd-k8s-app:v1` (loaded into minikube via `minikube image load ccd-k8s-app:v1`)
- **Pods Running (`kubectl get pods`):**
  ```text
  ccd-cloud-deployment-5975cfbd55-cbxks   1/1     Running   0   21s   10.244.0.3   minikube
  ccd-cloud-deployment-5975cfbd55-fr66l   1/1     Running   0   21s   10.244.0.5   minikube
  ccd-cloud-deployment-5975cfbd55-j5wnm   1/1     Running   0   21s   10.244.0.4   minikube
  ```
- **Self-Healing Verified (`kubectl delete pod`):** Yes — deleted `ccd-cloud-deployment-5975cfbd55-cbxks`; Kubernetes immediately recreated replacement pod `ccd-cloud-deployment-5975cfbd55-gwt6q` (`1/1 Running`, IP `10.244.0.6`), restoring 3/3 Running pods (`fr66l`, `gwt6q`, `j5wnm`).
- **Cleanup Confirmed (`minikube stop` / `eksctl delete cluster`):** Yes (`minikube stop` -> `1 node stopped`; no AWS EKS cluster created).

## Reflection & Observations
1. **Single Docker Container (`docker run`) vs. Kubernetes `Deployment` (`replicas: 3`):** `docker run` starts a single isolated container process on one host with no built-in load balancing or cross-node rescheduling; if the container exits or crashes, traffic fails until restarted manually. A Kubernetes `Deployment` with `replicas: 3` declaratively enforces desired state via a ReplicaSet controller—continuously maintaining 3 healthy pods, rolling out updates with zero downtime, and pairing with a `Service` (`ccd-cloud-service`) to distribute incoming port `80` traffic across healthy pod endpoints on port `8000`.
2. **Why `livenessProbe` and `readinessProbe` Target `/health` on Port `8000`:** `readinessProbe` (`GET /health:8000`) tells the Kubernetes `Service` when a pod's FastAPI/Uvicorn server is actually ready to accept traffic (preventing requests from hitting starting or overloaded pods). `livenessProbe` (`GET /health:8000`) detects wedged or deadlocked containers and triggers kubelet to restart the container automatically.
3. **Pod Hostname Behavior on `/` & Pod Deletion:** Before deleting a pod, `GET /health` and `GET /` returned `"pod": "ccd-cloud-deployment-5975cfbd55-cbxks"` (`Served by Pod Hostname: ccd-cloud-deployment-5975cfbd55-cbxks`). Deleting `cbxks` terminated that pod immediately while the ReplicaSet launched replacement pod `ccd-cloud-deployment-5975cfbd55-gwt6q` with a fresh hostname and pod IP (`10.244.0.6`), keeping the Service backed by 3 healthy replicas.
4. **Local `minikube` vs. Managed AWS EKS (CaaS):** `minikube` runs a single-node Kubernetes control plane locally inside Docker for `$0`, making it ideal for development, manifest validation, and learning. AWS EKS runs a highly available, multi-AZ managed control plane integrated with IAM, VPC networking, ALB/NLB LoadBalancers, and Auto Scaling worker nodes for production workloads, but costs ~$0.10/hour for the control plane (not Free Tier) plus EC2/Fargate node charges.
5. **Cleanup Verification:** Ran `minikube stop` (`1 node stopped`) after capturing all verification outputs, and verified zero AWS EKS clusters exist in `ap-southeast-2`, ensuring no ongoing Kubernetes charges.
