# Day 5 — ClaimDesk: Managed Database, Autoscaling and Network Security

## 1. Objective

The Day 5 task was to set up a managed PostgreSQL database in a new AWS region, connect it to the existing ClaimDesk application, and configure Horizontal Pod Autoscaling (HPA) and Kubernetes NetworkPolicies.

The implementation uses Amazon Aurora PostgreSQL in Hyderabad (`ap-south-2`) and the existing kubeadm cluster. The Ohio infrastructure was left unchanged.

## 2. Infrastructure overview

| Component | Configuration |
|---|---|
| AWS region | `ap-south-2` (Hyderabad) |
| Kubernetes cluster | Existing EC2 master and worker nodes |
| Kubernetes version | `v1.37.4` |
| Operating system | Ubuntu 24.04.5 LTS |
| Instance type | `c7i-flex.large` |
| Container runtime | containerd |
| VPC CIDR | `172.31.0.0/16` |
| Namespace | `claimdesk` |

The existing nodes were reused without resizing or replacing them. Swap was disabled, IP forwarding and bridge networking were enabled, and containerd was active.

```bash
kubeadm version -o short
kubelet --version
kubectl version --client
systemctl is-active containerd
kubectl get nodes -o wide
```

## 3. Managed database provisioning

Amazon Aurora PostgreSQL was selected to keep application data independent of the Kubernetes pod lifecycle.

| Parameter | Value |
|---|---|
| Cluster | `claimdesk-pg-cluster` |
| Engine | Aurora PostgreSQL 17.9 |
| Capacity | Serverless v2, 0.5–4 ACU |
| Writer | `claimdesk-pg-cluster-instance-1` (`ap-south-2c`) |
| Reader | `claimdesk-pg-reader-1` (`ap-south-2a`) |
| Database | `postgres` |
| Port | 5432 |
| Public access | Disabled |
| Storage encryption | `sse-rds` |
| Backup retention | 1 day |

### Database networking

A DB subnet group named `claimdesk-db-subnets` was configured across `ap-south-2a`, `ap-south-2b` and `ap-south-2c`. The dedicated security group `claimdesk-rds-sg` permits PostgreSQL traffic only from the Kubernetes node security group.

The database cluster has separate writer and reader endpoints. ClaimDesk uses the writer endpoint for database operations.

### Verification

```bash
aws rds describe-db-subnet-groups \
  --db-subnet-group-name claimdesk-db-subnets --region ap-south-2

aws rds describe-db-clusters \
  --db-cluster-identifier claimdesk-pg-cluster --region ap-south-2

aws rds describe-db-instances --region ap-south-2 \
  --filters Name=db-cluster-id,Values=claimdesk-pg-cluster
```

The source evidence records the cluster as available, encrypted and private, with writer and reader instances in separate availability zones.

## 4. Database credentials and application integration

The database connection is provided through the `DATABASE_URL` environment variable using the Kubernetes Secret `claimdesk-db-secret`. The connection requires SSL through `sslmode=require`.

The documented deployment procedure retrieves the connection URL from AWS Secrets Manager rather than storing credentials in Git.

```bash
kubectl create namespace claimdesk --dry-run=client -o yaml | kubectl apply -f -

(
  set -euo pipefail
  DATABASE_URL=$(aws secretsmanager get-secret-value \
    --region ap-south-2 --secret-id claimdesk/database \
    --query SecretString --output text | jq -er '.DATABASE_URL')
  printf '%s' "$DATABASE_URL" | \
    kubectl -n claimdesk create secret generic claimdesk-db-secret \
      --from-file=DATABASE_URL=/dev/stdin \
      --dry-run=client -o yaml | kubectl apply -f -
)
```

The Secret can be inspected without decoding its contents:

```bash
kubectl get secret claimdesk-db-secret -n claimdesk
kubectl describe secret claimdesk-db-secret -n claimdesk
```

## 5. Container image publishing

The ClaimDesk image was built and published to Amazon ECR in Hyderabad. The container runs as the non-root user `appuser`.

