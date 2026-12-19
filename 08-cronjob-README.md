# Kubernetes CronJob

## 1. Introduction

A **Kubernetes CronJob** is a Kubernetes resource that automatically creates Jobs according to a predefined schedule.

It is used to execute recurring tasks such as backups, database maintenance, report generation, and data processing.

In this practical, we create a CronJob that runs every minute. It uses the BusyBox image to print `Hello Dosto!`, waits for 10 seconds, and then completes.

---

## 2. Why Use Kubernetes CronJobs?

- Automatically schedules Jobs.
- Executes tasks at fixed intervals.
- Reduces the need for manual Job creation.
- Supports recurring batch operations.
- Helps automate backups, cleanup, and maintenance tasks.

---

## 3. Key Concepts

| Concept | Description |
|---|---|
| CronJob | Creates Jobs according to a schedule. |
| schedule | Defines when the Job should execute. |
| jobTemplate | Defines the Job configuration. |
| completions | Number of successful executions required per Job. |
| parallelism | Number of Pods allowed to run simultaneously for a Job. |
| restartPolicy | Defines container restart behavior. |
| concurrencyPolicy | Controls whether multiple Jobs can overlap. |
| startingDeadlineSeconds | Defines how late a missed scheduled Job can still start. |

---

## 4. Kubernetes CronJob Architecture

```text
              Kubernetes Cluster
                      |
                      v
                 CronJob
                      |
               Checks Schedule
                      |
                      v
               Creates a Job
                      |
                      v
                Creates Pod
                      |
                      v
              BusyBox Container
                      |
                      v
             Executes Shell Command
                      |
                      v
               Prints Message
                      |
                      v
                Sleeps 10 sec
                      |
                      v
                Job Completed
                      |
                      v
             Waits for Next Schedule
                      |
                      v
                Creates Next Job
```

---

## 5. CronJob YAML Configuration

Create a file named `cronjob.yaml`.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: demo-cronjob
  namespace: nginx
spec:
  schedule: "*/1 * * * *"
  jobTemplate:
    spec:
      completions: 1
      parallelism: 1
      template:
        metadata:
          labels:
            app: cron-batch-task
        spec:
          containers:
            - name: batch-container
              image: busybox:latest
              command: ["sh", "-c", "echo Hello Dosto! && sleep 10"]
          restartPolicy: Never
```

---

## 6. Explanation of YAML Fields

| Field | Explanation |
|---|---|
| apiVersion | Specifies the Kubernetes API version. |
| kind | Defines the resource type as CronJob. |
| metadata.name | Name of the CronJob. |
| metadata.namespace | Namespace where the CronJob is created. |
| schedule | Defines the recurring execution schedule. |
| jobTemplate | Contains the Job configuration that will be created. |
| completions | Number of successful completions required for each Job. |
| parallelism | Number of Pods allowed to run simultaneously for each Job. |
| template | Defines the Pod configuration. |
| labels | Identifies Pods created by the Job. |
| containers | Defines the container that executes the task. |
| image | BusyBox container image. |
| command | Shell command executed inside the container. |
| restartPolicy | `Never` prevents restarting the container inside the same Pod after it exits. |

---

## 7. Understanding Cron Schedule

The schedule follows this format:

```text
* * * * *
| | | | |
| | | | └── Day of the week
| | | └──── Month
| | └────── Day of the month
| └──────── Hour
└────────── Minute
```

Our schedule:

```yaml
schedule: "*/1 * * * *"
```

This means the CronJob runs every minute.

### Common Cron Schedules

| Schedule | Meaning |
|---|---|
| `*/1 * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | Every hour |
| `0 0 * * *` | Every day at midnight |
| `0 9 * * *` | Every day at 9 AM |
| `0 0 * * 0` | Every Sunday at midnight |

---

## 8. Create and Deploy the CronJob

First, check whether the namespace exists:

```bash
kubectl get namespace nginx
```

Create the CronJob:

```bash
kubectl apply -f cronjob.yaml
```

---

## 9. Verify CronJob Execution

View all CronJobs:

```bash
kubectl get cronjobs -n nginx
```

