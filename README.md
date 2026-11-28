# Day 01: Understanding YAML and Pods in Kubernetes

Hands-on notes and practice for **Pods** and **YAML**, the language used to define Kubernetes objects.

**Author:** Sakshi Somvanshi
**Practice environment:** [Killercoda Kubernetes Playground](https://killercoda.com/)

---

## Table of Contents

1. [Imperative vs Declarative](#1-imperative-vs-declarative)
2. [Imperative approach](#2-imperative-approach)
3. [YAML basics](#3-yaml-basics)
4. [Declarative approach: Pod manifest](#4-declarative-approach-pod-manifest)
5. [My hands-on practice](#5-my-hands-on-practice)
6. [Troubleshooting common Pod issues](#6-troubleshooting-common-pod-issues)
7. [Generate YAML from commands](#7-generate-yaml-from-commands)
8. [Inspecting Pods and using labels](#8-inspecting-pods-and-using-labels)
9. [Command cheat sheet](#9-command-cheat-sheet)
10. [Repository structure](#10-repository-structure)

---

## 1. Imperative vs Declarative

| | Imperative | Declarative |
|---|---|---|
| **How** | Run commands directly | Write a YAML manifest, then apply it |
| **Example** | `kubectl run` | `kubectl apply -f file.yaml` |
| **Best for** | Quick tests, learning, one-off tasks | Production, version control, repeatable setups |

---

## 2. Imperative approach

Create an Nginx Pod with a single command:

```bash
kubectl run nginx-pod --image=nginx
```

Verify the Pod:

```bash
kubectl get pods
```

```
NAME        READY   STATUS    RESTARTS   AGE
nginx-pod   1/1     Running   0          88m
```

| Column | Meaning |
|---|---|
| **NAME** | Name of the Pod |
| **READY** | Running containers / total containers (`1/1`) |
| **STATUS** | Current phase of the Pod (`Running` is what we want) |
| **RESTARTS** | How many times the containers restarted (`0` means stable) |
| **AGE** | How long the Pod has existed |

---

## 3. YAML basics

YAML (*YAML Ain't Markup Language*) is a human-friendly data format.

- Uses **indentation** (spaces, never tabs)
- Supports **comments** with `#`
- Supports strings, integers, lists and dictionaries

```yaml
# Dictionary (map)
employee:
  name: Gaurav
  age: 24
  address: xyz

# List of dictionaries (each item starts with "-")
employees:
  - name: devops
    age: 24
    address: xyz
  - name: Gaurav
    age: 24
    address: xyzt
```

---

## 4. Declarative approach: Pod manifest

`pod-definition.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx-pod
  labels:
    env: test
    type: frontend
spec:
  containers:
  - name: nginx-container
    image: nginx
    ports:
    - containerPort: 80
```

Create the Pod:

```bash
kubectl apply -f pod-definition.yaml
```

### Key fields

| Field | Purpose |
|---|---|
| `apiVersion` | Kubernetes API version used to create the object (check with `kubectl explain <object>`) |
| `kind` | Type of object (`Pod`, `Deployment`, `Service`, ...) |
| `metadata` | Name and labels of the object |
| `spec` | Desired state. For a Pod: the list of `containers` (each needs `name` and `image`) |

---

## 5. My hands-on practice

**Goal:** Deploy an Nginx Pod using the declarative approach.

### Step 1: Check the cluster

```bash
kubectl get nodes
kubectl get pods
```

### Step 2: Create the manifest

```bash
vim custom-pod.yaml
```

`custom-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod-declarative-way
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

> Vim quick keys: `i` insert mode, `Esc` leave insert mode, `:wq` save and exit, `:q!` exit without saving.

### Step 3: Deploy the Pod

```bash
kubectl apply -f custom-pod.yaml
```

```
pod/nginx-pod-declarative-way created
```

### Step 4: Verify the status

```bash
kubectl get pods
```

```
NAME                        READY   STATUS    RESTARTS   AGE
nginx-pod-declarative-way   1/1     Running   0          61s
```

### Step 5: Inspect the details

```bash
kubectl describe pod nginx-pod-declarative-way
```

Things to look at: **Node**, **IP**, **Image**, **Port**, **State**, **Conditions** (all `True`), and the **Events** section:
`Scheduled` → `Pulling` → `Pulled` → `Created` → `Started`

### Step 6: Clean up

```bash
kubectl delete -f custom-pod.yaml
kubectl get pods
```

```
No resources found in default namespace.
```

### Deployment summary

| Item | Value |
|---|---|
| Pod name | `nginx-pod-declarative-way` |
| Container image | `nginx:latest` |
| Container port | `80` |
| Status | Running |
| Ready | 1/1 |

**Key learning:** Kubernetes uses YAML manifests to manage resources declaratively, and `kubectl get` / `kubectl describe` are used to verify the deployment.

---

## 6. Troubleshooting common Pod issues

If the image name is wrong (for example `nginx12345`), the Pod is created but the container cannot start.

```bash
kubectl get pods
```

You will see a status like `ErrImagePull` or `ImagePullBackOff`. Find the cause with:

```bash
kubectl describe pod my-nginx-pod
```

Look at the **Events** section:

```
Events:
  Type     Reason     Age                From               Message
  ----     ------     ----               ----               -------
  Normal   Scheduled  1m                 default-scheduler  Successfully assigned default/pod to worker-node-1
  Normal   Pulling    20s (x3 over 70s)  kubelet            Pulling image "nginx12345"
  Warning  Failed     18s (x3 over 60s)  kubelet            Failed to pull image "nginx12345"
  Warning  Failed     18s (x3 over 60s)  kubelet            Error: ErrImagePull
  Normal   BackOff    5s (x4 over 60s)   kubelet            Back-off pulling image "nginx12345"
  Warning  Failed     5s (x4 over 60s)   kubelet            Error: ImagePullBackOff
```

**Fix:** correct the image name in the YAML and run `kubectl apply -f pod-definition.yaml` again.

---

## 7. Generate YAML from commands

Writing YAML from scratch is slow. Let `kubectl` generate a template:

- `--dry-run=client` prints what would be created without creating it
- `-o yaml` prints the output as YAML

```bash
kubectl run nginx --image=nginx --dry-run=client -o yaml
```

Save it to a file:

```bash
kubectl run nginx --image=nginx --dry-run=client -o yaml > new-pod.yaml
```

JSON output also works:

```bash
kubectl run nginx --image=nginx --dry-run=client -o json > new-pod.json
```

---

## 8. Inspecting Pods and using labels

Show labels:

```bash
kubectl get pods --show-labels
```

Show extra details (Pod IP and Node):

```bash
kubectl get pods -o wide
```

```
NAME           READY   STATUS    RESTARTS   AGE   IP           NODE            NOMINATED NODE   READINESS GATES
my-nginx-pod   1/1     Running   0          10m   10.244.1.5   worker-node-1   <none>           <none>
```

The same flag works on other resources:

```bash
kubectl get nodes -o wide
```

---

## 9. Command cheat sheet

| Command | Purpose |
|---|---|
| `kubectl get nodes` | List nodes |
| `kubectl get pods` | List Pods |
| `kubectl get pods -o wide` | List Pods with IP and Node |
| `kubectl get pods --show-labels` | List Pods with labels |
| `kubectl run <name> --image=<image>` | Create a Pod (imperative) |
| `kubectl apply -f <file>` | Create or update from YAML (declarative) |
| `kubectl describe pod <name>` | Detailed Pod info and events |
| `kubectl delete -f <file>` | Delete resources defined in a YAML file |
| `kubectl explain <object>` | Show fields and apiVersion of an object |
| `kubectl run <name> --image=<image> --dry-run=client -o yaml` | Generate a YAML template |

---

## 10. Repository structure

```
day-01-pods-yaml/
├── README.md
├── pod-definition.yaml   # Example manifest with labels
└── custom-pod.yaml       # My hands-on practice manifest
```
