# 02 - Kubernetes Pods (NGINX)

## 1. Introduction

A **Pod** is the smallest deployable unit in Kubernetes. It represents one or more containers that run together and share resources such as network and storage.

In Kubernetes, containers are not deployed directly. Instead, they are placed inside Pods, which are managed by the Kubernetes control plane.

### Why do we use Pods?

- To run containerized applications in Kubernetes.
- To manage one or more containers as a single unit.
- To share networking and storage between containers.
- To provide isolation between application instances.
- To enable Kubernetes to monitor and manage application workloads.

### Key Concepts

| Component | Description |
|---|---|
| Pod | Smallest deployable unit in Kubernetes |
| Container | Runs the application inside a Pod |
| Node | Machine where Pods are scheduled |
| Namespace | Logical separation of Kubernetes resources |
| kubelet | Agent responsible for managing Pods on a node |
| Container Image | Blueprint used to create a container |

### Pod Architecture

A Kubernetes Pod can contain one or multiple containers.

```text
       Kubernetes Cluster
               |
             Node
               |
             Pod
               |
       +---------------+
       |      Pod      |
       |               |
       |  +---------+  |
       |  | NGINX   |  |
       |  |Container|  |
       |  +---------+  |
       |               |
       | Shared Network|
       +---------------+
```

### Real-World Use Cases

1. **Web Applications:** Running NGINX, Apache, or other web servers.
2. **Microservices:** Running individual application components.
3. **Sidecar Pattern:** Running helper containers alongside the main application.
4. **Logging:** Running log collection agents alongside application containers.
5. **Monitoring:** Running monitoring agents to collect application metrics.

---

## 2. Pod Configuration

Create a file named `pod.yaml`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: nginx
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
| kind | Defines the resource type as Pod |
| metadata.name | Name of the Pod |
| metadata.namespace | Namespace where Pod will be created |
| spec | Defines the desired Pod configuration |
| containers | List of containers inside the Pod |
| name | Container name |
| image | Docker image used |
| containerPort | Port exposed by the container |

## 3. Create Pod

```bash
kubectl apply -f pod.yaml
```

## 4. Verify Pod

```bash
# List all pods
kubectl get pods -n nginx

# Get detailed information
kubectl describe pod nginx-pod -n nginx

# Check pod status with more details
kubectl get pods -n nginx -o wide

# View pod YAML
kubectl get pod nginx-pod -n nginx -o yaml
```

## 5. Check Pod Logs

```bash
kubectl logs nginx-pod -n nginx
```

Follow logs continuously:

```bash
kubectl logs -f nginx-pod -n nginx
```

## 6. Execute Commands Inside Pod

Open an interactive shell:

```bash
kubectl exec -it nginx-pod -n nginx -- /bin/bash
```

Check NGINX version:

```bash
nginx -v
```

Exit the container:

```bash
exit
```

## 7. Access NGINX Application

Forward local port 8080 to container port 80:

```bash
kubectl port-forward pod/nginx-pod 8080:80 -n nginx
```

Open in your browser:

```text
http://localhost:8080
```

You should see the NGINX welcome page.

Press `Ctrl + C` to stop port forwarding.

## 8. Delete Pod

```bash
kubectl delete pod nginx-pod -n nginx
```

Verify deletion:

```bash
kubectl get pods -n nginx
```

## 9. Quick Command Reference

| Operation | Command |
|---|---|
| Create Pod | `kubectl apply -f pod.yaml` |
| List Pods | `kubectl get pods -n nginx` |
| Describe Pod | `kubectl describe pod nginx-pod -n nginx` |
| View Logs | `kubectl logs nginx-pod -n nginx` |
| Execute Shell | `kubectl exec -it nginx-pod -n nginx -- /bin/bash` |
| Port Forward | `kubectl port-forward pod/nginx-pod 8080:80 -n nginx` |
| Delete Pod | `kubectl delete pod nginx-pod -n nginx` |

## 10. Prerequisites

- Kubernetes Cluster
- kubectl CLI
- Previously created `nginx` namespace

Verify namespace:

```bash
kubectl get namespace nginx
```

## 11. Learning Outcomes

- Understanding Kubernetes Pods.
- Deploying containers using YAML manifests.
- Managing Pods using kubectl.
- Inspecting container logs.
- Executing commands inside containers.
- Accessing applications using port forwarding.

---

**Technologies:** Kubernetes | YAML | Docker | NGINX

**Technologies:** Kubernetes | YAML | Docker | NGINX
