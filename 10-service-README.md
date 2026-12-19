# Kubernetes Service (ClusterIP)

## 1. Introduction

A **Kubernetes Service** is an abstraction that provides a stable network endpoint to access a group of Pods.

Pods are temporary resources. Their IP addresses can change when they are recreated. A Service provides a stable IP address and DNS name to communicate with selected Pods.

In this practical, we create a **ClusterIP Service** to expose NGINX Pods inside the Kubernetes cluster.

---

## 2. Why Use Kubernetes Services?

- Provides stable networking for Pods.
- Enables communication between different application components.
- Distributes traffic across selected Pods.
- Provides service discovery through DNS.
- Hides individual Pod IP addresses from clients.

---

## 3. Types of Kubernetes Services

| Service Type | Description |
|---|---|
| ClusterIP | Exposes the application internally within the cluster. |
| NodePort | Exposes the application through a port on each Node. |
| LoadBalancer | Exposes the application through an external load balancer, when supported. |
| ExternalName | Maps a Service to an external DNS name. |

---

## 4. ClusterIP Architecture

```text
             Kubernetes Cluster
                     |
                     v
                Client Pod
                     |
                     v
              nginx-service
                ClusterIP
                     |
              Service Selector
                app: nginx
                     |
               +-----+-----+
               |           |
               v           v
            Pod 1        Pod 2
           NGINX         NGINX
           Port 80       Port 80
```

The Service forwards traffic to ready Pods matching its selector.

---

## 5. Service YAML Configuration

Create a file named `service.yaml`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: nginx
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

---

## 6. Explanation of YAML Fields

| Field | Explanation |
|---|---|
| apiVersion | Specifies the Kubernetes API version. |
| kind | Defines the resource as Service. |
| metadata.name | Name of the Service. |
| metadata.namespace | Namespace where the Service is created. |
| spec | Defines the Service configuration. |
| selector | Selects Pods based on their labels. |
| app: nginx | Selects Pods having the label `app: nginx`. |
| ports | Defines the network ports. |
| protocol | Communication protocol, TCP in this example. |
| port | Port exposed by the Service. |
| targetPort | Port on the selected Pods where traffic is forwarded. |
| type | Defines the Service type as ClusterIP. |

---

## 7. Understanding Port and TargetPort

```yaml
ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

| Field | Meaning |
|---|---|
| port: 80 | Port exposed by the Service. |
| targetPort: 80 | Port on the application container. |
| protocol: TCP | Protocol used for communication. |

**Example:** A client sends a request to the Service on port 80. Kubernetes forwards the request to port 80 of one of the selected ready Pods.

---

## 8. Important: Service Selector and Pod Labels

The Service uses:

```yaml
selector:
  app: nginx
```

Therefore, the target Pods must have this matching label:

```yaml
metadata:
  labels:
    app: nginx
```

For example, your NGINX Deployment should contain:

```yaml
spec:
  template:
    metadata:
      labels:
        app: nginx
