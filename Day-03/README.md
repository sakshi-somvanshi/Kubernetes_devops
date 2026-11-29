-----

# Day 03: Kubernetes Services

**Name:** Sakshi Somvanshi

Welcome to Day 3! Today we will learn about one of the most important concepts in Kubernetes: **Services**. We will see how Services provide a stable networking layer for applications and learn the different types: `ClusterIP`, `NodePort`, `LoadBalancer`, and `ExternalName`.

-----

## Why Do We Need Services?

In Kubernetes, Pods are ephemeral. They can be created, destroyed, and rescheduled at any time. When a Pod is replaced, its IP address changes. This creates a problem: how can other Pods or external users reliably connect to it?

Services solve this by providing a stable abstraction layer.

  * **Stable Endpoint:** A Service gets a stable IP address and DNS name that does not change, even if the Pods behind it are replaced.
  * **Loose Coupling:** The frontend does not need to know the IP addresses of backend Pods. It just connects to the Service.
  * **Load Balancing:** A Service finds Pods that match its label selector and distributes network traffic among them.

-----

## Kubernetes Service Types

### 1. ClusterIP

This is the **default** Service type. It exposes the Service on an internal IP that is reachable only from *within* the cluster.

  * **Purpose:** Internal communication between components (e.g., a backend used by a frontend).
  * **Accessibility:** Internal only.

#### Example YAML: `backend-clusterip-service.yaml`

Traffic from port `80` is routed to `targetPort` `3000` on any Pod with the label `app: my-backend`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-backend-service
spec:
  type: ClusterIP
  selector:
    app: my-backend      # Selects Pods with this label
  ports:
    - protocol: TCP
      port: 80           # Port of the service inside the cluster
      targetPort: 3000   # Port the container is listening on
```

### 2. NodePort

This type exposes the application on a static port on every Node. Kubernetes allocates a port from the range **30000-32767**.

  * **Purpose:** External access during development/testing.
  * **Accessibility:** External, via `<NodeIP>:<NodePort>`.

#### Example YAML: `frontend-nodeport-service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-frontend-service
spec:
  type: NodePort
  selector:
    app: my-frontend
  ports:
    - protocol: TCP
      port: 80          # Port for internal cluster access
      targetPort: 80    # Port on the Nginx Pod
      # nodePort: 30080 # Optional: specify a port, or let K8s assign one
```

### 3. LoadBalancer

This is the standard way to expose a service to the internet. It builds on top of `NodePort` and `ClusterIP`. On a cloud provider (AWS, GCP, Azure), it creates an external load balancer with a public IP.

  * **Purpose:** A stable, public entry point to the application.
  * **Accessibility:** External, via a public IP address.

#### Example YAML: `frontend-loadbalancer-service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-frontend-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: my-frontend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

### 4. ExternalName

This type does not use selectors. It maps a Service to an external DNS name by returning a `CNAME` record.

  * **Purpose:** Let Pods access an external service (managed database, third-party API) using an internal DNS name.
  * **Accessibility:** Acts as an internal alias to an external service.

#### Example YAML: `external-db-service.yaml`

Pods can connect to `external-database-service` and will be redirected to `my.database.example.com`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-database-service
spec:
  type: ExternalName
  externalName: my.database.example.com
```

-----

## Architecture Example: Frontend - Backend - Database

```
  User
    |
(Internet)
    |
    v
[Load Balancer]  (Service: LoadBalancer for Frontend)
    |
    v
[Frontend Pods (Nginx)]
    |
    v
[Internal Service] (Service: ClusterIP for Backend)
    |
    v
[Backend Pods (Node.js)]
    |
    v
[External DNS] (Service: ExternalName for DB)
    |
    v
[External Database (e.g., AWS RDS)]
```

  * **User to Frontend:** The user reaches the app through the public IP of the **LoadBalancer** Service, which routes traffic to the Nginx Pods.
  * **Frontend to Backend:** Nginx sends requests to the **ClusterIP** Service name (e.g., `http://my-backend-service`). Kubernetes routes it to a healthy backend Pod.
  * **Backend to External DB:** The backend uses the **ExternalName** Service (`external-database-service`), which resolves to the real database endpoint.

-----

## Quick Comparison: Service Types

| Service Type | Accessibility | Common Use Case |
| :--- | :--- | :--- |
| **ClusterIP** | Cluster-internal only | Communication between microservices (backend, cache). |
| **NodePort** | External via `NodeIP:Port` | Quick external access for dev/testing. |
| **LoadBalancer** | External via public IP | Exposing production applications to the internet. |
| **ExternalName** | Internal alias for external | Connecting to external databases or APIs. |

-----

## Useful `kubectl` Commands

```bash
# List all services in the current namespace
kubectl get services
# or shorthand
kubectl get svc

# Detailed information about a service
kubectl describe service my-frontend-service

# Get the YAML definition of a service from the cluster
kubectl get svc my-backend-service -o yaml

# Quickly expose a deployment as a service (ClusterIP by default)
kubectl expose deployment my-frontend --port=80 --target-port=80

# Expose a deployment as a NodePort service
kubectl expose deployment my-frontend --type=NodePort --port=80 --target-port=80

# Documentation for Service specs
kubectl explain service.spec
```

-----

## Key Takeaways

  * **Services provide stable networking for ephemeral Pods.**
  * **`ClusterIP`** is for internal communication.
  * **`NodePort`** is for basic external access, mainly for development.
  * **`LoadBalancer`** is the standard for exposing production apps to the internet.
  * **`ExternalName`** gives an in-cluster alias for an external resource.
  * Services use **label selectors** to find the Pods they route traffic to.

-----

*Prepared by Sakshi Somvanshi*
