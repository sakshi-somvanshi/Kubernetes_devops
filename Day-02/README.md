# Day 02: Kubernetes ReplicationController, ReplicaSet and Deployment (Practical)

**Name:** Sakshi Somvanshi
**Platform:** Killercoda Kubernetes Playground

Welcome to Day 2! If a Pod crashes or is deleted, our application goes down. To keep the application running all the time, Kubernetes provides controllers that maintain the desired number of Pods in a cluster. In this practical we do three of them, in order:

**ReplicationController (RC)** → **ReplicaSet (RS)** → **Deployment**

> In the terminal, `k` is an alias for `kubectl`. Both work the same.

-----

## 🎯 Aim

To create a ReplicationController, a ReplicaSet and a Deployment in Kubernetes and observe how each one maintains the desired number of Pods.

-----

# Part 1: ReplicationController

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

Output (example):

```plaintext
pod "nginx-rc-dpzrz" deleted from default namespace

NAME             READY   STATUS    RESTARTS   AGE
nginx-rc-j8m7w   1/1     Running   0          2m
nginx-rc-vwgjl   1/1     Running   0          2m
nginx-rc-xxxxx   1/1     Running   0          5s
```

The RC immediately created a **new Pod** (very low AGE), so the count is still **3**.

> Always copy the exact Pod name from `kubectl get pods`. A placeholder like `<pod-name>` gives a bash syntax error, and a wrong name gives `Error from server (NotFound)`.

### Step 7: Cleanup

```bash
kubectl delete rc nginx-rc
kubectl get rc
kubectl get pods
```

Deleting the RC also deletes all its Pods. Output: `No resources found in default namespace.`

-----

# Part 2: ReplicaSet

## 📜 What is a ReplicaSet (RS)?

A **ReplicaSet** is the newer version of the ReplicationController. It also ensures that a specified number of Pod replicas are running at any given time.

### Difference from RC:

  * RC uses an **equality-based** selector (`app: nginx`).
  * RS uses a **`matchLabels`** (and `matchExpressions`) selector, which is more powerful.
  * `apiVersion` changes from `v1` to **`apps/v1`**.

> **Important:** `selector.matchLabels` must match `template.metadata.labels`. Here both are `tier: frontend`.

## 🛠️ Practical Steps

### Step 1: Check and explain

```bash
k get rs
k explain rs
```

Output: `No resources found in default namespace.` and `explain` shows `GROUP: apps`, `KIND: ReplicaSet`, `VERSION: v1`.

### Step 2: Create the YAML file

```bash
vim rs.yaml
```

This is the **ReplicaSet** code (3 replicas of the frontend):

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend
  labels:
    app: guestbook
    tier: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
      labels:
        tier: frontend
    spec:
      containers:
      - name: php-redis
        image: us-docker.pkg.dev/google-samples/containers/gke/gb-frontend:v5
```

### Step 3: Create the ReplicaSet and verify

```bash
k apply -f rs.yaml
k get rs
k get pods
```

Output:

```plaintext
replicaset.apps/frontend created

NAME       DESIRED   CURRENT   READY   AGE
frontend   3         3         0       13s

NAME             READY   STATUS              RESTARTS   AGE
frontend-ldg8q   0/1     ContainerCreating   0          13s
frontend-t25kv   0/1     ContainerCreating   0          13s
frontend-vn4vt   0/1     ContainerCreating   0          13s
```

After the image is pulled, run `k get pods` again. All three Pods show `1/1 Running`.

### Step 4: Cleanup

```bash
k delete rs frontend
k get rs
k get pods
```

Output: `replicaset.apps "frontend" deleted from default namespace`, then `No resources found in default namespace.`

-----

# Part 3: Deployment

## 📜 What is a Deployment?

A **Deployment** is a higher-level object that manages ReplicaSets, and the ReplicaSets manage the Pods.

```
Deployment  →  ReplicaSet  →  Pods
```

### Key Features:

  * **Auto-Healing:** Same as RS (through its ReplicaSet).
  * **Rolling Updates:** Change the image version with zero downtime.
  * **Rollback:** Go back to an older version if something breaks.
  * **Scaling:** Increase or decrease replicas easily.

## 🛠️ Practical Steps

### Step 1: Check and explain

```bash
k get deploy
k explain deploy
```

Output: `No resources found in default namespace.` and `explain` shows `GROUP: apps`, `KIND: Deployment`, `VERSION: v1`.

### Step 2: Create the YAML file

```bash
vim deploy.yaml
```

This is the **Deployment** code (3 replicas of nginx):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```

### Step 3: Create the Deployment and verify

```bash
k apply -f deploy.yaml
k get deploy
k get rs
k get pods
```

Output:

```plaintext
deployment.apps/nginx-deployment created

NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           10s

NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-54fd4d6d4c   3         3         3       18s

NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-54fd4d6d4c-d6xjs   1/1     Running   0          24s
nginx-deployment-54fd4d6d4c-tsrjh   1/1     Running   0          24s
nginx-deployment-54fd4d6d4c-vj56k   1/1     Running   0          24s
```

One Deployment automatically created **1 ReplicaSet** and **3 Pods**.

### Step 4: Test Self-Healing (delete one Pod)

```bash
k delete pod nginx-deployment-54fd4d6d4c-d6xjs
k get pods
```

Output:

```plaintext
pod "nginx-deployment-54fd4d6d4c-d6xjs" deleted from default namespace

NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-54fd4d6d4c-tsrjh   1/1     Running   0          3m18s
nginx-deployment-54fd4d6d4c-vc5m9   1/1     Running   0          7s
nginx-deployment-54fd4d6d4c-vj56k   1/1     Running   0          3m18s
```

A new Pod (`vc5m9`, AGE 7s) was created automatically.

### Step 5: Cleanup

```bash
k delete deploy nginx-deployment
k get deploy
k get rs
k get pods
```

Output: `deployment.apps "nginx-deployment" deleted from default namespace`, then `No resources found in default namespace.` for deploy, rs and pods.

> If you type the name wrong (e.g. `ngnix-deployment`), you get `Error from server (NotFound)`. Check the spelling and run it again.

-----

## 🔍 Quick Comparison

| Feature | ReplicationController | ReplicaSet | Deployment |
| :--- | :--- | :--- | :--- |
| apiVersion | `v1` | `apps/v1` | `apps/v1` |
| Selector | Equality-based | `matchLabels` | `matchLabels` |
| Auto-healing | Yes | Yes | Yes |
| Rolling update / rollback | No | No | Yes |
| Used in real projects | No (legacy) | Rarely, directly | Yes (most common) |

-----

## ✅ Conclusion

We created a ReplicationController, a ReplicaSet and a Deployment, and saw that each one keeps the desired number of Pods running. A Deployment is the best choice in real projects because it manages ReplicaSets and adds rolling updates and rollback.