View detailed information:

```bash
kubectl describe cronjob demo-cronjob -n nginx
```

View Jobs created by the CronJob:

```bash
kubectl get jobs -n nginx
```

View Pods:

```bash
kubectl get pods -n nginx
```

The CronJob creates a new Job according to its schedule. Each Job then creates a Pod to execute the task.

---

## 10. View Execution Logs

Find the Pods created by the CronJob:

```bash
kubectl get pods -l app=cron-batch-task -n nginx
```

View logs using the Pod name:

```bash
kubectl logs <pod-name> -n nginx
```

Expected output:

```text
Hello Dosto!
```

The container prints the message and waits for 10 seconds before exiting.

---

## 11. Important CronJob Operations

View CronJobs:

```bash
kubectl get cronjobs -n nginx
```

View all Jobs:

```bash
kubectl get jobs -n nginx
```

View CronJob details:

```bash
kubectl describe cronjob demo-cronjob -n nginx
```

Suspend future scheduled executions:

```bash
kubectl patch cronjob demo-cronjob -n nginx -p '{"spec":{"suspend":true}}'
```

Resume scheduled executions:

```bash
kubectl patch cronjob demo-cronjob -n nginx -p '{"spec":{"suspend":false}}'
```

Manually create a Job from the CronJob:

```bash
kubectl create job manual-demo --from=cronjob/demo-cronjob -n nginx
```

---

## 12. CronJob vs Job

| Feature | Job | CronJob |
|---|---|---|
| Purpose | Executes a finite task | Schedules recurring tasks |
| Execution | Runs when created | Runs according to a schedule |
| Repetition | Does not automatically repeat on a schedule | Repeats according to cron schedule |
| Creates | Pods | Jobs |
| Use cases | One-time backup, migration | Daily backup, periodic cleanup |

---

## 13. Real-World Use Cases

- **Database backups:** Automatically back up databases every night.
- **Log cleanup:** Delete old logs at scheduled intervals.
- **Report generation:** Generate daily or weekly reports.
- **Data processing:** Process batches of data periodically.
- **System maintenance:** Run recurring maintenance scripts.

---

## 14. Cleanup

Delete the CronJob:

```bash
kubectl delete cronjob demo-cronjob -n nginx
```

Verify deletion:

```bash
kubectl get cronjobs -n nginx
```

Deleting a CronJob does not automatically delete Jobs that it has already created. Delete those separately if required:

```bash
kubectl delete jobs -l app=cron-batch-task -n nginx
```

---

## 15. Quick Command Reference

| Command | Purpose |
|---|---|
| `kubectl apply -f cronjob.yaml` | Create CronJob |
| `kubectl get cronjobs -n nginx` | List CronJobs |
| `kubectl describe cronjob demo-cronjob -n nginx` | Inspect CronJob |
| `kubectl get jobs -n nginx` | List generated Jobs |
| `kubectl get pods -n nginx` | List Pods |
| `kubectl logs <pod-name> -n nginx` | View execution logs |
| `kubectl delete cronjob demo-cronjob -n nginx` | Delete CronJob |

---

## 16. Learning Outcomes

After completing this practical, you will understand:

- What Kubernetes CronJobs are.
- How CronJobs schedule Jobs automatically.
- How cron schedule expressions work.
- How to monitor scheduled executions.
- How to suspend and resume CronJobs.
- How to manually trigger a Job from a CronJob.
- The difference between Jobs and CronJobs.

---

## Interview Tip

**Q. What is the difference between a Job and a CronJob in Kubernetes?**

**Answer:** A Job executes a finite task and completes after the required successful executions. A CronJob automatically creates Jobs according to a predefined schedule, making it useful for recurring tasks such as backups and maintenance.

**Q. What does `*/5 * * * *` mean?**

**Answer:** It means the CronJob is scheduled to execute every five minutes.
```

**Important:** CronJob schedules use the Kubernetes controller's time zone unless you configure `.spec.timeZone` (supported in modern Kubernetes versions). Also, scheduled execution is not guaranteed to happen at an exact second; avoid relying on CronJobs for precise timing.
