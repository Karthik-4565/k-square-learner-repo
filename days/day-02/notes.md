# Day 2 -- AWS ECR and Kubernetes Deployment -- Claims Desk

## 1. Push the Docker image to AWS ECR

Amazon Elastic Container Registry (ECR) is a managed container image registry. The optimized image built on Day 1 is published to ECR so that Kubernetes worker nodes can pull it.

```bash
# Verify AWS authentication
aws sts get-caller-identity

# Create the ECR repository (only once)
aws ecr create-repository --repository-name claimdesk --region us-east-1

# Authenticate Docker with ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 674765541932.dkr.ecr.us-east-1.amazonaws.com

# Tag and push the optimized image
# Use claim-desk:day1 instead if that is the local image name
docker tag claimdesk:day1 674765541932.dkr.ecr.us-east-1.amazonaws.com/claimdesk:day1
docker push 674765541932.dkr.ecr.us-east-1.amazonaws.com/claimdesk:day1

# Verify the uploaded image
aws ecr list-images --repository-name claimdesk --region us-east-1
```

The `day1` tag is retained because we are deploying the optimized image built on Day 1.

## 2. Connect to the EKS cluster

Amazon Elastic Kubernetes Service (EKS) provides a managed Kubernetes control plane. Worker nodes run the application containers.

```bash
aws eks update-kubeconfig --name vilas-cluster --region us-east-1
kubectl get nodes

# Create an isolated namespace for the lab
kubectl create namespace karthik
kubectl config set-context --current --namespace=karthik
```

- **kubectl:** command-line tool used to interact with Kubernetes.
- **Node:** worker machine that runs pods.
- **Pod:** smallest deployable unit in Kubernetes.
- **Namespace:** logically separates Kubernetes resources within a cluster.
- **Deployment:** maintains the desired number of application replicas through a ReplicaSet.
- **Service:** provides a stable network endpoint for a set of pods.

## 3. Configure the ConfigMap and Secret

The `k8s/config.yaml` file contains two Kubernetes resources:

- **ConfigMap (`claimdesk-config`):** stores non-sensitive configuration such as `APP_ENV: dev`.
- **Secret (`claimdesk-secret`):** stores `POSTGRES_PASSWORD` and `DATABASE_URL`.

Replace both `CHANGE_ME` placeholders on EC2 with the same database password. Use a suitable password that does not require URL escaping for this lab.

The database connection URL follows this format:

```text
postgresql://claims:<password>@postgres:5432/claims
```

```bash
kubectl apply -f k8s/config.yaml
kubectl get configmap,secret -n karthik
```

The hostname `postgres` refers to the PostgreSQL Kubernetes Service, not localhost. Inside a container, localhost refers to that container's own network environment (shared by containers in the same pod).

Kubernetes Secrets separate sensitive configuration from application code, but are not inherently encrypted simply because they are Secrets. Production environments require appropriate encryption and access controls.

## 4. Deploy PostgreSQL

The `k8s/postgres.yaml` file defines a Deployment and a Service.

### PostgreSQL Deployment

- Image: `postgres:16-alpine`
- Replicas: `1`
- Database and username: `claims`
- Password: retrieved from `claimdesk-secret` using `secretKeyRef`.
- Container port: `5432`
- Storage: `emptyDir`, mounted at `/var/lib/postgresql/data`.

### PostgreSQL Service

The Service uses the selector `app: postgres` to route traffic to the PostgreSQL pod. It exposes port `5432` inside the cluster using the default `ClusterIP` service type.

```bash
kubectl apply -f k8s/postgres.yaml
kubectl get pods -n karthik
kubectl get svc -n karthik
```

## 5. Deploy the Claims Desk application

Updated `k8s/app.yaml` to use two replicas and the ECR image:

```yaml
replicas: 2
```

```yaml
image: 674765541932.dkr.ecr.us-east-1.amazonaws.com/claimdesk:day1
```

The application retrieves `APP_ENV` from the ConfigMap and `DATABASE_URL` from the Secret. The lab also enables the crash endpoint using `ENABLE_CRASH_ENDPOINT: "true"`; this should not be enabled in production.

The application Service uses the selector `app: claimdesk` and forwards Service port `80` to container port `8000`.

```bash
kubectl apply -f k8s/app.yaml
kubectl get pods -n karthik -o wide
kubectl get svc -n karthik
```

The Dockerfile HEALTHCHECK from Day 1 is not automatically used by Kubernetes. Kubernetes readiness and liveness probes must be configured separately; they were not configured in this lab manifest.

## 6. Deployment issues and troubleshooting

### Pods stuck in Pending state

Both application pods initially remained Pending.

```bash
kubectl describe pod <pod-name> -n karthik
kubectl get nodes
```

The scheduler reported:

```text
0/3 nodes are available: 3 Too many pods
```

The cluster had three `t3.micro` worker nodes, each supporting four allocatable pods in this setup. System pods consumed most of the available pod slots.

An older, unused lab deployment in the default namespace was scaled down to free one slot:

```bash
kubectl scale deployment karthik --replicas=0 -n default
```

### AWS vCPU quota issue

An attempt was made to increase the node group from three to four nodes:

```bash
aws eks update-nodegroup-config --cluster-name vilas-cluster --nodegroup-name vilas-nodegroup --region us-east-1 --scaling-config desiredSize=4
```

The additional EC2 instance could not launch because of `VcpuLimitExceeded` (the regional quota was 8 vCPUs).