| Property | Value |
|---|---|
| Repository | `dev/claimdesk` |
| Image tag | `hyderabad-v1` |
| Image size | 64,556,750 bytes |
| Encryption | AES256 |
| Scan on push | Enabled |

```bash
docker build -t claimdesk:hyderabad-v1 ./claims-app

REGISTRY=$(aws sts get-caller-identity --query Account --output text).dkr.ecr.ap-south-2.amazonaws.com
aws ecr get-login-password --region ap-south-2 | \
  docker login --username AWS --password-stdin "$REGISTRY"

docker tag claimdesk:hyderabad-v1 "$REGISTRY/dev/claimdesk:hyderabad-v1"
docker push "$REGISTRY/dev/claimdesk:hyderabad-v1"

aws ecr describe-images --region ap-south-2 \
  --repository-name dev/claimdesk --image-ids imageTag=hyderabad-v1
```

## 6. Kubernetes deployment

The application manifests are maintained in `claims-app/k8s/`.

| Manifest | Purpose |
|---|---|
| `namespace.yaml` | Isolates ClaimDesk resources |
| `configmap.yaml` | Sets `APP_ENV=hyderabad` and disables the crash endpoint |
| `secret-template.yaml` | Credential-free Secret template |
| `deployment.yaml` | Maintains two replicas with resource requests, limits and health probes |
| `service.yaml` | ClusterIP Service mapping port 80 to 8000 |
| `hpa.yaml` | CPU-based autoscaling |
| `network-policy.yaml` | Restricts incoming and outgoing traffic |

The Deployment also uses non-root UID 10001, dropped capabilities, RuntimeDefault seccomp and preferred pod anti-affinity.

```bash
kubectl apply -f claims-app/k8s/namespace.yaml
kubectl apply -f claims-app/k8s/configmap.yaml
# Ensure the database Secret from section 4 exists before deployment.
kubectl apply -f claims-app/k8s/deployment.yaml
kubectl apply -f claims-app/k8s/service.yaml
kubectl rollout status deployment/claimdesk -n claimdesk --timeout=180s
kubectl get all -n claimdesk -o wide
```

ClaimDesk initializes its database during application startup. Successful startup and readiness depend on database connectivity.

## 7. Horizontal Pod Autoscaler (HPA)

HPA adjusts the number of application pods according to CPU utilization. Metrics Server supplies the resource usage information required by the autoscaler.

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.2/components.yaml
kubectl get deployment metrics-server -n kube-system
kubectl top nodes
kubectl top pods -n claimdesk
kubectl apply -f claims-app/k8s/hpa.yaml
```

| Parameter | Configuration |
|---|---|
| HPA name | `claimdesk-hpa` |
| API version | `autoscaling/v2` |
| Minimum replicas | 2 |
| Maximum replicas | 4 |
| CPU utilization target | 70% of requested CPU |
| Scale-down stabilization | 300 seconds |

```bash
kubectl get hpa -n claimdesk
kubectl describe hpa claimdesk-hpa -n claimdesk
kubectl get hpa -n claimdesk -w
```

In a separate terminal:

```bash
kubectl get pods -n claimdesk -w
```

**Expected behavior:** Under sustained CPU load, HPA increases replicas as required, up to four. When demand decreases sufficiently, it returns toward the minimum of two replicas after stabilization. The source does not include captured load-test results confirming this transition.

## 8. Kubernetes NetworkPolicies

A default-deny approach was used to restrict pod communication. Explicit policies define the traffic required for ClaimDesk to function.

| Policy | Purpose |
|---|---|
| `claimdesk-default-deny` | Blocks ingress and egress by default |
| `claimdesk-allow-ingress` | Permits approved clients and node probes on TCP 8000 |
| `claimdesk-allow-egress` | Permits DNS and PostgreSQL traffic within the VPC |
| `claimdesk-client-allow-egress` | Permits approved clients to reach ClaimDesk and CoreDNS |

```bash
kubectl apply -f claims-app/k8s/network-policy.yaml
kubectl get networkpolicy -n claimdesk
kubectl describe networkpolicy -n claimdesk
kubectl get pods -n claimdesk -o wide --show-labels
```

### Expected network access

| Source | Destination | Port | Expected result |
|---|---|---|---|
| Approved client | ClaimDesk | TCP 8000 | Allowed |
| Node probe | ClaimDesk | TCP 8000 | Allowed |
| ClaimDesk | CoreDNS | 53 | Allowed |
| ClaimDesk | Aurora PostgreSQL | TCP 5432 | Allowed |
| Unauthorized pod | Aurora PostgreSQL | TCP 5432 | Denied |
| ClaimDesk | Public internet | TCP 443 | Denied |

Standard NetworkPolicy does not support DNS names as destinations. The PostgreSQL egress rule therefore uses the VPC CIDR `172.31.0.0/16`, while the RDS security group restricts database access.

### Connectivity checks

```bash
kubectl -n claimdesk exec deployment/claimdesk -- python -c \
  'import socket; print(socket.gethostbyname("kubernetes.default"))'

