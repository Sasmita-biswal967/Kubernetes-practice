
# 03 - Kubernetes Deployment (NGINX)

## 1. Introduction

A **Deployment** in Kubernetes is a resource used to manage and maintain a set of identical Pods.

It provides declarative updates for Pods and ReplicaSets, ensuring that the desired number of application replicas are running at all times.

Instead of manually creating and managing multiple Pods, Kubernetes Deployments automate the process.

### Why do we use Deployments?

- To manage multiple replicas of an application.
- To maintain the desired number of running Pods.
- To automatically recreate Pods if they fail.
- To perform rolling updates without downtime in supported configurations.
- To support application rollback to previous versions.
- To scale applications based on workload requirements.

### Key Concepts

| Component | Description |
|---|---|
| Deployment | Manages application updates and replicas |
| ReplicaSet | Ensures the desired number of Pods are running |
| Pod | Smallest deployable unit in Kubernetes |
| Replicas | Number of identical Pod instances |
| Selector | Identifies Pods managed by a Deployment |
| Template | Defines the Pod configuration |
| Rolling Update | Gradually replaces old Pods with new Pods |
| Rollback | Reverts a Deployment to a previous revision |

### Deployment Architecture

A Deployment manages ReplicaSets, and ReplicaSets manage Pods.

```text
          Kubernetes Cluster
                  |
             Deployment
                  |
             ReplicaSet
                  |
          +-------+-------+
          |       |       |
        Pod 1   Pod 2   Pod 3
          |       |       |
        NGINX   NGINX   NGINX
       Container Container Container
```

### Real-World Use Cases

1. **Web Applications:** Run multiple instances of websites using NGINX or Apache.
2. **High Availability:** Maintain multiple replicas to reduce service disruption.
3. **Load Distribution:** Run multiple application Pods behind a Kubernetes Service.
4. **Rolling Updates:** Deploy new application versions gradually.
5. **Auto Recovery:** Replace failed Pods to maintain the desired replica count.
6. **Scaling:** Increase or decrease application replicas based on demand.

---

## 2. Deployment Configuration

Create a file named `deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

### YAML Explanation

| Field | Description |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Defines the resource type as Deployment |
| metadata.name | Name of the Deployment |
| metadata.namespace | Namespace where Deployment will be created |
| spec.replicas | Desired number of Pod replicas |
| selector | Identifies the Pods managed by the Deployment |
| matchLabels | Matches Pods having the specified labels |
| template | Defines the Pod configuration |
| template.metadata.labels | Labels assigned to created Pods |
| containers | Defines containers inside each Pod |
| image | Container image used |
| containerPort | Port exposed by the container |

**Important:** The selector labels must match the Pod template labels.

## 3. Create Deployment

Create the Deployment using the YAML file:

```bash
kubectl apply -f deployment.yaml
```

## 4. Verify Deployment

```bash
# List all deployments
kubectl get deployments -n nginx

# Get detailed deployment information
kubectl describe deployment nginx-deployment -n nginx

# Check all pods
kubectl get pods -n nginx

# Check ReplicaSets
kubectl get replicasets -n nginx

# View deployment YAML
kubectl get deployment nginx-deployment -n nginx -o yaml
```

## 5. Scaling Deployment

Increase the number of replicas to 4:

```bash
kubectl scale deployment nginx-deployment --replicas=4 -n nginx
```

Verify the updated replicas:

```bash
kubectl get deployment nginx-deployment -n nginx
kubectl get pods -n nginx
```

Decrease replicas to 2:

```bash
kubectl scale deployment nginx-deployment --replicas=2 -n nginx
```

## 6. Update Deployment Image

Update the NGINX image:

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.27 -n nginx
```

Check rollout status:

```bash
kubectl rollout status deployment/nginx-deployment -n nginx
```

## 7. Deployment Rollout History

Check the deployment history:

```bash
kubectl rollout history deployment/nginx-deployment -n nginx
```

View a specific revision:

```bash
kubectl rollout history deployment/nginx-deployment --revision=1 -n nginx
```

## 8. Rollback Deployment

Undo the most recent deployment update:

```bash
kubectl rollout undo deployment/nginx-deployment -n nginx
```

Verify rollback:

```bash
kubectl rollout status deployment/nginx-deployment -n nginx
```

## 9. Expose Deployment Using Service

Create a ClusterIP Service:

```bash
kubectl expose deployment nginx-deployment --name=nginx-service --port=80 --target-port=80 --type=ClusterIP -n nginx
```

Check the Service:

```bash
kubectl get services -n nginx
```

Check Service endpoints:

```bash
kubectl get endpoints nginx-service -n nginx
```

## 10. Access NGINX Application

Forward local port 8080 to Service port 80:

```bash
kubectl port-forward service/nginx-service 8080:80 -n nginx
```

Open in your browser:

```text
http://localhost:8080
```

You should see the NGINX welcome page.

Press `Ctrl + C` to stop port forwarding.

## 11. Delete Deployment

Delete the Deployment:

```bash
kubectl delete deployment nginx-deployment -n nginx
```

Delete the Service:

```bash
kubectl delete service nginx-service -n nginx
```

Verify deletion:

```bash
kubectl get all -n nginx
```

---

## 12. Quick Command Reference

| Operation | Command |
|---|---|
| Create Deployment | `kubectl apply -f deployment.yaml` |
| List Deployments | `kubectl get deployments -n nginx` |
| Describe Deployment | `kubectl describe deployment nginx-deployment -n nginx` |
| List Pods | `kubectl get pods -n nginx` |
| List ReplicaSets | `kubectl get rs -n nginx` |
| Scale Deployment | `kubectl scale deployment nginx-deployment --replicas=4 -n nginx` |
| Update Image | `kubectl set image deployment/nginx-deployment nginx=nginx:1.27 -n nginx` |
| Check Rollout | `kubectl rollout status deployment/nginx-deployment -n nginx` |
| Rollback | `kubectl rollout undo deployment/nginx-deployment -n nginx` |
| Delete Deployment | `kubectl delete deployment nginx-deployment -n nginx` |

## 13. Prerequisites

- Kubernetes Cluster
- kubectl CLI
- Previously created `nginx` namespace

Verify namespace:

```bash
kubectl get namespace nginx
```

## 14. Learning Outcomes

- Understanding Kubernetes Deployments.
- Managing multiple Pod replicas.
- Understanding ReplicaSets and Pod templates.
- Scaling applications.
- Performing rolling updates.
- Managing deployment revisions and rollbacks.
- Exposing Deployments using Kubernetes Services.

---

**Technologies:** Kubernetes | YAML | kubectl | Docker | NGINX