A temporary lab workaround discussed was restoring the desired node count to three and reducing metrics-server from two replicas to one:

```bash
aws eks update-nodegroup-config --cluster-name vilas-cluster --nodegroup-name vilas-nodegroup --region us-east-1 --scaling-config desiredSize=3
kubectl scale deployment metrics-server --replicas=1 -n kube-system
```

These workaround commands were suggested, but their execution was not independently confirmed in the recorded output. Both application pods and PostgreSQL subsequently reached Running status. Reducing metrics-server replicas reduces redundancy and should only be done with authorization in a shared lab cluster.

## 7. Access the application using port forwarding

The Claims Desk Service is a ClusterIP Service, so it is not directly exposed to the internet.

```bash
kubectl port-forward svc/claimdesk 8080:80 -n karthik
```

This makes the application accessible at `http://localhost:8080` on EC2. The forwarding session selects an application pod behind the Service and forwards traffic to port `8000`.

Keep this terminal running and open another SSH terminal for API testing.

## 8. Seed the database and verify the API

The `scripts/seed.py` script sends HTTP requests to create sample insurance claims.

The EC2 instance initially lacked `httpx` and the Python virtual environment package. These dependencies were installed separately from the application container.

```bash
apt update
apt install -y python3.12-venv
python3 -m venv .venv
source .venv/bin/activate
pip install httpx

# Insert sample claims
python3 scripts/seed.py http://localhost:8080

# Retrieve claims
curl http://localhost:8080/claims

# Optional: format the JSON response
curl -s http://localhost:8080/claims | python3 -m json.tool
```

The API successfully returned all four sample claims:

| Claim ID | Customer | Claim type | Amount |
|---|---|---|---:|
| 1 | Priya Nair | Motor | 45,000 |
| 2 | Arjun Mehta | Health | 128,500 |
| 3 | Fatima Shaikh | Property | 76,000 |
| 4 | Rahul Verma | Travel | 18,200 |

All four claims had the status `submitted`. This verified both database write and read operations.

Request flow:

```text
Client / seed.py
    -> localhost:8080 (port forwarding)
    -> ClaimDesk application pod:8000
    -> PostgreSQL Service:5432
    -> PostgreSQL pod
```

## 9. Test Kubernetes self-healing

Deleted one application pod to observe whether Kubernetes automatically creates a replacement.

```bash
kubectl get pods -n karthik
kubectl delete pod claimdesk-c596c6f49-86zrl -n karthik
kubectl get pods -n karthik -w
```

| Observation | Result |
|---|---|
| Deleted pod | `claimdesk-c596c6f49-86zrl` |
| Replacement pod | `claimdesk-c596c6f49-xx5c2` |
| Replacement pod age when Running | Approximately 38 seconds |
| Desired replicas | 2 |
| Running replicas after recovery | 2 |

The ReplicaSet automatically created a replacement pod to restore the desired replica count. If the deleted pod was selected by port forwarding, the forwarding command must be restarted.

## 10. PostgreSQL storage and data persistence

PostgreSQL uses an `emptyDir` volume in this lab.

- Data survives a container restart within the same pod.
- Data is lost when the pod is deleted and replaced.
- A PersistentVolumeClaim (PVC) can provide storage that survives pod replacement when the same persistent volume is mounted.

The following experiment demonstrates the limitation. It intentionally deletes sample database records and should only be performed in the lab.

```bash
kubectl get pods -n karthik
kubectl delete pod <postgres-pod-name> -n karthik
kubectl get pods -n karthik -w

# After PostgreSQL recovers, verify the claims
curl http://localhost:8080/claims
```

Expected result: `[]`, assuming the application reconnects and initializes the database schema. The actual result was not recorded, so data loss remains unverified in this session.

Kubernetes self-healing ensures pod recovery, but does not guarantee data recovery.

## 11. GitHub synchronization and secret management

The project is maintained in VS Code, GitHub and EC2.

```text
VS Code -> git push -> GitHub -> git pull -> EC2
```

Keep `k8s/config.yaml` with `CHANGE_ME` placeholders in GitHub and VS Code. Only the EC2 copy contains the actual password. Avoid staging this file on EC2.

```bash
cd ~/fde/claims-app
git status
git add Dockerfile .dockerignore k8s/app.yaml
git diff --cached --name-only
git commit -m "Day 2: Configure ClaimDesk deployment on AWS EKS"
git push origin HEAD
```

Only `k8s/app.yaml` appeared in the staged changes during the lab. GitHub HTTPS authentication requires a suitable personal access token rather than an account password.

On the local laptop, use `git pull` to synchronize the changes. For future changes made in VS Code, push them to GitHub and pull them on EC2.

Do not use `git add .` on EC2 because it may stage the actual password or `.venv/`. Changes to other files can normally be pulled without affecting the locally modified configuration. Incoming changes to the tracked configuration may cause conflicts. A separate ignored local secret file is a safer long-term approach.

Git pull updates source files only; it does not automatically rebuild images or redeploy Kubernetes workloads.

## 12. Result

The optimized Docker image from Day 1 was published to AWS ECR and deployed to Amazon EKS. Two Claims Desk replicas and one PostgreSQL pod reached Running status. Four sample claims were successfully created and retrieved, and Kubernetes automatically replaced a deleted application pod.

The lab demonstrated container registries, Kubernetes deployments, services, configuration management, database connectivity, self-healing and infrastructure capacity limitations. PostgreSQL data loss verification and confirmation of the node-capacity workaround remain unrecorded.
