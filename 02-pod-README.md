
# 02 - Kubernetes Pod (NGINX)

This project demonstrates how to create, deploy, inspect, and delete a Kubernetes Pod using a YAML manifest.

## 1. Pod Configuration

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

**Explanation:**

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

## 2. Create Pod

```bash
kubectl apply -f pod.yaml
```

## 3. Verify Pod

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

## 4. Check Pod Logs

```bash
kubectl logs nginx-pod -n nginx
```

Follow logs continuously:

```bash
kubectl logs -f nginx-pod -n nginx
```

## 5. Execute Commands Inside Pod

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

## 6. Access NGINX Application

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

## 7. Delete Pod

```bash
kubectl delete pod nginx-pod -n nginx
```

Verify deletion:

```bash
kubectl get pods -n nginx
```

## 8. Quick Command Reference

| Operation | Command |
|---|---|
| Create Pod | `kubectl apply -f pod.yaml` |
| List Pods | `kubectl get pods -n nginx` |
| Describe Pod | `kubectl describe pod nginx-pod -n nginx` |
| View Logs | `kubectl logs nginx-pod -n nginx` |
| Execute Shell | `kubectl exec -it nginx-pod -n nginx -- /bin/bash` |
| Port Forward | `kubectl port-forward pod/nginx-pod 8080:80 -n nginx` |
| Delete Pod | `kubectl delete pod nginx-pod -n nginx` |

## 9. Prerequisites

- Kubernetes Cluster
- kubectl CLI
- Previously created `nginx` namespace

Verify namespace:

```bash
kubectl get namespace nginx
```

## Learning Outcomes

- Understanding Kubernetes Pods.
- Deploying containers using YAML manifests.
- Managing Pods using kubectl.
- Inspecting container logs.
- Executing commands inside containers.
- Accessing applications using port forwarding.

**Technologies:** Kubernetes | YAML | Docker | NGINX
