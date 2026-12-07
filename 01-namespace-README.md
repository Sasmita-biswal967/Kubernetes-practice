
# Kubernetes Namespace - NGINX

This project demonstrates how to create and manage a Kubernetes Namespace using YAML and kubectl commands.

## 1. Namespace Configuration

Create a file named `namespace.yaml`.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: nginx
```

## 2. Create Namespace

```bash
kubectl apply -f namespace.yaml
```

## 3. Verify Namespace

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

## 4. Switch to Namespace

Set nginx as the default namespace for the current context.

```bash
kubectl config set-context --current --namespace=nginx
```

Verify:

```bash
kubectl config view --minify
```

## 5. Create NGINX Deployment

Create an NGINX Deployment inside the namespace.

```bash
kubectl create deployment nginx --image=nginx -n nginx
```

Check deployment:

```bash
kubectl get deployments -n nginx
kubectl get pods -n nginx
```

## 6. Expose NGINX Using Service

```bash
kubectl expose deployment nginx --port=80 --target-port=80 --type=ClusterIP -n nginx
```

Check service:

```bash
kubectl get services -n nginx
```

## 7. Check All Resources

```bash
kubectl get all -n nginx
```

## 8. Delete Resources

Delete Deployment:

```bash
kubectl delete deployment nginx -n nginx
```

Delete Service:

```bash
kubectl delete service nginx -n nginx
```

Delete Namespace:

```bash
kubectl delete namespace nginx
```

**Note:** Deleting a namespace also deletes all resources inside it.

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

---

## Learning Outcomes

- Understanding Kubernetes Namespaces.
- Creating namespaces using YAML manifests.
- Managing Kubernetes resources using kubectl.
- Deploying NGINX inside a namespace.
- Exposing applications using Kubernetes Services.
- Deleting Kubernetes resources.

**Technology:** Kubernetes | YAML | kubectl | NGINX
