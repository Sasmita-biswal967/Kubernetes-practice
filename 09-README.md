# Kubernetes Automated Backup Using CronJob, PersistentVolume and PersistentVolumeClaim

## 1. Introduction

In Kubernetes, a **CronJob** can automatically schedule backup tasks, while **PersistentVolume (PV)** and **PersistentVolumeClaim (PVC)** provide persistent storage for backup files.

In this practical, we create an automated backup system using:

- **PersistentVolume (PV):** Represents storage available to the Kubernetes cluster.
- **PersistentVolumeClaim (PVC):** Requests storage from a PersistentVolume.
- **CronJob:** Automatically schedules backup operations.
- **BusyBox:** Executes the backup shell script.
- **Volume Mount:** Makes persistent storage accessible inside the container.

The CronJob runs every minute, creates a timestamped backup file, and stores it in persistent storage.

---

## 2. Why Use Persistent Storage?

Containers and Pods are temporary. If a Pod is deleted, its temporary container filesystem is lost.

Persistent storage helps to:

- Preserve backup files after Pod deletion.
- Store application data independently of container lifecycle.
- Share storage between sequential Pods.
- Maintain data across application restarts.
- Support database backups and batch-processing workloads.

---

## 3. Kubernetes Storage Architecture

```text
                 Kubernetes Cluster
                         |
                         v
                  PersistentVolume
                      (PV)
                         |
                  Storage Binding
                         |
                         v
               PersistentVolumeClaim
                      (PVC)
                         |
                         v
                    CronJob
                         |
                         v
                      Job
                         |
                         v
                       Pod
                         |
                         v
                  BusyBox Container
                         |
                         v
                   Volume Mount
                    /backup
                         |
                         v
                   Backup Files
```

---

## 4. Project Folder Structure

```text
08-cronjob-backup/
├── pv.yaml
├── pvc.yaml
├── cronjob-backup.yaml
└── README.md
```

---

## 5. Step 1: Create PersistentVolume

Create a file named `pv.yaml`.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: backup-pv
spec:
  capacity:
    storage: 1Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data/kubernetes-backups
    type: DirectoryOrCreate
```

### Explanation of PV YAML

| Field | Description |
|---|---|
| apiVersion | Kubernetes API version. |
| kind | Defines the resource as PersistentVolume. |
| metadata.name | Name of the PV. |
| capacity.storage | Storage capacity of 1 GiB. |
| volumeMode | Specifies filesystem-based storage. |
| accessModes | Defines storage access permissions. |
| ReadWriteOnce | Allows read-write mounting by one node at a time. |
| persistentVolumeReclaimPolicy | Defines what happens after PVC deletion. |
| Retain | Keeps the underlying storage data for manual recovery. |
| storageClassName | Storage class used for matching the PVC. |
| hostPath | Uses a directory on the Kubernetes node. |
| DirectoryOrCreate | Creates the directory if it does not exist. |

### Apply PV

```bash
kubectl apply -f pv.yaml
```

Check PV:

```bash
kubectl get pv
```

---

## 6. Step 2: Create PersistentVolumeClaim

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
  storageClassName: manual
  resources:
    requests:
      storage: 1Gi
```

### Explanation of PVC YAML

| Field | Description |
|---|---|
| apiVersion | Kubernetes API version. |
| kind | Defines the resource as PersistentVolumeClaim. |
| metadata.name | Name of the PVC. |
| namespace | Namespace where the PVC is created. |
| accessModes | Defines how the storage can be accessed. |
| ReadWriteOnce | Allows read-write mounting by one node at a time. |
| storageClassName | Matches the storage class of the PV. |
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

Expected status:

```text
NAME        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS
backup-pv   1Gi        RWO            Retain           Bound
```

The PVC should also show `Bound`.

---

## 7. Step 3: Understanding PV and PVC Binding

A PersistentVolume is a storage resource, while a PersistentVolumeClaim is a request for that storage.

Kubernetes matches the PV and PVC based on:

- Requested storage capacity.
- Access modes.
- Storage class.
- Other applicable volume requirements.

In this project:

| Resource | Configuration |
|---|---|
| PV | backup-pv |
| PVC | backup-pvc |
| Capacity | 1Gi |
| Access mode | ReadWriteOnce |
| Storage class | manual |
| Reclaim policy | Retain |

The PV and PVC become Bound when Kubernetes successfully matches them.

---

## 8. Step 4: Create Backup CronJob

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

### Explanation of CronJob YAML

| Field | Description |
|---|---|
| apiVersion | Kubernetes API version. |
| kind | Defines the resource as CronJob. |
| metadata.name | Name of the CronJob. |
| schedule | Runs the backup every minute. |
| concurrencyPolicy | Prevents overlapping scheduled Jobs. |
| successfulJobsHistoryLimit | Retains up to 3 successful Jobs. |
| failedJobsHistoryLimit | Retains up to 2 failed Jobs. |
| jobTemplate | Defines the Job configuration. |
| containers | Defines the backup container. |
| image | Uses BusyBox. |
| command | Executes the backup shell script. |
| TIMESTAMP | Generates a timestamp for each backup. |
| BACKUP_FILE | Defines the backup file location. |
| volumeMounts | Mounts persistent storage inside the container. |
| mountPath | Directory where backup files are stored. |
| volumes | Defines the volume used by the Pod. |
| persistentVolumeClaim | Connects the Pod to the PVC. |
| claimName | Specifies the PVC named backup-pvc. |
| restartPolicy | Defines the Pod restart behavior. |

