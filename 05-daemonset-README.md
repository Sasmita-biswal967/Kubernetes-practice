
# 05 - Kubernetes DaemonSet (NGINX)

## 1. Introduction

A **DaemonSet** in Kubernetes is a workload resource that ensures a copy of a specific Pod runs on every eligible Node in a Kubernetes cluster.

Whenever a new eligible Node is added to the cluster, the DaemonSet automatically creates a Pod on that Node. Similarly, when a Node is removed, the corresponding Pod is removed.

Unlike Deployments and ReplicaSets, where we specify the desired number of replicas, DaemonSets manage Pods based on the number of eligible Nodes.

### Why do we use DaemonSets?

- To run one Pod on every eligible Node.
- To deploy monitoring agents across cluster nodes.
- To collect logs from all worker nodes.
- To manage networking components.
- To deploy node-level security and system agents.
- To automatically create Pods when new Nodes join the cluster.

### Key Concepts

| Component | Description |
|---|---|
| DaemonSet | Ensures a Pod runs on every eligible Node |
| Node | Physical or virtual machine in a Kubernetes cluster |
| Pod | Smallest deployable unit in Kubernetes |
| Selector | Identifies Pods managed by the DaemonSet |
| Labels | Key-value pairs used to identify resources |
| Template | Defines the Pod configuration |
| Tolerations | Allow Pods to run on Nodes with matching taints |
| Node Affinity | Controls which Nodes can run Pods |

### DaemonSet Architecture

A DaemonSet creates one Pod on each eligible Node in the cluster.

```text
             Kubernetes Cluster
                     |
                 DaemonSet
                     |
          +----------+----------+
          |          |          |
        Node 1     Node 2     Node 3
          |          |          |
        Pod 1      Pod 2      Pod 3
          |          |          |
        NGINX      NGINX      NGINX
      Container  Container  Container
```

### How DaemonSet Works

1. Kubernetes creates a DaemonSet.
2. The DaemonSet identifies eligible Nodes.
3. It creates one Pod on each eligible Node.
4. When a new eligible Node joins, a new Pod is automatically created.
5. When an eligible Node is removed, its associated Pod is removed.

### Real-World Use Cases

1. **Monitoring:** Running Prometheus Node Exporter on every Node.
2. **Logging:** Deploying Fluentd or Fluent Bit to collect logs from all Nodes.
3. **Networking:** Running networking components such as CNI agents.
4. **Security:** Deploying security monitoring agents across Nodes.
5. **Storage:** Running node-level storage management agents.

---

## 2. DaemonSet Configuration

Create a file named `daemonset.yaml`.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nginx-daemonset
  namespace: nginx
spec:
  selector:
    matchLabels:
      app: nginx-daemonset
  template:
    metadata:
      labels:
        app: nginx-daemonset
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
| kind | Defines the resource type as DaemonSet |
| metadata.name | Name of the DaemonSet |
| metadata.namespace | Namespace where DaemonSet is created |
| spec | Defines the desired configuration |
| selector | Identifies Pods managed by DaemonSet |
| matchLabels | Matches Pods with specified labels |
| template | Defines the Pod configuration |
| template.metadata.labels | Labels assigned to created Pods |
| containers | Defines containers inside each Pod |
| image | Container image used |
| containerPort | Port exposed by the container |

**Important:** The selector labels must match the Pod template labels.

## 3. Create DaemonSet

Create the DaemonSet using the YAML file:

```bash
kubectl apply -f daemonset.yaml
```

## 4. Verify DaemonSet

```bash
# List all DaemonSets
kubectl get daemonsets -n nginx

# Get specific DaemonSet
kubectl get ds nginx-daemonset -n nginx

# Describe DaemonSet
kubectl describe ds nginx-daemonset -n nginx

# Check Pods
kubectl get pods -n nginx -o wide

# View DaemonSet YAML
kubectl get ds nginx-daemonset -n nginx -o yaml
```

## 5. Check DaemonSet Status

```bash
kubectl get ds -n nginx
```

Example output:

```text
NAME             DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE
nginx-daemonset  3         3         3       3            3
```

Explanation:

- DESIRED: Number of eligible Nodes where Pods should run.
- CURRENT: Number of Pods currently created.
- READY: Number of Pods ready to serve requests.
- UP-TO-DATE: Number of Pods updated to the latest configuration.
- AVAILABLE: Number of Pods available.

**Note:** The example assumes three eligible Nodes. Actual values depend on your cluster.

## 6. Check Pod Distribution Across Nodes

```bash
kubectl get pods -n nginx -o wide
```

This command displays the Node on which each Pod is running.

## 7. Update DaemonSet Image

Update the NGINX image:

```bash
kubectl set image daemonset/nginx-daemonset nginx=nginx:1.27 -n nginx
```

Check rollout status:

```bash
kubectl rollout status daemonset/nginx-daemonset -n nginx
```

## 8. Check Rollout History

```bash
kubectl rollout history daemonset/nginx-daemonset -n nginx
```

Rollback to the previous version:

```bash
kubectl rollout undo daemonset/nginx-daemonset -n nginx
```

Verify:

```bash
kubectl rollout status daemonset/nginx-daemonset -n nginx
```

## 9. Expose DaemonSet Using Service (Optional)

Create a ClusterIP Service:

```bash
kubectl expose daemonset nginx-daemonset --name=nginx-service --port=80 --target-port=80 --type=ClusterIP -n nginx
```

Check Service:

```bash
kubectl get services -n nginx
```

Check endpoints:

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

## 11. Delete DaemonSet

Delete the DaemonSet:

```bash
kubectl delete daemonset nginx-daemonset -n nginx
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
| Create DaemonSet | `kubectl apply -f daemonset.yaml` |
| List DaemonSets | `kubectl get ds -n nginx` |
| Describe DaemonSet | `kubectl describe ds nginx-daemonset -n nginx` |
| List Pods | `kubectl get pods -n nginx -o wide` |
| Update Image | `kubectl set image daemonset/nginx-daemonset nginx=nginx:1.27 -n nginx` |
| Check Rollout | `kubectl rollout status daemonset/nginx-daemonset -n nginx` |
| Rollout History | `kubectl rollout history daemonset/nginx-daemonset -n nginx` |
| Rollback | `kubectl rollout undo daemonset/nginx-daemonset -n nginx` |
| Delete DaemonSet | `kubectl delete ds nginx-daemonset -n nginx` |

## 13. Prerequisites

- Kubernetes Cluster
- kubectl CLI
- Previously created `nginx` namespace

Verify namespace:

```bash
kubectl get namespace nginx
```

## 14. Learning Outcomes

- Understanding Kubernetes DaemonSets.
- Deploying Pods across eligible Nodes.
- Understanding Node-based Pod scheduling.
- Managing DaemonSets using kubectl.
- Performing DaemonSet updates and rollbacks.
- Understanding real-world monitoring and logging agents.

---

**Technologies:** Kubernetes | YAML | kubectl | Docker | NGINX
