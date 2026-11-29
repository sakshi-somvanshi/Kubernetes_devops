-----

# Day 02: Kubernetes ReplicationController (Practical)

**Name:** Sakshi Somvanshi
**Platform:** Killercoda Kubernetes Playground

Welcome to Day 2! If a Pod crashes or is deleted, our application goes down. To keep the application running all the time, Kubernetes provides a **ReplicationController**, which maintains the desired number of Pods in a cluster.

-----

## 🎯 Aim

To create a ReplicationController in Kubernetes and observe how it maintains the desired number of Pods in a cluster.

-----

## 📜 What is a ReplicationController (RC)?

A **ReplicationController** ensures that a specified number of Pod replicas are running at any given time.

### Key Responsibilities:

  * **Auto-Healing:** If a Pod managed by the RC fails, crashes, or is deleted, the RC immediately creates a new Pod to replace it.
  * **Desired State:** It guarantees that the desired number of Pods (the `replicas` count) is always running.
  * **Scaling:** If there are too many Pods, the RC removes the extra ones.

An RC uses two important parts:

  * **selector:** Labels used to find the Pods the RC manages (e.g., `app: nginx`).
  * **template:** The Pod definition used to create new Pods.

> **Note:** Replication Controllers are considered legacy. Use **ReplicaSets** (usually managed by a Deployment) in real projects.

-----

## 🛠️ Practical Steps

### Step 1: Create the YAML file

```bash
vim rc.yaml
```

### Step 2: Write the ReplicationController definition

This requests **3 replicas** of an nginx Pod labelled `app: nginx`.

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: nginx-rc
spec:
  replicas: 3
  selector:
    app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
```

Save and exit vim with `:wq`.

### Step 3: Create the ReplicationController

```bash
kubectl apply -f rc.yaml
```

Output:

```plaintext
replicationcontroller/nginx-rc created
```

### Step 4: Verify the ReplicationController and Pods

```bash
kubectl get rc
kubectl get pods
```

Output:

```plaintext
NAME       DESIRED   CURRENT   READY   AGE
nginx-rc   3         3         3       52s

NAME             READY   STATUS    RESTARTS   AGE
nginx-rc-dpzrz   1/1     Running   0          66s
nginx-rc-j8m7w   1/1     Running   0          66s
nginx-rc-vwgjl   1/1     Running   0          66s
```

`DESIRED`, `CURRENT` and `READY` are all **3**.

### Step 5: Check the apiVersion and kind

```bash
kubectl explain rc
```

This shows the main fields of a ReplicationController: `apiVersion`, `kind`, `metadata`, `spec` and `status` (read-only, filled by the system).

### Step 6: Test Self-Healing (delete one Pod)

```bash
kubectl delete pod nginx-rc-dpzrz
kubectl get pods
```

Output:

```plaintext
pod "nginx-rc-dpzrz" deleted from default namespace

NAME             READY   STATUS    RESTARTS   AGE
nginx-rc-j8m7w