---

## 9. Step 5: Deploy the Backup System

Ensure the namespace exists:

```bash
kubectl get namespace nginx
```

If it does not exist:

```bash
kubectl create namespace nginx
```

Apply the PV:

```bash
kubectl apply -f pv.yaml
```

Apply the PVC:

```bash
kubectl apply -f pvc.yaml
```

Verify storage binding:

```bash
kubectl get pv
kubectl get pvc -n nginx
```

Apply the CronJob:

```bash
kubectl apply -f cronjob-backup.yaml
```

---

## 10. Step 6: Verify CronJob Execution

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

Check CronJob details:

```bash
kubectl describe cronjob backup-cronjob -n nginx
```

Check PVC:

```bash
kubectl get pvc -n nginx
```

---

## 11. Step 7: View Backup Logs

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

The timestamp will vary for every execution.

---

## 12. Step 8: Verify Backup Files in Persistent Storage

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

The backup files should remain available even after the original CronJob Pods have completed or been deleted.

---

## 13. Understanding Persistent Storage

### PersistentVolume (PV)

A PersistentVolume is a storage resource available to the Kubernetes cluster.

### PersistentVolumeClaim (PVC)

A PVC is a request for storage made by a user or application.

### Volume Mount

A volume mount makes persistent storage available inside a container at a specified path.

### Difference Between PV and PVC

| PersistentVolume | PersistentVolumeClaim |
|---|---|
| Represents storage capacity. | Requests storage capacity. |
| Created by an administrator or provisioner. | Created by a user or application. |
| Exists as a cluster-scoped resource. | Belongs to a namespace. |
| Provides storage. | Consumes storage through a binding. |

---

## 14. Understanding Access Modes

| Access Mode | Description |
|---|---|
| ReadWriteOnce (RWO) | Read-write mounting by one node at a time. |
| ReadOnlyMany (ROX) | Read-only mounting by multiple nodes. |
| ReadWriteMany (RWX) | Read-write mounting by multiple nodes. |
| ReadWriteOncePod (RWOP) | Read-write mounting by one Pod at a time, where supported. |

Note: Access-mode support depends on the storage backend. ReadWriteOnce does not necessarily mean that only one Pod can mount the volume.

---

## 15. Understanding Reclaim Policies

| Policy | Description |
|---|---|
| Retain | Keeps the underlying storage and data after PVC deletion. |
| Delete | Deletes the underlying storage asset when supported by the provisioner. |
| Recycle | Deprecated; should not be used in new configurations. |

This project uses:

```yaml
persistentVolumeReclaimPolicy: Retain
```

This helps protect backup data from automatic deletion when the PVC is removed.

---

## 16. Important CronJob Settings

| Setting | Purpose |
|---|---|
| schedule | Defines backup frequency. |
| concurrencyPolicy: Forbid | Prevents overlapping scheduled Jobs. |
| successfulJobsHistoryLimit | Controls retained successful Job history. |
| failedJobsHistoryLimit | Controls retained failed Job history. |

---

## 17. Cleanup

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

Because the PV uses the Retain policy, the underlying data is retained and the PV generally enters the Released state.

Inspect the PV:

```bash
kubectl get pv
```

**Important:** Do not delete or manually clean the underlying storage directory until you have recovered any backup files you need.

---

## 18. Quick Command Reference

| Command | Purpose |
|---|---|
| `kubectl apply -f pv.yaml` | Create PV |
| `kubectl apply -f pvc.yaml` | Create PVC |
| `kubectl apply -f cronjob-backup.yaml` | Create backup CronJob |
| `kubectl get pv` | List PVs |
| `kubectl get pvc -n nginx` | List PVCs |
| `kubectl get cronjobs -n nginx` | List CronJobs |
| `kubectl get jobs -n nginx` | List Jobs |
| `kubectl get pods -n nginx` | List Pods |
| `kubectl logs <pod-name> -n nginx` | View backup logs |
| `kubectl exec backup-check -n nginx -- ls /backup` | List backup files |
| `kubectl delete cronjob backup-cronjob -n nginx` | Delete CronJob |

---

## 19. Learning Outcomes

After completing this practical, you will understand:

- How to create PersistentVolumes.
- How to create PersistentVolumeClaims.
- How PV and PVC binding works.
- How to mount persistent storage inside a Pod.
- How to automate backups using CronJobs.
- How to retain backup files after Pod deletion.
- How to inspect and manage persistent storage.

---

## 20. Interview Questions

**Q1. What is a PersistentVolume?**

A PersistentVolume is a storage resource in Kubernetes that provides storage capacity to workloads.

**Q2. What is a PersistentVolumeClaim?**

A PVC is a request for persistent storage made by a user or application.

**Q3. What happens to backup data when a Pod is deleted?**

If the data is stored on a retained persistent volume, it remains available independently of the deleted Pod.

**Q4. What is the difference between emptyDir and PVC?**

`emptyDir` is temporary Pod-associated storage, whereas a PVC provides storage that can persist beyond the lifecycle of an individual Pod.

**Q5. What is the purpose of volumeMounts?**

It connects a volume to a directory inside the container so the application can read and write data.

**Q6. What is the purpose of persistentVolumeReclaimPolicy?**

It determines what happens to the underlying storage after the associated PVC is deleted.

**Q7. Why use concurrencyPolicy: Forbid?**

It prevents a new scheduled Job from starting while the previous Job is still running.

It prevents a new scheduled Job from starting while the previous Job is still running.