kubectl -n claimdesk exec deployment/claimdesk -- python -c \
  'import os,socket; from urllib.parse import urlparse; socket.create_connection((urlparse(os.environ["DATABASE_URL"]).hostname,5432),timeout=5); print("Connection successful")'

kubectl -n claimdesk exec deployment/claimdesk -- python -c \
  'import socket; socket.create_connection(("1.1.1.1",443),timeout=5)'
```

The first two checks should succeed; the external connection should fail. Policy enforcement requires a compatible CNI implementation. The source does not provide captured allow/deny test outputs or identify the enforcing CNI, so enforcement cannot be independently confirmed from the report.

## 9. Application and data persistence validation

The application can be accessed locally using port forwarding.

```bash
kubectl -n claimdesk port-forward service/claimdesk 8080:80
```

In another terminal:

```bash
curl http://localhost:8080/health
curl -i http://localhost:8080/ready
curl http://localhost:8080/info
curl -X POST http://localhost:8080/claims \
  -H 'Content-Type: application/json' \
  -d '{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":"45000.00","description":"Car damaged in a road accident"}'
curl http://localhost:8080/claims | jq
```

Expected health response:

```json
{"status":"ok"}
```

### Pod recovery and persistence

```bash
kubectl -n claimdesk get pods
kubectl -n claimdesk delete pods -l app=claimdesk
kubectl -n claimdesk rollout status deployment/claimdesk --timeout=180s
kubectl -n claimdesk get pods
```

Restart port forwarding if it disconnects, then query `/claims` again. The expected result is that Kubernetes recreates the pods and previously submitted claims remain available because the data is stored in Aurora rather than inside the containers.

The original report provides these validation procedures and expected results, but not the actual API responses or database row counts.

## 10. Database scalability and availability

| Strategy | Benefit |
|---|---|
| Vertical scaling | Increase database compute capacity |
| Multi-AZ deployment | Improve availability and support failover |
| Read replicas | Distribute read workloads when the application routes reads separately |
| Cross-region replication | Support regional disaster recovery |
| Replica promotion | Restore write availability during a disaster recovery operation |

Cross-region replication and promotion are architecture reference concepts, not completed Day 5 deliverables.

## 11. Results and evidence

The source report records the following checks on 18 December 2026:

- Python compilation: passed.
- Docker image build: passed.
- Local PostgreSQL integration tests: 4 passed.
- Both EC2 nodes running with aligned Kubernetes versions.
- Database subnet group and security group present.
- Aurora cluster available, private and encrypted, with writer and reader instances.
- ECR repository and image tag present.

HPA scaling, NetworkPolicy enforcement and API persistence procedures are documented, but their captured runtime results are not included in the source evidence.

## 12. Conclusion

Day 5 focused on separating application compute from persistent database storage, introducing CPU-based application autoscaling and restricting unnecessary network communication. The managed database and container registry setup are recorded as verified. The Kubernetes configuration and validation procedures provide a basis for confirming application availability, scaling, network isolation and persistence.

No passwords, decoded Secret values or AWS credentials are included in this report.