```

If the labels do not match, the Service will not discover the intended Pods.

---

## 9. Create and Deploy the Service

First, check the namespace:

```bash
kubectl get namespace nginx
```

Check existing Pods:

```bash
kubectl get pods -n nginx --show-labels
```

Apply the Service:

```bash
kubectl apply -f service.yaml
```

---

## 10. Verify the Service

List Services:

```bash
kubectl get services -n nginx
```

Short command:

```bash
kubectl get svc -n nginx
```

Describe the Service:

```bash
kubectl describe service nginx-service -n nginx
```

View Service details in YAML:

```bash
kubectl get service nginx-service -n nginx -o yaml
```

Check the Service IP:

```bash
kubectl get svc nginx-service -n nginx
```

---

## 11. Check Service Endpoints

Endpoints represent the Pod IP addresses and ports selected by the Service.

Check EndpointSlices:

```bash
kubectl get endpointslices -n nginx
```

Check the traditional Endpoints resource:

```bash
kubectl get endpoints nginx-service -n nginx
```

If no endpoints are available, verify:

- The Pods have the label `app: nginx`.
- The Pods are running and ready.
- The Service and Pods are in the same namespace.

---

## 12. Access NGINX Using Port Forwarding

ClusterIP Services are accessible internally within the Kubernetes cluster by default.

To access the Service from your local machine, use:

```bash
kubectl port-forward service/nginx-service 8080:80 -n nginx
```

Open a browser:

```text
http://localhost:8080
```

You should see the default NGINX welcome page if a ready NGINX Pod is selected.

Alternatively, test using:

```bash
curl http://localhost:8080
```

Keep the port-forwarding terminal running while testing.

---

## 13. Service DNS

Kubernetes provides DNS-based service discovery.

The Service can be accessed inside the cluster using:

```text
nginx-service
```

Fully qualified DNS name:

```text
nginx-service.nginx.svc.cluster.local
```

Format:

```text
<service-name>.<namespace>.svc.cluster.local
```

---

## 14. Important Service Operations

View all Services:

```bash
kubectl get svc -A
```

Describe Service:

```bash
kubectl describe svc nginx-service -n nginx
```

View Service Endpoints:

```bash
kubectl get endpoints nginx-service -n nginx
```

View Pods and their labels:

```bash
kubectl get pods -n nginx --show-labels
```

Delete the Service:

```bash
kubectl delete svc nginx-service -n nginx
```

---

## 15. Service vs Pod

| Feature | Pod | Service |
|---|---|---|
| Purpose | Runs application containers. | Provides network access to Pods. |
| IP address | Pod IP can change. | Provides a stable Service IP. |
| Lifecycle | Temporary. | Independent of individual Pod lifecycle. |
| Networking | Runs the application. | Routes traffic to selected Pods. |

---

## 16. Cleanup

Delete the Service:

```bash
kubectl delete -f service.yaml
```

Verify deletion:

```bash
kubectl get svc -n nginx
```

---

## 17. Quick Command Reference

| Command | Purpose |
|---|---|
| `kubectl apply -f service.yaml` | Create Service |
| `kubectl get svc -n nginx` | List Services |
| `kubectl describe svc nginx-service -n nginx` | Inspect Service |
| `kubectl get pods -n nginx --show-labels` | View Pod labels |
| `kubectl get endpoints nginx-service -n nginx` | View Service endpoints |
| `kubectl get endpointslices -n nginx` | View EndpointSlices |
| `kubectl port-forward service/nginx-service 8080:80 -n nginx` | Access Service locally |
| `kubectl delete svc nginx-service -n nginx` | Delete Service |

---

## 18. Learning Outcomes

After completing this practical, you will understand:

- What Kubernetes Services are.
- Why Services are required for Pod networking.
- How ClusterIP Services work.
- The difference between port and targetPort.
- How Service selectors identify Pods.
- How Kubernetes service discovery works.
- How to access an application using port forwarding.
- How to inspect Service endpoints.

---

## 19. Interview Questions

**Q1. What is a Kubernetes Service?**

A Service provides a stable network endpoint to communicate with a group of Pods.

**Q2. What is ClusterIP?**

ClusterIP is the default Service type. It exposes an application using an internal IP address accessible within the cluster.

**Q3. What is the difference between port and targetPort?**

`port` is the port exposed by the Service, whereas `targetPort` is the port on the selected Pod where traffic is forwarded.

**Q4. Why do we use selectors in Services?**

Selectors identify Pods using labels so that the Service can route traffic to the matching Pods.

**Q5. What happens if a Pod is deleted?**

If a replacement Pod is created with matching labels and becomes ready, the Service can route traffic to it without requiring clients to know its new IP address.

**Q6. What is the difference between ClusterIP and NodePort?**

ClusterIP exposes an application internally within the cluster, whereas NodePort makes it accessible through a port on the cluster nodes.
