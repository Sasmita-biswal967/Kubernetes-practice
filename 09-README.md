# Kubernetes Automated Backup Using CronJob and Persistent Volumes

## 1. Introduction

In Kubernetes, a **CronJob** can automatically schedule backup tasks, while a **PersistentVolume (PV)** and **PersistentVolumeClaim (PVC)** provide storage for backup files.

In this practical, we create an automated backup system using:

- **CronJob:** Schedules backup operations every minute.
- **BusyBox:** Executes the backup shell script.
- **PVC:** Requests persistent storage.
- **PV:** Provides the actual storage resource.
- **Volume Mount:** Makes persistent storage accessible inside the container.

The backup container creates a timestamped file and stores it in the mounted persistent volume.

---

## 2. Architecture

```text
                 Kubernetes Cluster
                         |
                         v
                    CronJob
                         |
                  Every 1 Minute
                         |
                         v
                     Creates Job
                         |
                         v
                    Creates Pod
                         |
                         v
                  BusyBox Container
                         |
                         v
                  Executes Backup
                         |
                         v
                  Creates Backup File
                         |
                         v
                    /backup Folder
                         |
                         v
                 PersistentVolumeClaim
                         |
                         v
                   PersistentVolume
                         |
                         v
                  Persistent Storage
```

---

## 3. Project Folder Structure

```text
08-cronjob-backup/
├── pvc.yaml
├── cronjob-backup.yaml
└── README.md
```

---

## 4. Step 1: Create PersistentVolumeClaim

Create a file named `pvc.yaml`.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: backup-pvc
  namespace: nginx
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

### Explanation

| Field | Description |
|---|---|
| apiVersion | Kubernetes API version. |
| kind | Defines the resource as PersistentVolumeClaim. |
| metadata.name | Name of the PVC. |
| namespace | Namespace where the PVC is created. |
| accessModes | Defines how the volume can be accessed. |
| ReadWriteOnce | Allows read-write mounting by one node at a time. |
| resources.requests.storage | Requests 1 GiB of storage. |

### Apply PVC

```bash
kubectl apply -f pvc.yaml
```

Check PVC:

```bash
kubectl get pvc -n nginx
```

Check PV:

```bash
kubectl get pv
```

**Note:** Kubernetes needs an available PV or a StorageClass capable of dynamically provisioning storage. Check that your cluster has a suitable StorageClass:

```bash
kubectl get storageclass
```

---

## 5. Step 2: Create Backup CronJob

Create a file named `cronjob-backup.yaml`.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup-cronjob
  namespace: nginx
spec:
  schedule: "*/1 * * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 2
  jobTemplate:
    spec:
      completions: 1
      parallelism: 1
      template:
        metadata:
          labels:
            app: backup-task
        spec:
          containers:
            - name: backup-container
              image: busybox:latest
              command:
                - sh
                - -c
                - |
                  TIMESTAMP=$(date +%Y%m%d-%H%M%S)
                  BACKUP_FILE="/backup/backup-${TIMESTAMP}.txt"

                  echo "Starting backup..."
                  echo "Application backup data" > "$BACKUP_FILE"
                  echo "Backup created at: $(date)" >> "$BACKUP_FILE"
                  echo "Backup completed: $BACKUP_FILE"
              volumeMounts:
                - name: backup-storage
                  mountPath: /backup
          volumes:
            - name: backup-storage
              persistentVolumeClaim:
                claimName: backup-pvc
          restartPolicy: Never
