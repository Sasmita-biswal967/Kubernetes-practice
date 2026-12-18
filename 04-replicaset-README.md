
# 04 - Kubernetes ReplicaSet (NGINX)

## 1. Introduction

A **ReplicaSet** in Kubernetes is a resource that ensures a specified number of identical Pod replicas are running at any given time.

It continuously monitors the Pods and automatically creates new Pods if existing ones fail or get deleted.

The main purpose of a ReplicaSet is to maintain application availability by ensuring that the desired number of Pod replicas is always maintained.

### Why do we use ReplicaSets?

- To maintain a desired number of Pod replicas.
- To automatically replace failed or deleted Pods.
- To improve application availability.
- To manage multiple instances of the same application.
- To ensure the actual number of Pods matches the desired number.
- To scale applications by increasing or decreasing replicas.

### Key Concepts

| Component | Description |
|---|---|
| ReplicaSet | Maintains the desired number of Pod replicas |
| Pod | Smallest deployable unit in Kubernetes |
| Replicas | Desired number of identical Pods |
| Selector | Identifies Pods managed by ReplicaSet |
| Labels | Key-value pairs used to identify resources |
| Template | Defines the Pod configuration |
| Controller | Continuously monitors and maintains the desired state |

### ReplicaSet Architecture

A ReplicaSet manages multiple Pods and ensures that the required number of replicas are running.

```text
           Kubernetes Cluster
                   |
               ReplicaSet
                   |
             Desired: 2 Pods
                   |
           +-------+-------+
           |               |
         Pod 1           Pod 2
           |               |
        NGINX           NGINX
       Container       Container
```

### How ReplicaSet Works

1. Kubernetes checks the desired number of replicas.
2. ReplicaSet checks the currently running Pods.
3. If fewer Pods are running, new Pods are created.
4. If extra Pods exist, unnecessary Pods are terminated.
5. This process continues to maintain the desired state.

### Real-World Use Cases

1. **High Availability:** Maintain multiple instances of an application.
2. **Fault Recovery:** Automatically replace failed or deleted Pods.
3. **Application Scaling:** Increase or decrease the number of running Pods.
4. **Load Distribution:** Provide multiple Pod instances that can receive traffic through a Kubernetes Service.
5. **Production Workloads:** Maintain a consistent number of application instances.

---

## 2. ReplicaSet Configuration

Create a file named `replicaset.yaml`.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
  namespace: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-replicaset
  template:
    metadata:
      labels:
        app: nginx-replicaset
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
| kind | Defines the resource type as ReplicaSet |
| metadata.name | Name of the ReplicaSet |
| metadata.namespace | Namespace where ReplicaSet is created |
| spec | Defines the desired configuration |
| replicas | Desired number of Pod replicas |
| selector | Identifies Pods managed by ReplicaSet |
| matchLabels | Matches Pods with the specified labels |
| template | Defines the Pod configuration |
| template.metadata.labels | Labels assigned to created Pods |
| containers | Defines containers inside each Pod |
| image | Container image used |
| containerPort | Port exposed by the container |

**Important:** The selector labels must match the Pod template labels.

## 3. Create ReplicaSet

Create the ReplicaSet using the YAML file:

```bash
kubectl apply -f replicaset.yaml
```

## 4. Verify ReplicaSet

```bash
# List all ReplicaSets
kubectl get replicaset -n nginx

# Get specific ReplicaSet
kubectl get rs nginx-replicaset -n nginx

# Describe ReplicaSet
kubectl describe rs nginx-replicaset -n nginx

# Check all Pods
kubectl get pods -n nginx

# View ReplicaSet YAML
kubectl get rs nginx-replicaset -n nginx -o yaml
```

## 5. Check ReplicaSet Details

Check the desired and current replicas:

```bash
kubectl get rs -n nginx
```

Example output:

```text
NAME               DESIRED   CURRENT   READY
nginx-replicaset   2         2         2
```

- DESIRED: Number of Pods expected.
- CURRENT: Number of Pods currently created.
- READY: Number of Pods ready to serve requests.

## 6. Scaling ReplicaSet

Increase the number of replicas to 4:

```bash
kubectl scale rs nginx-replicaset --replicas=4 -n nginx
```

Verify:

```bash
kubectl get rs -n nginx
kubectl get pods -n nginx
```

Decrease replicas to 2:

```bash
kubectl scale rs nginx-replicaset --replicas=2 -n nginx
```

## 7. Test Self-Healing

ReplicaSet automatically creates a replacement Pod when an existing Pod is deleted.

First, list the Pods:

```bash
kubectl get pods -n nginx
```

Delete one Pod:

```bash
kubectl delete pod <pod-name> -n nginx
```

Check the Pods again:

```bash
kubectl get pods -n nginx
```

You will observe that ReplicaSet automatically creates a new Pod to maintain the desired replica count.

## 8. Expose ReplicaSet Using Service

Create a ClusterIP Service:

```bash
kubectl expose rs nginx-replicaset --name=nginx-service --port=80 --target-port=80 --type=ClusterIP -n nginx
```

Check the Service:

```bash
kubectl get services -n nginx
```

Check Service endpoints:

```bash
kubectl get endpoints nginx-service -n nginx
```

## 9. Access NGINX Application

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

## 10. Delete ReplicaSet

Delete the ReplicaSet:

```bash
kubectl delete rs nginx-replicaset -n nginx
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

## 11. Quick Command Reference

| Operation | Command |
|---|---|
| Create ReplicaSet | `kubectl apply -f replicaset.yaml` |
| List ReplicaSets | `kubectl get rs -n nginx` |
| Describe ReplicaSet | `kubectl describe rs nginx-replicaset -n nginx` |
| List Pods | `kubectl get pods -n nginx` |
| Scale ReplicaSet | `kubectl scale rs nginx-replicaset --replicas=4 -n nginx` |
| Check ReplicaSet | `kubectl get rs nginx-replicaset -n nginx` |
| Delete Pod | `kubectl delete pod <pod-name> -n nginx` |
| Delete ReplicaSet | `kubectl delete rs nginx-replicaset -n nginx` |

## 12. Prerequisites

- Kubernetes Cluster
- kubectl CLI
- Previously created `nginx` namespace

Verify namespace:

```bash
kubectl get namespace nginx
```

## 13. Learning Outcomes

- Understanding Kubernetes ReplicaSets.
- Maintaining desired Pod replicas.
- Understanding labels and selectors.
- Scaling applications using ReplicaSets.
- Understanding self-healing mechanisms.
- Exposing applications using Kubernetes Services.
- Managing ReplicaSets using kubectl.

---

**Technologies:** Kubernetes | YAML | kubectl | Docker | NGINX
