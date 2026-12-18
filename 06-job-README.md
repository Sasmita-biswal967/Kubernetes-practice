# Kubernetes Job

## 1. Introduction

A **Kubernetes Job** is a controller that creates one or more Pods and ensures that a specified task completes successfully.

Unlike Deployments, which manage continuously running applications, Jobs are designed for **short-lived tasks that run until completion**.

Examples:
- Database migrations
- Data processing
- Backup operations
- Report generation
- One-time scripts

---

## 2. Why Use Kubernetes Jobs?

- Executes tasks until successful completion.
- Automatically retries failed Pods.
- Supports parallel task execution.
- Tracks successful and failed executions.
- Helps automate batch-processing workloads.

---

## 3. Key Concepts

| Concept | Description |
|---|---|
| Job | Manages Pods that perform a finite task. |
| completions | Number of successful completions required. |
| parallelism | Number of Pods allowed to run simultaneously. |
| backoffLimit | Maximum number of retries before the Job is considered failed. |
| restartPolicy | Defines whether a container should restart. For Jobs, use `Never` or `OnFailure`. |
| Pod | Executes the actual task defined in the Job. |

---

## 4. Kubernetes Job Architecture

```text
             Kubernetes Cluster
                     |
                     v
                Job Controller
                     |
                     v
                Kubernetes Job
                     |
              Creates Pod(s)
                     |
                     v
              Container Starts
                     |
                     v
                Executes Task
                     |
              +------+------+
              |             |
           Success         Failure
              |             |
              v             v
        Job Completed    Retry Pod
              |
              v
          Completion
```

---

## 5. Job vs Deployment

| Feature | Job | Deployment |
|---|---|---|
| Purpose | Executes finite tasks | Runs applications continuously |
| Completion | Stops after success | Keeps Pods running |
| Restart behavior | Based on Job retry policy | Maintains desired replicas |
| Use cases | Backups, migrations, scripts | Web applications, APIs |
| Controller | Job Controller | Deployment Controller |

---

## 6. YAML Configuration

Create a file named `job.yaml`.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: nginx-job
  namespace: nginx
spec:
  completions: 1
  parallelism: 1
  template:
    metadata:
      labels:
        app: nginx-job
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          command: ["/bin/sh", "-c"]
          args:
            - echo "Kubernetes Job completed successfully"
      restartPolicy: Never
  backoffLimit: 3
```

**Note:** The NGINX image is being used as a container environment to execute a shell command. This example does not run a continuously available NGINX web server.

---

## 7. Explanation of YAML Fields

| Field | Explanation |
|---|---|
| apiVersion | API version used for Kubernetes Jobs. |
| kind | Specifies the resource type as Job. |
| metadata.name | Name of the Job. |
| metadata.namespace | Namespace where the Job is created. |
| completions | Number of successful executions required. |
| parallelism | Number of Pods that can execute simultaneously. |
| template | Defines the Pod configuration. |
| containers | Defines the container that executes the task. |
| image | Container image used for execution. |
| command | Command executed inside the container. |
| args | Arguments passed to the command. |
| restartPolicy | Controls container restart behavior. |
| backoffLimit | Maximum number of retries for failed Pods. |

---

## 8. Create and Deploy the Job

First, ensure that the namespace exists:

```bash
kubectl get namespace nginx
```

Apply the Job configuration:

```bash
kubectl apply -f job.yaml
```

---

## 9. Verify the Job

Check the Job:

```bash
kubectl get jobs -n nginx
```

Check the Pods:

```bash
kubectl get pods -n nginx
```

Wait for successful completion:

```bash
kubectl wait --for=condition=complete job/nginx-job -n nginx --timeout=120s
```

Describe the Job:

```bash
kubectl describe job nginx-job -n nginx
```

View Job logs:

```bash
kubectl logs job/nginx-job -n nginx
```

Expected output:

```text
Kubernetes Job completed successfully
```

---

## 10. Important Job Operations

View all Jobs:

```bash
kubectl get jobs -A
```

View detailed Job information:

```bash
kubectl describe job nginx-job -n nginx
```

View Job Pods:

```bash
kubectl get pods -l app=nginx-job -n nginx
```

View Job YAML:

```bash
kubectl get job nginx-job -n nginx -o yaml
```

Delete the Job:

```bash
kubectl delete job nginx-job -n nginx
```

---

## 11. Important Points to Remember

- Jobs are used for finite tasks.
- Jobs create Pods to execute tasks.
- A Job is marked complete after the required successful executions.
- `completions` defines how many successful executions are required.
- `parallelism` controls concurrent execution.
- `backoffLimit` controls retry attempts.
- Jobs use `restartPolicy: Never` or `OnFailure`.
- A **CronJob** can be used to schedule Jobs repeatedly.

---

## 12. Job vs CronJob

| Job | CronJob |
|---|---|
| Executes a task once or for a defined number of completions. | Creates Jobs on a schedule. |
| Manually triggered or created by another controller. | Uses a cron schedule. |
| Suitable for one-time tasks. | Suitable for recurring tasks. |

---

## 13. Cleanup

Delete the Job:

```bash
kubectl delete -f job.yaml
```

Verify deletion:

```bash
kubectl get jobs -n nginx
```

---

## 14. Quick Command Reference

| Command | Purpose |
|---|---|
| `kubectl apply -f job.yaml` | Create a Job |
| `kubectl get jobs -n nginx` | List Jobs |
| `kubectl describe job nginx-job -n nginx` | Inspect Job |
| `kubectl get pods -n nginx` | List Pods |
| `kubectl logs job/nginx-job -n nginx` | View execution logs |
| `kubectl wait --for=condition=complete job/nginx-job -n nginx` | Wait for completion |
| `kubectl delete job nginx-job -n nginx` | Delete Job |

---

## 15. Prerequisites

- Kubernetes cluster (Minikube, Kind, or cloud cluster).
- `kubectl` installed and configured.
- Namespace `nginx` created.
- Basic understanding of Pods and containers.

---

## 16. Learning Outcomes

After completing this practical, you will understand:

- What Kubernetes Jobs are.
- How Jobs create and manage Pods.
- How to configure completions and parallelism.
- How Kubernetes handles failed executions.
- How to monitor Job execution and view logs.
- The difference between Jobs, Deployments, and CronJobs.

---

## Interview Tip

**Question: What is the difference between a Job and a Deployment in Kubernetes?**

**Answer:** A Job manages Pods that execute finite tasks and terminate after successful completion, whereas a Deployment manages continuously running application Pods and maintains the desired number of replicas.