```

### Explanation

| Field | Description |
|---|---|
| kind | Defines the resource as CronJob. |
| schedule | Runs the backup every minute. |
| concurrencyPolicy | Prevents overlapping scheduled Jobs. |
| successfulJobsHistoryLimit | Retains up to 3 successful Jobs. |
| failedJobsHistoryLimit | Retains up to 2 failed Jobs. |
| jobTemplate | Defines the Job created by the CronJob. |
| containers | Defines the backup container. |
| image | Uses the BusyBox image. |
| command | Executes the backup shell script. |
| TIMESTAMP | Generates a unique timestamp for each backup. |
| BACKUP_FILE | Defines the backup file location. |
| volumeMounts | Mounts persistent storage inside the container. |
| mountPath | Directory where backup files are stored. |
| volumes | Defines the volume used by the Pod. |
| persistentVolumeClaim | Connects the Pod to the PVC. |
| claimName | Specifies the PVC named `backup-pvc`. |

---

## 6. Step 3: Deploy the Backup System

First, ensure the namespace exists:

```bash
kubectl get namespace nginx
```

Apply the PVC:

```bash
kubectl apply -f pvc.yaml
```

Check PVC status:

```bash
kubectl get pvc -n nginx
```

Wait until the PVC is Bound before creating the CronJob.

Apply the CronJob:

```bash
kubectl apply -f cronjob-backup.yaml
```

---

## 7. Step 4: Verify Backup Execution

Check CronJob:

```bash
kubectl get cronjobs -n nginx
```

Check generated Jobs:

```bash
kubectl get jobs -n nginx
```

Check Pods:

```bash
kubectl get pods -n nginx
```

Check PVC:

```bash
kubectl get pvc -n nginx
```

Check CronJob details:

```bash
kubectl describe cronjob backup-cronjob -n nginx
```

---

## 8. Step 5: View Backup Logs

Find the backup Pod:

```bash
kubectl get pods -l app=backup-task -n nginx
```

View its logs:

```bash
kubectl logs <pod-name> -n nginx
```

Expected output:

```text
Starting backup...
Backup completed: /backup/backup-20261219-120000.txt
```

The timestamp will vary for each execution.

---

## 9. Step 6: Verify Backup Files in Persistent Volume

Create a temporary Pod that mounts the same PVC.

```bash
kubectl run backup-check \
  --image=busybox:latest \
  --restart=Never \
  --namespace=nginx \
  --overrides='
{
  "spec": {
    "containers": [
      {
        "name": "backup-check",
        "image": "busybox:latest",
        "command": ["sh", "-c", "sleep 3600"],
        "volumeMounts": [
          {
            "name": "backup-storage",
            "mountPath": "/backup"
          }
        ]
      }
    ],
    "volumes": [
      {
        "name": "backup-storage",
        "persistentVolumeClaim": {
          "claimName": "backup-pvc"
        }
      }
    ]
  }
}'
```

Wait for the Pod:

```bash
kubectl wait --for=condition=Ready pod/backup-check -n nginx --timeout=120s
```

List backup files:

```bash
kubectl exec backup-check -n nginx -- ls -lh /backup
```

Read a backup file:

```bash
kubectl exec backup-check -n nginx -- cat /backup/<backup-file-name>
```

You should see the backup files generated by previous CronJob executions.

---

## 10. Understanding Persistent Storage

### PersistentVolume (PV)

A PersistentVolume represents storage provisioned for use by Kubernetes workloads.

### PersistentVolumeClaim (PVC)

A PVC is a request for storage made by a user or application.

### Volume Mount

A volume mount makes the claimed storage available inside a container at a specified directory.

### Why Use PVC for Backups?

- Backup data survives the deletion of individual Pods.
- Multiple sequential Jobs can use the same storage claim.
- Storage is managed separately from container lifecycle.
- Backup files can be inspected by another Pod.

---

## 11. Important CronJob Settings

| Setting | Purpose |
|---|---|
| schedule | Defines backup frequency. |
| concurrencyPolicy: Forbid | Skips a scheduled execution if the previous Job is still running. |
| successfulJobsHistoryLimit | Controls retained successful Job history. |
| failedJobsHistoryLimit | Controls retained failed Job history. |

---

## 12. Cleanup

Delete the temporary inspection Pod:

```bash
kubectl delete pod backup-check -n nginx
```

Delete the CronJob:

```bash
kubectl delete cronjob backup-cronjob -n nginx
```

Delete the PVC:

```bash
kubectl delete pvc backup-pvc -n nginx
```

**Important:** Deleting a PVC may cause the underlying PV and its data to be deleted, depending on the PV's reclaim policy and storage provisioner. Do not delete the PVC until you have copied any backup data you need to retain.

Verify resources:

```bash
kubectl get cronjobs -n nginx
kubectl get jobs -n nginx
kubectl get pvc -n nginx
kubectl get pv
```

---

## 13. Quick Command Reference

| Command | Purpose |
|---|---|
| `kubectl apply -f pvc.yaml` | Create PVC |
| `kubectl apply -f cronjob-backup.yaml` | Create backup CronJob |
| `kubectl get pvc -n nginx` | Check PVC |
| `kubectl get pv` | Check PV |
| `kubectl get cronjobs -n nginx` | List CronJobs |
| `kubectl get jobs -n nginx` | List Jobs |
| `kubectl get pods -n nginx` | List Pods |
| `kubectl logs <pod-name> -n nginx` | View backup logs |
| `kubectl exec backup-check -n nginx -- ls /backup` | List backup files |
| `kubectl delete cronjob backup-cronjob -n nginx` | Delete CronJob |

---

## 14. Learning Outcomes

After completing this practical, you will understand:

- How to automate backups using Kubernetes CronJobs.
- How to create and use PersistentVolumeClaims.
- How Pods mount persistent storage.
- How to retain backup files beyond Pod deletion.
- How to inspect backup files using another Pod.
- How to manage and clean up backup resources.

---

## Interview Questions

**Q1. Why do we use PVC in a backup system?**

A PVC provides persistent storage to the backup Pod, allowing backup files to remain available even after the Pod is deleted.

**Q2. What happens to backup data when a CronJob Pod is deleted?**

The backup data remains in the persistent volume, provided the PVC and underlying storage are retained.

**Q3. What is the difference between emptyDir and PVC?**

`emptyDir` is temporary storage associated with a Pod and is deleted when that Pod is removed. A PVC provides storage that can persist independently of an individual Pod.

**Q4. What is the purpose of volumeMounts?**

It connects a volume to a directory inside the container so that the application can read and write data.

**Q5. Why use concurrencyPolicy: Forbid?**

It prevents a new scheduled Job from starting while the previous Job is still running.
