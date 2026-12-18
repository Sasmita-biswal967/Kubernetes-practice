# 01 - Kubernetes Namespace

## 1. Introduction

A **Namespace** in Kubernetes is a logical mechanism used to organize and isolate resources within a Kubernetes cluster.

It allows multiple teams, projects, or applications to share the same Kubernetes cluster while keeping their resources logically separated.

Namespaces help manage resources such as Pods, Deployments, Services, and ConfigMaps independently.

### Why do we use Namespaces?

- To organize Kubernetes resources.
- To isolate resources between different projects and teams.
- To avoid naming conflicts between resources.
- To manage access permissions using RBAC.
- To apply resource quotas and limits.
- To manage multiple environments such as Development, Testing, and Production.

### Key Concepts

| Component | Description |
|---|---|
| Namespace | Logical separation of Kubernetes resources |
| Cluster | Collection of nodes managed by Kubernetes |
| Pod | Smallest deployable unit in Kubernetes |
| Deployment | Manages and maintains application Pods |
| Service | Exposes applications running inside Pods |
| RBAC | Controls user and service account permissions |
| ResourceQuota | Limits resource consumption within a namespace |

### Namespace Architecture

A Kubernetes cluster can contain multiple namespaces, and each namespace can contain multiple resources.

```text
             Kubernetes Cluster
                     |
        +------------+------------+
        |            |            |
     Namespace    Namespace    Namespace
       nginx        dev          testing
        |            |            |
      Pods         Pods         Pods
        |            |            |
    Services     Services     Services
    Deployments  Deployments  Deployments
```

### Default Kubernetes Namespaces

When a Kubernetes cluster is created, it generally provides the following default namespaces:

| Namespace | Purpose |
|---|---|
| default | Default namespace for resources when none is specified |
| kube-system | Contains Kubernetes system components |
| kube-public | Resources accessible publicly within the cluster |
| kube-node-lease | Contains node lease objects used for heartbeats |

### Real-World Use Cases

1. **Multi-Team Environment:** Different development teams can use separate namespaces within the same cluster.
2. **Environment Separation:** Maintain separate Development, Testing, and Production environments.
3. **Resource Management:** Apply CPU and memory quotas to individual namespaces.
4. **Access Control:** Restrict users to specific namespaces using RBAC.
5. **Application Organization:** Group related Pods, Deployments, and Services together.

---

## 2. Namespace Configuration

Create a file named `namespace.yaml`.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: nginx
```

### YAML Explanation

| Field | Description |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Defines the resource type as Namespace |
| metadata | Contains resource identification details |
| name | Name assigned to the namespace |

## 3. Create Namespace

Create the namespace using the YAML file:

```bash
kubectl apply -f namespace.yaml
```

## 4. Verify Namespace

```bash
# List all namespaces
kubectl get namespaces

# Get specific namespace
kubectl get namespace nginx

# Describe namespace
kubectl describe namespace nginx

# View namespace YAML
kubectl get namespace nginx -o yaml
```

## 5. Switch to Namespace

Set `nginx` as the default namespace for the current kubectl context.

```bash
kubectl config set-context --current --namespace=nginx
```

Verify the current context:

```bash
kubectl config view --minify
```

You can also specify the namespace directly in individual commands:

```bash
kubectl get pods -n nginx
kubectl get all -n nginx
```

## 6. Create NGINX Deployment (Optional)

Create an NGINX Deployment inside the namespace:

```bash
kubectl create deployment nginx --image=nginx --namespace=nginx
```

Check the Deployment and Pods:

```bash
kubectl get deployments -n nginx
kubectl get pods -n nginx
kubectl get all -n nginx
```

## 7. Expose NGINX Using Service

Expose the Deployment using a ClusterIP Service:

```bash
kubectl expose deployment nginx --port=80 --target-port=80 --type=ClusterIP --namespace=nginx
```

Check the Service:

```bash
kubectl get services -n nginx
```

## 8. Delete Resources

Delete the Deployment:

```bash
kubectl delete deployment nginx -n nginx
```

Delete the Service:

```bash
kubectl delete service nginx -n nginx
```

Delete the Namespace:

```bash
kubectl delete namespace nginx
```

**Note:** Deleting a namespace also deletes the namespaced resources inside it.

## 9. Quick Command Reference

| Operation | Command |
|---|---|
| Create Namespace | `kubectl apply -f namespace.yaml` |
| List Namespaces | `kubectl get ns` |
| Describe Namespace | `kubectl describe ns nginx` |
| Get Pods | `kubectl get pods -n nginx` |
| Get Deployments | `kubectl get deployments -n nginx` |
| Get Services | `kubectl get svc -n nginx` |
| Get All Resources | `kubectl get all -n nginx` |
| Switch Namespace | `kubectl config set-context --current --namespace=nginx` |
| Delete Namespace | `kubectl delete ns nginx` |

## 10. Prerequisites

- Kubernetes Cluster
- kubectl CLI
- Minikube / Docker Desktop / Cloud Kubernetes Cluster

Check cluster connectivity:

```bash
kubectl cluster-info
kubectl get nodes
```

## 11. Learning Outcomes

- Understanding Kubernetes Namespaces.
- Creating namespaces using YAML manifests.
- Organizing and isolating Kubernetes resources.
- Managing resources using kubectl.
- Deploying applications inside namespaces.
- Understanding namespace-based resource management.

---

**Technologies:** Kubernetes | YAML | kubectl | NGINX

**Technology:** Kubernetes | YAML | kubectl | NGINX
