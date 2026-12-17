# Kubernetes: Beginner to 5-Year DevOps / SRE Engineer

> A structured, end-to-end Kubernetes learning path, practical operations handbook, troubleshooting playbook and interview guide—from first principles to production-level ownership.

**Audience:** Beginners, DevOps Engineers, Cloud Engineers, SREs, Platform Engineers and candidates preparing for roles asking for 3–5+ years of Kubernetes experience.

**Outcome:** Understand Kubernetes deeply enough to deploy applications, operate clusters, diagnose failures, secure workloads, manage releases, reason about reliability and explain production trade-offs in interviews.

### Animated request-flow visual

The animation below walks through a simplified request path and the role of Services, Pods, CoreDNS, CNI and the control plane.

![Animated Kubernetes request flow](./assets/kubernetes-request-flow.gif)


> **Important:** Reading this repository does not equal five years of production experience. Use it as a learning map and practical reference. Build the labs, troubleshoot deliberately, and be honest about what you have operated in production versus in a lab.

---

## How to use this repository

1. Follow the chapters in order. Do not start with Helm or advanced networking before understanding Pods, Services, scheduling and Linux/container fundamentals.
2. For each object, learn **what it is, why it exists, how it works, how to inspect it, how it fails and how to recover safely**.
3. Type commands yourself. Read the output; do not blindly copy commands into a production cluster.
4. Keep a lab journal: symptom → evidence → hypothesis → test → root cause → fix → verification → prevention.
5. Use disposable clusters for destructive experiments. Never test deletion, drain, network policy or storage changes on a production cluster without an approved plan.
6. Kubernetes changes over time. Check the documentation for the Kubernetes version and distribution you actually use.

## Table of contents

- [0. Prerequisites](#0-prerequisites)
- [1. What Kubernetes is and why it exists](#1-what-kubernetes-is-and-why-it-exists)
- [2. Containers and container fundamentals](#2-containers-and-container-fundamentals)
- [3. Kubernetes architecture](#3-kubernetes-architecture)
- [4. kubectl and cluster access](#4-kubectl-and-cluster-access)
- [5. Kubernetes YAML and API objects](#5-kubernetes-yaml-and-api-objects)
- [6. Pods](#6-pods)
- [7. Labels, selectors, annotations and namespaces](#7-labels-selectors-annotations-and-namespaces)
- [8. ReplicaSets and Deployments](#8-replicasets-and-deployments)
- [9. Services and service discovery](#9-services-and-service-discovery)
- [10. Kubernetes networking and CNI](#10-kubernetes-networking-and-cni)
- [11. DNS and CoreDNS](#11-dns-and-coredns)
- [12. Ingress and Gateway API](#12-ingress-and-gateway-api)
- [13. ConfigMaps, Secrets and configuration](#13-configmaps-secrets-and-configuration)
- [14. Requests, limits, QoS and resource management](#14-requests-limits-qos-and-resource-management)
- [15. Scheduling, affinity, taints and tolerations](#15-scheduling-affinity-taints-and-tolerations)
- [16. Health checks and probes](#16-health-checks-and-probes)
- [17. Storage, volumes, PV, PVC and CSI](#17-storage-volumes-pv-pvc-and-csi)
- [18. StatefulSets, DaemonSets and Jobs](#18-statefulsets-daemonsets-and-jobs)
- [19. Autoscaling](#19-autoscaling)
- [20. Rolling updates, rollback and deployment strategies](#20-rolling-updates-rollback-and-deployment-strategies)
- [21. Helm and package management](#21-helm-and-package-management)
- [22. Kustomize and environment overlays](#22-kustomize-and-environment-overlays)
- [23. Security and RBAC](#23-security-and-rbac)
- [24. NetworkPolicy and traffic security](#24-networkpolicy-and-traffic-security)
- [25. Cluster lifecycle, upgrades and node operations](#25-cluster-lifecycle-upgrades-and-node-operations)
- [26. Observability: logs, metrics, events and traces](#26-observability-logs-metrics-events-and-traces)
- [27. Troubleshooting methodology](#27-troubleshooting-methodology)
- [28. Common Kubernetes errors and solutions](#28-common-kubernetes-errors-and-solutions)
- [29. Production operations and reliability](#29-production-operations-and-reliability)
- [30. Managed Kubernetes and cloud integrations](#30-managed-kubernetes-and-cloud-integrations)
- [31. GitOps and CI/CD](#31-gitops-and-cicd)
- [32. Advanced and ecosystem topics](#32-advanced-and-ecosystem-topics)
- [33. Hands-on projects](#33-hands-on-projects)
- [34. Five-year interview scenarios](#34-five-year-interview-scenarios)
- [35. Readiness checklist](#35-readiness-checklist)
- [36. Command quick reference](#36-command-quick-reference)
- [37. Official documentation and learning links](#37-official-documentation-and-learning-links)

---

## 0. Prerequisites

You can begin as a beginner, but a DevOps engineer aiming at 4–5-year roles must build the foundations below.

### Linux

Know:
- Processes, signals, services and systemd.
- Filesystems, permissions, users and groups.
- CPU, memory, disk, file descriptors and process limits.
- `ps`, `top`, `free`, `df`, `du`, `journalctl`, `systemctl`, `dmesg`.
- Linux networking: interfaces, routes, DNS, sockets, ports and firewalls.
- Namespaces and cgroups at a conceptual and operational level.

### Networking

Know:
- IP addressing, CIDR, subnetting and routing.
- TCP vs UDP, ports, connection states and timeouts.
- DNS resolution, A/AAAA/CNAME records, TTL and CoreDNS.
- HTTP/HTTPS, TLS certificates, SNI and reverse proxies.
- NAT, load balancers, firewalls and packet flow.

### Containers

Know:
- Image vs container.
- Registry, tag and digest.
- Layers, entrypoint, command, environment variables and volumes.
- Container ports vs host ports.
- Container runtime and OCI image/runtime concepts.
- Basic Docker/Podman commands.

Useful references:
- [Linux man-pages](https://man7.org/linux/man-pages/)
- [Docker Get Started](https://docs.docker.com/get-started/)
- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)

---

## 1. What Kubernetes is and why it exists

Kubernetes (often abbreviated **K8s**) is an open-source platform for orchestrating containerised workloads. It provides declarative APIs and controllers to manage applications across a cluster of machines.

### Problems Kubernetes helps solve

- Running application containers across multiple machines.
- Restarting or replacing failed workloads.
- Maintaining a desired number of application replicas.
- Service discovery and load distribution.
- Rolling out new application versions and rolling back.
- Attaching persistent storage.
- Managing configuration and secrets.
- Scheduling workloads based on resources and constraints.
- Scaling workloads and integrating with cloud infrastructure.

### Declarative vs imperative

**Imperative:** Tell the system the action to perform.

```bash
kubectl create deployment web --image=nginx
```

**Declarative:** Describe the desired state in a manifest and let Kubernetes reconcile actual state towards it.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

```bash
kubectl apply -f deployment.yaml
kubectl get deployment web
```

### Desired state and reconciliation

You declare the desired state. Controllers continuously observe current state and take actions to move it towards the desired state.

Example:
- Desired replicas: 3.
- Current replicas: 2.
- Deployment/ReplicaSet controllers arrange for another Pod to be created.

Kubernetes is not a magic self-healing system: it can recreate a failed container or Pod, but it cannot automatically fix every application bug, bad configuration, unavailable dependency or broken network path.

Read: [Kubernetes – Overview](https://kubernetes.io/docs/concepts/overview/)

---

## 2. Containers and container fundamentals

Kubernetes orchestrates containers; it does not replace the container runtime or build your application image.

### Image vs container

- **Image:** immutable template/package containing application files, runtime dependencies and metadata.
- **Container:** running instance created from an image.
- **Registry:** stores and distributes images.
- **Tag:** human-readable reference that can move to another image.
- **Digest:** content-addressed immutable image identifier.
- **Container runtime:** software responsible for starting and managing containers.

### Image lifecycle

1. Build image from a Dockerfile or other build system.
2. Test and scan the image.
3. Tag it.
4. Push it to a registry.
5. Reference it in a Pod workload.
6. Node runtime pulls image if not already available.
7. Runtime starts the container.

### Dockerfile basics

```dockerfile
FROM nginx:1.27
COPY ./site/ /usr/share/nginx/html/
EXPOSE 80
```

`EXPOSE` documents a port; it does not publish a host port or create a Kubernetes Service.

### Container commands

```bash
docker images
docker ps -a
docker build -t my-web:v1 .
docker run --rm -p 8080:80 my-web:v1
docker logs <container>
docker exec -it <container> sh
docker inspect <container>
```

### Container concepts to understand

- PID, mount, network, IPC and user namespaces.
- cgroups for resource accounting and limits.
- Read-only image layers and writable container layer.
- Entrypoint vs command.
- PID 1 and signal handling.
- Graceful shutdown and SIGTERM.
- Exit codes and restart behaviour.
- Multi-stage builds.
- Non-root execution.
- Image scanning, SBOMs and image signing.
- Image pull policies and digest pinning.

**Interview distinction:** A Kubernetes Pod is not the same thing as a container. A Pod is the smallest Kubernetes deployable unit and can contain one or more tightly coupled containers sharing network identity and volumes.

Read: [Docker image documentation](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/) · [OCI](https://opencontainers.org/)

---

## 3. Kubernetes architecture

A Kubernetes cluster contains a **control plane** and one or more **worker nodes**. In managed Kubernetes, the provider manages some or all control-plane components.

### Architecture overview

![Kubernetes architecture](https://kubernetes.io/images/docs/kubernetes-cluster-architecture.svg)

### Control plane components

| Component | Responsibility |
|---|---|
| kube-apiserver | Exposes Kubernetes API; validates and processes API requests |
| etcd | Consistent key-value store holding cluster state |
| kube-scheduler | Selects a suitable node for unscheduled Pods |
| kube-controller-manager | Runs built-in controllers that reconcile desired and actual state |
| cloud-controller-manager | Integrates Kubernetes with cloud provider APIs where used |

### Worker node components

| Component | Responsibility |
|---|---|
| kubelet | Node agent; ensures assigned Pods/containers are running as specified |
| container runtime | Runs containers (commonly containerd or CRI-O) |
| kube-proxy | Common Service networking implementation; may be replaced or omitted by some dataplanes |
| CNI plugin | Provides Pod networking; implementation depends on cluster distribution |

### API request flow

When you run:

```bash
kubectl apply -f deployment.yaml
```

A simplified flow:
1. `kubectl` reads kubeconfig and sends an API request.
2. API server authenticates and authorises the request, then runs admission processing and validation.
3. The object is persisted to etcd.
4. Controllers observe the new desired state.
5. Deployment controller creates/updates a ReplicaSet.
6. ReplicaSet controller creates Pods.
7. Scheduler assigns unscheduled Pods to nodes.
8. Kubelet on each selected node observes its assigned Pod.
9. Runtime pulls image and starts containers; CNI configures networking and volumes are mounted as needed.
10. Readiness and status are reported back through the API.

This is a simplified sequence. Controllers and node components operate asynchronously and continuously.

### Control plane vs data plane

- **Control plane:** API, state, scheduling and reconciliation.
- **Data plane:** nodes and networking components that run and forward workload traffic.

### etcd essentials

Understand:
- etcd stores Kubernetes API state.
- Quorum and failure tolerance in an etcd cluster.
- Backup and restore.
- Encryption at rest (depending on cluster configuration).
- Why direct manual edits to etcd are dangerous.
- API server availability vs etcd availability.

Read:
- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
- [etcd documentation](https://etcd.io/docs/)
- [Kubernetes cluster architecture](https://kubernetes.io/docs/concepts/architecture/)

---

## 4. kubectl and cluster access

`kubectl` is the command-line client for the Kubernetes API.

### kubeconfig

A kubeconfig typically contains:
- Clusters: API server endpoints and certificate data.
- Users: credentials/authentication configuration.
- Contexts: combination of cluster, user and optional namespace.
- Current context: context selected by default.

```bash
kubectl config view
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <context>
kubectl config set-context --current --namespace=<namespace>
```

Protect kubeconfig files: they may contain credentials or references to credential plugins. Do not commit secrets to Git.

### Essential commands

```bash
kubectl version
kubectl cluster-info
kubectl get nodes
kubectl get pods -A
kubectl get all -A
kubectl get deployments -A
kubectl get services -A
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace>
kubectl explain pod.spec
```

### Output and filtering

```bash
kubectl get pods -o wide
kubectl get pods -o yaml
kubectl get pods --show-labels
kubectl get pods -l app=api
kubectl get pods --field-selector=status.phase=Running
kubectl get pods -A -o json
```

### Namespaces and default namespace

If you omit `-n`, kubectl uses the namespace configured in the current context, usually `default`.

```bash
kubectl get pods -n production
kubectl get pods -A
```

### Safe habits

- Confirm `kubectl config current-context` before changing anything.
- Use explicit namespaces.
- Inspect before deleting or applying.
- Review diffs and rollout status.
- Prefer declarative manifests and version control.
- Avoid storing credentials in shell history or Git.
- Use RBAC-limited identities, not cluster-admin for routine work.

Read: [kubectl reference](https://kubernetes.io/docs/reference/kubectl/) · [Configure access to multiple clusters](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)

---

## 5. Kubernetes YAML and API objects

Kubernetes resources are API objects. A typical manifest contains:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-app
  namespace: default
  labels:
    app: sample-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: sample-app
  template:
    metadata:
      labels:
        app: sample-app
    spec:
      containers:
        - name: app
          image: nginx:1.27
          ports:
            - name: http
              containerPort: 80
```

### Four common top-level fields

| Field | Purpose |
|---|---|
| `apiVersion` | API group/version for the object |
| `kind` | Resource kind |
| `metadata` | Name, namespace, labels, annotations |
| `spec` | Desired configuration (for most resources) |

`status` is generally populated by Kubernetes to report observed state. Do not normally hand-edit status.

### API groups and versions

Examples:
- Core API: `v1` (Pod, Service, ConfigMap, Secret, Namespace).
- Apps: `apps/v1` (Deployment, ReplicaSet, StatefulSet, DaemonSet).
- Batch: `batch/v1` (Job, CronJob).
- Networking: `networking.k8s.io/v1` (Ingress, NetworkPolicy).
- Autoscaling: `autoscaling/v2` (HorizontalPodAutoscaler).
- Storage: `storage.k8s.io/v1` (StorageClass).

Check supported APIs in your cluster:

```bash
kubectl api-versions
kubectl api-resources
kubectl explain deployment
kubectl explain deployment.spec
kubectl explain pod.spec.containers
```

### Validate before applying

```bash
kubectl apply --dry-run=client -f app.yaml
kubectl apply --dry-run=server -f app.yaml
kubectl diff -f app.yaml
kubectl apply -f app.yaml
```

Server-side dry run is useful because it asks the API server to validate/admit the object without persisting it. It can still depend on cluster configuration and admission webhooks.

### Imperative generation for learning

```bash
kubectl create deployment web --image=nginx --dry-run=client -o yaml
kubectl expose deployment web --port=80 --target-port=80 --dry-run=client -o yaml
```

Generate YAML to learn structure, then maintain reviewed manifests in Git.

Read: [Kubernetes API concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/) · [Object management](https://kubernetes.io/docs/concepts/overview/working-with-objects/object-management/)

---

## 6. Pods

A Pod is the smallest deployable unit in Kubernetes. It wraps one or more containers that share a network namespace, IP address and configured volumes.

### Why Pods exist

- Containers that must be co-located can share localhost and storage.
- Kubernetes schedules and manages the Pod as a unit.
- A Pod is generally replaceable; do not rely on its IP or identity remaining stable.

### Single-container Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

```bash
kubectl apply -f pod.yaml
kubectl get pod nginx-pod -o wide
kubectl describe pod nginx-pod
kubectl logs nginx-pod
```

### Multi-container Pod patterns

- **Sidecar:** helper container alongside main application (e.g. proxy, log shipper; native sidecar support is version-dependent).
- **Init container:** runs to completion before application containers start.
- **Ambassador/adaptor:** design patterns for proxying or adapting interfaces.

### Init container example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-example
spec:
  initContainers:
    - name: wait
      image: busybox:1.36
      command: ["sh", "-c", "echo init complete"]
  containers:
    - name: app
      image: nginx:1.27
```

### Pod lifecycle and phases

Common phases:
- `Pending`: accepted but not fully running; may be waiting for scheduling, image pull, volumes or setup.
- `Running`: bound to a node and at least one container is running or starting/restarting.
- `Succeeded`: all containers completed successfully.
- `Failed`: all containers terminated and at least one failed.
- `Unknown`: state could not be obtained, often due to node communication issues.

A container's state (`Waiting`, `Running`, `Terminated`) is distinct from the Pod phase.

### Pod restart policy

`Always`, `OnFailure`, `Never` (for Pod spec). Workload controllers commonly use `Always` for long-running application Pods. Jobs typically use `OnFailure` or `Never`.

### Debugging a Pod

```bash
kubectl get pod <pod> -o wide
kubectl describe pod <pod>
kubectl logs <pod> -c <container>
kubectl logs <pod> -c <container> --previous
kubectl exec -it <pod> -c <container> -- sh
kubectl get events --sort-by=.metadata.creationTimestamp
```

Read: [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)

---

## 7. Labels, selectors, annotations and namespaces

### Labels

Labels are key/value metadata used to organise and select resources.

```yaml
metadata:
  labels:
    app: payments
    environment: production
    tier: backend
```

### Selectors

A selector identifies resources by labels. Services and workload controllers use selectors to associate Pods.

Common selector forms:
- `matchLabels`
- `matchExpressions` with `In`, `NotIn`, `Exists`, `DoesNotExist`

**Critical:** A Deployment's selector must match the labels on its Pod template. Selectors are generally immutable for an existing Deployment.

### Annotations

Annotations store non-identifying metadata such as build information, external tool metadata or configuration consumed by controllers. They are not intended as a primary selection mechanism.

### Namespaces

Namespaces provide a scope for namespaced objects and a way to organise teams/environments. They are not, by themselves, a strong security boundary.

Common namespaces:
- `default`
- `kube-system`
- `kube-public`
- `kube-node-lease`

```bash
kubectl get namespaces
kubectl create namespace dev
kubectl get pods -n dev
```

Understand namespace-scoped vs cluster-scoped resources. Nodes, PersistentVolumes and StorageClasses are cluster-scoped; Pods and Deployments are namespaced.

Read: [Labels and selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) · [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)

---

## 8. ReplicaSets and Deployments

### ReplicaSet

A ReplicaSet maintains a stable number of matching Pod replicas. In normal application management, you usually create a Deployment rather than a ReplicaSet directly.

### Deployment

A Deployment manages ReplicaSets and provides declarative updates for stateless applications.

It supports:
- Desired replica count.
- Rolling updates.
- Revision history and rollback.
- Pausing/resuming rollouts.
- Progress deadlines and rollout status.

### Deployment example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - containerPort: 80
```

### Useful commands

```bash
kubectl get deployments
kubectl describe deployment web
kubectl get replicasets
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
kubectl rollout restart deployment/web
kubectl scale deployment/web --replicas=5
```

### Rolling update concepts

- `maxSurge`: maximum extra Pods above desired replicas during rollout.
- `maxUnavailable`: maximum Pods allowed to be unavailable during rollout.
- Readiness determines whether a Pod is considered ready for Service traffic.
- A rollout can stall because of image pull errors, failed probes, quota, scheduling, admission or application startup.

Do not assume `rollout undo` can reverse database schema changes or external side effects. Application/database compatibility must be designed.

Read: [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

---

## 9. Services and service discovery

Pods are ephemeral and their IPs can change. A Service provides a stable virtual endpoint for a group of selected Pods.

### Service types

| Type | Purpose |
|---|---|
| ClusterIP | Stable internal virtual IP; default type |
| NodePort | Exposes a port on each node (within configured range) |
| LoadBalancer | Integrates with a load-balancer implementation/provider |
| ExternalName | DNS CNAME-style mapping to an external name |

### ClusterIP example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

- `port`: port exposed by the Service.
- `targetPort`: port on the selected Pod.
- `nodePort`: port opened on nodes for NodePort/LoadBalancer Service types where applicable.

### Service traffic flow

Client Pod → Service virtual IP/DNS name → selected endpoint → Pod IP and target port.

EndpointSlices hold endpoint information for Services. Check them when a Service exists but has no backends.

```bash
kubectl get svc
kubectl describe svc web
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl get pods -l app=web --show-labels
```

### Headless Service

Set `clusterIP: None`. Kubernetes does not allocate a normal virtual IP; DNS can return endpoint addresses directly. Common with StatefulSets and peer discovery.

### ExternalName

Maps a Service name to an external DNS name using CNAME-style DNS behaviour. It does not proxy traffic or create endpoints in the same way as a selector-based Service.

Read: [Services](https://kubernetes.io/docs/concepts/services-networking/service/)

---

## 10. Kubernetes networking and CNI

### Core network model

Kubernetes networking is implemented by the cluster's networking solution. At a high level:
- Each Pod has its own IP.
- Containers in the same Pod share the Pod network namespace.
- Pod-to-Pod communication is provided by the cluster network implementation.
- Services provide stable virtual access to backend Pods.
- CNI plugins configure Pod network interfaces and connectivity.

### CNI

Container Network Interface is a specification and plugin ecosystem for configuring container networking. Examples of networking solutions include Calico, Cilium, Flannel and cloud-provider-specific CNIs.

Learn:
- Pod IP allocation.
- Routes between nodes.
- Overlay vs routed networking.
- Encapsulation (e.g. VXLAN) vs native routing.
- IPAM and Pod CIDR allocation.
- NetworkPolicy enforcement.
- eBPF dataplanes at a conceptual level.
- MTU and fragmentation.
- Node-to-node connectivity.

### kube-proxy and Service dataplane

kube-proxy commonly programs node networking rules for Service virtual IPs, using iptables or IPVS depending on configuration/version. Some CNIs and dataplanes replace kube-proxy functionality. Understand the cluster's actual implementation before troubleshooting rules.

### Traffic paths to draw

1. Pod → Pod on same node.
2. Pod → Pod on different nodes.
3. Pod → ClusterIP Service → endpoint Pod.
4. Node → Pod.
5. Pod → external destination.
6. External client → load balancer → Service/Pod.

### Network troubleshooting

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get daemonsets -n kube-system
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

On nodes, inspect routes, interfaces, CNI agent logs, firewall rules and packet captures. Use the networking vendor's diagnostic commands for the CNI actually installed.

Read: [Cluster networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/) · [CNI specification](https://github.com/containernetworking/cni)

---

## 11. DNS and CoreDNS

### Kubernetes DNS

CoreDNS commonly provides cluster DNS. A Service named `api` in namespace `payments` can typically be resolved as:

```text
api.payments.svc.cluster.local
```

The cluster domain may be configured differently.

### Understand

- Pod `/etc/resolv.conf`.
- `dnsPolicy`: `ClusterFirst`, `Default`, `ClusterFirstWithHostNet`, `None`.
- `dnsConfig`.
- Service and Pod DNS records.
- Headless Service DNS behaviour.
- Search domains and `ndots`.
- CoreDNS Deployment and Service.
- CoreDNS Corefile and forwarding.
- DNS caching, scaling and resource limits.
- Private DNS and external upstream resolvers.

### Troubleshooting

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl get svc -n kube-system
kubectl logs -n kube-system deploy/coredns
kubectl exec -it <pod> -- cat /etc/resolv.conf
kubectl exec -it <pod> -- nslookup kubernetes.default
kubectl exec -it <pod> -- nslookup api.payments.svc.cluster.local
```

If the diagnostic image does not contain `nslookup`, use a temporary approved debug image or another available resolver tool.

Investigate:
1. Is CoreDNS running and ready?
2. Can the Pod reach the cluster DNS Service IP?
3. Does the Service have endpoints?
4. Is the requested name/namespace correct?
5. Is the CoreDNS configuration forwarding correctly?
6. Are NetworkPolicies/firewalls blocking DNS over UDP/TCP 53?
7. Are upstream DNS servers reachable?
8. Is the issue caching or negative caching?

Read: [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)

---

## 12. Ingress and Gateway API

### Ingress

Ingress is an API object for HTTP/HTTPS routing into a cluster. An Ingress resource does **nothing by itself** without an Ingress controller.

Common controller implementations include NGINX Ingress, cloud-provider controllers and other gateway implementations. Check controller-specific annotations and supported features.

Understand:
- Host-based routing.
- Path-based routing.
- TLS termination and certificates.
- Default backend.
- IngressClass.
- Controller Service and external load balancer.
- Health checks and upstream timeouts.
- Controller logs and generated configuration.

### Gateway API

Gateway API is a newer, role-oriented set of APIs for traffic management. Common resources include GatewayClass, Gateway, HTTPRoute and related route types. Support depends on the implementation and version.

### Troubleshooting ingress

```bash
kubectl get ingress -A
kubectl describe ingress <name> -n <namespace>
kubectl get ingressclass
kubectl get pods,svc -n <controller-namespace>
kubectl logs deploy/<controller> -n <controller-namespace>
```

Check DNS → external load balancer → listener/TLS → ingress/gateway controller → route rule → Service → EndpointSlice → Pod readiness/listener.

Read: [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) · [Gateway API](https://gateway-api.sigs.k8s.io/)

---

## 13. ConfigMaps, Secrets and configuration

### ConfigMap

Stores non-confidential configuration as key/value data or files.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_MODE: "production"
  LOG_LEVEL: "info"
```

### Secret

Stores sensitive configuration such as passwords, tokens and certificates.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
stringData:
  DB_USERNAME: appuser
  DB_PASSWORD: replace-with-secret-value
```

**Security warning:** Kubernetes Secret data is base64-encoded, not encrypted merely because it is base64. Protect Secrets with RBAC, encryption at rest, restricted access, audit controls and preferably an external secret-management integration where appropriate. Do not commit real credentials to Git or paste them into tickets/logs.

### Consume configuration

Environment variables:

```yaml
envFrom:
  - configMapRef:
      name: app-config
  - secretRef:
      name: app-secret
```

Volume mounts can expose ConfigMap/Secret keys as files. Environment variables generally do not update in a running process when the ConfigMap/Secret changes; projected volume updates are eventual and application reload behaviour is still required.

### External secret integration

Understand the design and trade-offs for:
- AWS Secrets Manager / Systems Manager Parameter Store.
- Azure Key Vault.
- Google Secret Manager.
- External Secrets Operator.
- Secrets Store CSI Driver.
- Vault.

Know workload identity/IRSA or equivalent cloud identity integration rather than baking cloud access keys into container images.

Read: [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) · [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) · [Secret good practices](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)

---

## 14. Requests, limits, QoS and resource management

### Requests vs limits

- **CPU request:** scheduling reservation/weight used by scheduler; CPU is compressible.
- **CPU limit:** maximum CPU time rate enforced through throttling.
- **Memory request:** used for scheduling decisions.
- **Memory limit:** memory cgroup boundary; exceeding it can result in OOM kill.

Example:

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "1"
    memory: "512Mi"
```

`250m` CPU means one quarter of a CPU core in Kubernetes quantity notation.

### QoS classes

- **Guaranteed:** every container has CPU and memory requests equal to limits (and the relevant requirements are met).
- **Burstable:** requests/limits are specified but do not meet Guaranteed criteria.
- **BestEffort:** no CPU or memory requests/limits are set.

QoS influences eviction behaviour under node resource pressure; it is not a guarantee that an application cannot be killed.

### Resource pressure

Know:
- CPU throttling.
- OOMKilled.
- Node memory/disk/PID pressure.
- Eviction thresholds.
- Requests too low/high.
- Overcommitment and bin packing.
- ResourceQuota and LimitRange.
- Ephemeral storage requests/limits.
- Huge pages and extended resources at a conceptual level.

### Commands

```bash
kubectl top nodes
kubectl top pods -A
kubectl describe node <node>
kubectl describe pod <pod>
kubectl get resourcequota -A
kubectl get limitrange -A
```

Metrics Server is commonly required for `kubectl top`; it is not a full historical monitoring system.

Read: [Resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) · [Node pressure eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)

---

## 15. Scheduling, affinity, taints and tolerations

The scheduler assigns unscheduled Pods to suitable nodes based on resource requests, constraints and policies.

### Scheduling concepts

- Resource requests and node allocatable capacity.
- Node selectors.
- Node affinity and anti-affinity.
- Pod affinity and anti-affinity.
- Taints and tolerations.
- Topology spread constraints.
- PriorityClass and preemption.
- Pod scheduling gates (where used).
- Volume topology and storage constraints.
- Scheduler profiles and custom schedulers (advanced).

### Node selector

```yaml
spec:
  nodeSelector:
    workload: general
```

### Taints and tolerations

A taint repels Pods unless they have a matching toleration. A toleration permits scheduling; it does not force the Pod onto that node.

Taint effects:
- `NoSchedule`
- `PreferNoSchedule`
- `NoExecute`

### Affinity

Use node affinity to constrain/attract Pods to nodes based on labels. Use pod affinity/anti-affinity to co-locate or separate workloads. Use topology spread constraints to distribute replicas across zones/nodes.

### Troubleshooting Pending Pods

```bash
kubectl describe pod <pod>
kubectl get nodes --show-labels
kubectl describe node <node>
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Look for insufficient CPU/memory, taints, missing tolerations, affinity mismatch, topology constraints, unbound PVCs, node selectors, quota or admission failures.

Read: [Assign Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) · [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)

---

## 16. Health checks and probes

Kubernetes supports three main probe types.

| Probe | What it checks | Failure behaviour |
|---|---|---|
| Startup | Has the application started? | Container is restarted after configured failure threshold |
| Liveness | Is the container still alive/healthy enough to continue? | Container is restarted after configured failure threshold |
| Readiness | Should this Pod receive Service traffic? | Pod is marked not ready; it is removed from ready Service endpoints |

### Example

```yaml
startupProbe:
  httpGet:
    path: /health/startup
    port: 8080
  periodSeconds: 5
  failureThreshold: 30

livenessProbe:
  httpGet:
    path: /health/live
    port: 8080
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  periodSeconds: 5
  failureThreshold: 3
```

Probe mechanisms include HTTP GET, TCP socket, exec and (where supported) gRPC probes.

### Common probe mistakes

- Liveness endpoint checks a downstream database: transient DB failure restarts every application Pod.
- Startup probe too aggressive for a slow-starting app.
- Readiness probe returns success before the app can serve real requests.
- Probe path/port mismatch.
- Exec probe is expensive or depends on a binary missing from a minimal image.
- Liveness and readiness are treated as interchangeable.

**Good design:** Liveness should detect a process that cannot recover by itself. Readiness should reflect whether the instance can currently serve traffic. Startup should protect slow initialisation.

Read: [Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)

---

## 17. Storage, volumes, PV, PVC and CSI

### Volumes

A Pod volume provides storage to containers. Its lifecycle and durability depend on the volume type.

Understand:
- `emptyDir`: temporary Pod-scoped storage; removed when Pod is removed from the node.
- `hostPath`: mounts a host path; carries security and portability risks.
- ConfigMap/Secret volumes.
- PersistentVolume (PV).
- PersistentVolumeClaim (PVC).
- StorageClass.
- CSI (Container Storage Interface) drivers.
- Access modes and volume modes.
- Reclaim policy.
- Volume snapshots and expansion (driver/platform-dependent).
- Stateful workload backup/restore.

### PV and PVC relationship

- PV represents a storage resource.
- PVC is a request for storage by a workload.
- StorageClass can dynamically provision volumes.
- Binding connects a PVC to a suitable PV.

### PVC example

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: standard
```

### Access modes

- `ReadWriteOnce` (RWO): read-write mount by a single node; multiple Pods on that same node may be able to use it depending on driver.
- `ReadOnlyMany` (ROX): read-only from many nodes, if supported.
- `ReadWriteMany` (RWX): read-write from many nodes, if supported.
- `ReadWriteOncePod` (RWOP): read-write mounted by a single Pod, where supported.

Access mode semantics are not a generic guarantee of application-level file locking or simultaneous writer safety.

### Reclaim policies

- `Retain`: preserve underlying storage after claim release; manual reclamation is required.
- `Delete`: delete the PV and backing storage where provisioner supports it.
- `Recycle`: deprecated/removed for modern use; do not design new systems around it.

### Storage troubleshooting

```bash
kubectl get pv
kubectl get pvc -A
kubectl describe pvc <claim> -n <namespace>
kubectl get storageclass
kubectl describe pod <pod>
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Investigate missing StorageClass, provisioner errors, zone topology, access mode, capacity, CSI controller/node plugin, attachment limits, filesystem errors, mount failures and cloud IAM permissions.

Read: [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/) · [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) · [CSI](https://kubernetes-csi.github.io/docs/)

---

## 18. StatefulSets, DaemonSets and Jobs

### StatefulSet

For workloads needing stable identities and/or stable storage association.

Features:
- Stable ordinal Pod identity.
- Predictable Pod naming and network identity with governing Service.
- Ordered deployment/scaling behaviour by default (can be configured).
- PVC templates for per-Pod storage.

Common uses: databases and clustered systems that need stable identity. StatefulSet does not automatically make a database highly available; application-level replication, quorum, backups and recovery remain necessary.

### DaemonSet

Ensures a Pod runs on all or selected nodes. Common uses:
- Log agents.
- Node monitoring agents.
- CNI components.
- Storage/network node plugins.

### Job

Runs Pods to completion for finite work.

### CronJob

Creates Jobs on a schedule. Understand schedule, concurrency policy, starting deadline, job history and missed schedules. CronJob scheduling is approximate; design jobs to be idempotent.

Read:
- [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [DaemonSets](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
- [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
- [CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)

---

## 19. Autoscaling

### Horizontal Pod Autoscaler (HPA)

Adjusts replica count based on observed metrics such as CPU, memory or custom/external metrics.

Understand:
- Metrics Server for resource metrics.
- `autoscaling/v2`.
- CPU utilisation relative to requests.
- Scaling behaviour and stabilisation windows.
- Custom/external metrics adapters.
- Why HPA cannot scale correctly when metrics are missing or requests are not configured appropriately.

### Vertical Pod Autoscaler (VPA)

Recommends or adjusts container resource requests (and, depending on mode, can evict/recreate Pods to apply changes). Availability and behaviour depend on installation/configuration. HPA and VPA need careful coordination when both influence CPU/memory.

### Cluster Autoscaler / node autoscaling

Adds or removes nodes based on unschedulable Pods and utilisation/constraints. Cloud provider and cluster implementation matter. Understand:
- Pending Pods trigger scale-up when capacity/constraints warrant it.
- Scale-down requires safe eviction and respect for disruption constraints.
- PodDisruptionBudgets can affect voluntary evictions.
- DaemonSet overhead, local storage, affinity and topology can prevent scale-down.

### KEDA

Event-driven autoscaling framework often used for queue depth and external event sources. Understand its role and operational dependencies.

### Commands

```bash
kubectl get hpa -A
kubectl describe hpa <name>
kubectl top pods -A
kubectl get nodes
```

Read: [HPA](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) · [VPA](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler) · [Cluster Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler) · [KEDA](https://keda.sh/docs/)

---

## 20. Rolling updates, rollback and deployment strategies

### Rolling update

Gradually replaces old Pods with new Pods according to Deployment strategy settings.

### Recreate

Terminates old Pods before creating new ones. Can cause downtime; may be required for applications that cannot run multiple versions concurrently.

### Blue/Green

Two environments/versions exist. Traffic is switched from old to new after validation. Requires capacity and a reliable traffic-switching mechanism.

### Canary

A small percentage of traffic is routed to a new version, then increased based on metrics and validation. Often requires a service mesh, gateway or progressive delivery controller.

### Rollback

```bash
kubectl rollout history deployment/app
kubectl rollout undo deployment/app
kubectl rollout status deployment/app
```

A rollback restores a prior workload template revision; it does not automatically undo database migrations, messages already emitted, external API side effects or persistent data changes.

### Safe release checklist

- Immutable image tag/digest.
- Manifest rendered and validated.
- Resource requests/limits reviewed.
- Probes and graceful shutdown configured.
- Backward-compatible database migration plan.
- Rollout strategy and capacity checked.
- Monitoring/alerts available.
- Rollback tested and feasible.
- Post-deploy smoke tests performed.

Read: [Deployment strategies](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

---

## 21. Helm and package management

Helm is a package manager for Kubernetes. A Helm chart packages templates, default values and metadata for Kubernetes resources.

### Key terminology

- Chart: package definition.
- Release: installed instance of a chart.
- Repository/OCI registry: chart distribution location.
- `Chart.yaml`: chart metadata.
- `values.yaml`: default values.
- `templates/`: Kubernetes templates.
- `values.schema.json`: optional schema for values validation.
- Hooks: lifecycle hooks for install/upgrade/delete operations.

### Common commands

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo nginx
helm show values <chart>
helm install my-release <chart> -f values.yaml
helm list -A
helm status my-release
helm get values my-release
helm get manifest my-release
helm upgrade my-release <chart> -f values.yaml
helm rollback my-release <revision>
helm uninstall my-release
```

### Template workflow

```bash
helm lint ./chart
helm template my-release ./chart -f values.yaml
helm upgrade --install my-release ./chart -f values.yaml --dry-run
```

Use the dry-run options supported by your Helm version and chart. Be aware that rendered output can contain sensitive values.

### Helm production concerns

- Pin chart versions and image digests/tags.
- Review rendered manifests before deployment.
- Keep environment values separate and reviewed.
- Understand upgrade hooks and CRD lifecycle limitations.
- Avoid secrets in plain values files or CI logs.
- Test chart upgrades and rollback behaviour.
- Track release history and ownership.

Read: [Helm documentation](https://helm.sh/docs/)

---

## 22. Kustomize and environment overlays

Kustomize customises Kubernetes YAML without a general-purpose template language.

### Concepts

- `kustomization.yaml`
- Resources
- Bases and overlays
- Patches
- ConfigMap/Secret generators
- Image transformations
- Namespace and common labels

### Example structure

```text
k8s/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml
    └── prod/
        └── kustomization.yaml
```

### Commands

```bash
kubectl kustomize k8s/overlays/dev
kubectl apply -k k8s/overlays/dev
kubectl diff -k k8s/overlays/prod
```

Use Kustomize when you want structured overlays/patches without Helm templating. Teams may use both for different purposes.

Read: [Kustomize documentation](https://kubectl.docs.kubernetes.io/guides/introduction/kustomize/)

---

## 23. Security and RBAC

Kubernetes security spans identity, API access, workloads, images, nodes, network and secrets.

### Authentication, authorisation and admission

- **Authentication:** Who are you?
- **Authorisation:** Are you allowed to perform this action?
- **Admission:** Should this API object be accepted or mutated according to cluster policy?

### RBAC

Role-Based Access Control uses:
- Role: namespace-scoped permissions.
- ClusterRole: cluster-scoped or reusable permissions.
- RoleBinding: binds a Role/ClusterRole to subjects within a namespace.
- ClusterRoleBinding: binds a ClusterRole across the cluster.

### Example Role

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

### Example RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: dev
subjects:
  - kind: User
    name: developer
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### Test permissions

```bash
kubectl auth can-i get pods -n dev
kubectl auth can-i delete deployments -n prod
kubectl auth can-i --list -n dev
```

### ServiceAccounts

Pods use ServiceAccounts to identify workloads to the Kubernetes API. Understand:
- Default ServiceAccount behaviour.
- Dedicated ServiceAccounts per workload.
- Token projection and rotation.
- `automountServiceAccountToken`.
- RBAC binding.
- Cloud workload identity integrations (IRSA, Azure Workload Identity, GKE Workload Identity).

### Workload security

- Run as non-root where possible.
- Drop Linux capabilities.
- Use seccomp and AppArmor/SELinux where supported.
- Read-only root filesystem where feasible.
- Set resource requests/limits.
- Restrict privilege escalation.
- Avoid privileged containers and hostPath unless justified.
- Use Pod Security Standards (Privileged, Baseline, Restricted) and admission enforcement.
- Scan images and use trusted registries.
- Pin images by digest for stronger reproducibility.
- Apply least privilege to Secrets and API access.

### Admission policy

Know validating/mutating admission webhooks and policy engines such as Kyverno and Gatekeeper/OPA. Understand failure policies and webhook availability: a misconfigured fail-closed webhook can block API operations.

Read:
- [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Security checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)

---

## 24. NetworkPolicy and traffic security

NetworkPolicy controls Pod traffic when the installed network plugin implements it.

Understand:
- Ingress and egress rules.
- Pod selectors and namespace selectors.
- `ipBlock`.
- Additive allow rules.
- Default allow vs isolation after selecting a Pod with a policy.
- DNS egress requirements.
- Policy testing and troubleshooting.

### Important

Creating a NetworkPolicy resource does not guarantee enforcement. Verify that the CNI/network plugin supports NetworkPolicy.

### Example: isolate an app and allow traffic from a frontend

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
  namespace: app
spec:
  podSelector:
    matchLabels:
      role: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: frontend
      ports:
        - protocol: TCP
          port: 8080
```

This policy selects backend Pods and allows matching frontend Pods in the same namespace to connect on TCP 8080. Other ingress traffic to selected Pods is not allowed unless another policy permits it. Egress is not isolated by this policy because `Egress` is not listed.

### Troubleshooting

- Does the policy select the intended Pods?
- Are labels/namespace selectors correct?
- Does CNI enforce NetworkPolicy?
- Is the rule ingress or egress?
- Is DNS egress allowed?
- Are there other policies allowing traffic?
- Are cloud security groups/firewalls also involved?

Read: [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

---

## 25. Cluster lifecycle, upgrades and node operations

### Node lifecycle

Understand:
- `Ready`, `NotReady`, `SchedulingDisabled`.
- Node conditions: MemoryPressure, DiskPressure, PIDPressure, NetworkUnavailable.
- Node labels and taints.
- Node heartbeats and leases.
- Kubelet health and runtime health.
- Node drain and cordon.
- Graceful Pod termination.

### Safe node maintenance

```bash
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets
# perform approved maintenance
kubectl uncordon <node>
```

**Caution:** `drain` evicts eligible Pods and can be blocked by PodDisruptionBudgets, local storage, unmanaged Pods or other constraints. Understand flags before using them. Do not use `--disable-eviction` as a casual workaround.

### Cluster upgrade concepts

- Upgrade control plane and node pools according to provider/distribution sequence.
- Check Kubernetes version skew policy.
- Review deprecated APIs and API removals.
- Upgrade CNI, CSI, CoreDNS and add-ons compatibly.
- Drain/replace nodes gradually.
- Preserve capacity and disruption budgets.
- Validate workloads after each stage.
- Have backups and a tested recovery plan.

### etcd backup

For self-managed clusters, understand snapshot creation, secure storage, restore procedure and version compatibility. Managed providers may manage etcd backups/control plane; know what the customer remains responsible for.

Read:
- [Cluster administration](https://kubernetes.io/docs/tasks/administer-cluster/)
- [Kubernetes version skew policy](https://kubernetes.io/releases/version-skew-policy/)
- [Node management](https://kubernetes.io/docs/concepts/architecture/nodes/)

---

## 26. Observability: logs, metrics, events and traces

### Four useful evidence sources

- **Events:** recent Kubernetes scheduling, image, mount, probe and controller events. Events are not a durable audit or full historical record.
- **Logs:** application, container, kubelet, runtime, CNI, CSI, controller and control-plane logs.
- **Metrics:** CPU, memory, restarts, latency, request rate, errors, saturation and cluster health.
- **Traces:** end-to-end request spans across distributed services.

### Built-in commands

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl logs <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous
kubectl top pods -A
kubectl top nodes
kubectl describe node <node>
```

### Common ecosystem tools

| Tool | Typical role |
|---|---|
| Prometheus | Metrics collection and querying |
| Grafana | Dashboards and visualisation |
| Alertmanager | Alert routing and grouping |
| Loki | Log aggregation |
| Elasticsearch/OpenSearch | Search and analytics for logs |
| Fluent Bit / Vector | Log collection/forwarding |
| OpenTelemetry | Instrumentation and telemetry pipeline |
| Jaeger / Tempo | Distributed tracing backends |
| kube-state-metrics | Kubernetes object-state metrics |
| metrics-server | Resource metrics API for autoscaling and `kubectl top` |

Know:
- RED metrics: Rate, Errors, Duration.
- USE method: Utilisation, Saturation, Errors.
- Golden signals: latency, traffic, errors and saturation.
- SLI, SLO and error budget.
- Alert quality, noise reduction and runbooks.
- Correlation IDs and trace context.

Read: [Prometheus](https://prometheus.io/docs/introduction/overview/) · [Grafana](https://grafana.com/docs/) · [OpenTelemetry](https://opentelemetry.io/docs/)

---

## 27. Troubleshooting methodology

Do not start by deleting Pods. First identify which layer is failing.

### Standard investigation sequence

1. **Confirm context:** cluster, namespace, workload, time of failure and recent changes.
2. **Check object state:** `get`, `describe`, YAML and events.
3. **Check scheduling:** node capacity, taints, affinity, quota and PVC binding.
4. **Check image:** name, tag/digest, registry access and pull credentials.
5. **Check container:** command, environment, exit code, logs and previous logs.
6. **Check probes:** startup/readiness/liveness endpoints and timings.
7. **Check resources:** CPU throttling, memory/OOM, ephemeral storage and node pressure.
8. **Check Service:** selectors, ports, targetPort and EndpointSlices.
9. **Check DNS/network:** CoreDNS, Pod IP, routes, CNI, NetworkPolicy and cloud firewall.
10. **Check ingress/load balancer:** DNS, listener, TLS, controller, route, target health.
11. **Check storage:** PVC/PV/StorageClass, CSI, attach/mount and filesystem.
12. **Check dependencies:** database, queue, external API, identity and secrets.
13. **Mitigate safely:** rollback, scale, fail over or restore only with impact understood.
14. **Verify and prevent:** prove recovery, document root cause and add tests/alerts/runbook.

### Core commands

```bash
kubectl get pods -A -o wide
kubectl describe pod <pod> -n <ns>
kubectl logs <pod> -n <ns> --all-containers
kubectl logs <pod> -n <ns> --previous
kubectl get events -n <ns> --sort-by=.metadata.creationTimestamp
kubectl get deploy,rs,svc,endpointslices -n <ns>
kubectl describe node <node>
kubectl top pods -A
kubectl get pvc,pv -A
kubectl get networkpolicy -A
```

### Useful debugging tools

- `kubectl exec` when the container is running and contains required tools.
- Ephemeral debug containers (`kubectl debug`) when supported and authorised.
- Temporary diagnostic Pods with `curl`, `dig`, `nslookup`, `nc`, `tcpdump`.
- `crictl` on nodes where permitted.
- Node logs via journal/systemd.
- CNI/CSI vendor diagnostics.
- Cloud flow logs, load balancer logs and reachability tools.

A minimal application image may not contain a shell or troubleshooting utilities. Do not assume `kubectl exec ... -- sh` will work.

---

## 28. Common Kubernetes errors and solutions

Use this as a symptom guide, not as a list of guaranteed one-line fixes. Always inspect events, logs and recent changes before changing production state.

| Symptom / error | Common causes | Checks | Typical remediation |
|---|---|---|---|
| `ImagePullBackOff` | Image/tag missing, registry auth, rate limit, DNS/network, architecture mismatch | `describe pod`; events; image name; registry reachability | Correct image/tag, configure `imagePullSecrets` or workload identity, fix egress/DNS, publish compatible image |
| `ErrImagePull` | Initial image pull failed | Pod events | Same as above; inspect exact registry error |
| `CrashLoopBackOff` | App exits repeatedly, bad config, missing secret, dependency failure, probe kills it | `logs --previous`; `describe`; exit code; events | Fix app/config/dependency/probe; do not blindly increase restart delay |
| `CreateContainerConfigError` | Missing ConfigMap/Secret/key, invalid container config | `describe pod`; inspect referenced objects | Create/fix referenced object/key and validate manifest |
| `CreateContainerError` | Runtime cannot create container, invalid mount/security/runtime config | Events; kubelet/runtime logs | Correct mount, runtime, permissions or security settings |
| `RunContainerError` | Runtime failed starting container | Events and node runtime logs | Diagnose runtime error, image/entrypoint/mount/security |
| `Pending` | Unschedulable, unbound PVC, image setup or other wait | `describe pod`; scheduler events; PVC | Resolve resource/constraint/storage issue |
| `FailedScheduling` | Insufficient CPU/memory, taint, affinity, quota, topology | `describe pod`; node labels/taints; quota | Add capacity, correct requests/constraints/tolerations or quota |
| `OOMKilled` | Container exceeded memory limit or node memory pressure | `describe pod`; previous logs; metrics | Fix leak/usage, right-size memory, profile app; do not simply remove limits |
| `Evicted` | Node disk/memory/PID pressure or ephemeral storage | Pod status; node conditions/events | Resolve node pressure, requests/limits, log/image/ephemeral storage usage |
| `0/… nodes are available` | Scheduling constraints or capacity | Scheduler event message | Fix exact constraint; add capacity only if capacity is the cause |
| `PodInitializing` | Init container, volume or sandbox setup not complete | `describe`; init logs; events | Fix init logic, mounts, image pull or CNI setup |
| `ContainerCreating` for long time | Image pull, volume attach/mount, CNI or runtime issue | Events; CSI/CNI/node logs | Fix underlying pull, storage, network or runtime issue |
| `Back-off restarting failed container` | Repeated container exits | `logs --previous`; exit code | Correct application/startup issue |
| `Liveness probe failed` | Wrong path/port, slow app, probe too aggressive, app unhealthy | `describe pod`; app logs; test endpoint | Correct probe endpoint/timing or fix app; avoid masking real failures |
| `Readiness probe failed` | App not ready, dependency unavailable, bad probe config | `describe`; endpoint and app checks | Fix readiness logic/dependency; traffic stops reaching unready Pod |
| `Startup probe failed` | Startup takes longer than allowed or endpoint is wrong | Probe config and startup logs | Adjust startup budget or fix app/endpoint |
| `Pod has unbound immediate PersistentVolumeClaims` | No matching PV/StorageClass/provisioner, topology issue | `get pvc,pv,sc`; describe PVC | Fix StorageClass/provisioner, capacity, access mode or zone constraints |
| `FailedAttachVolume` | CSI attach error, volume already attached, cloud limit/IAM issue | Pod/PVC/PV events; CSI controller logs | Resolve attachment, permissions, topology or provider limits |
| `FailedMount` / `MountVolume.SetUp failed` | Missing secret/config, CSI error, filesystem or permissions | `describe pod`; PVC/CSI events | Correct object, driver, permissions or volume configuration |
| `Multi-Attach error` | RWO volume attached to another node or stale attachment | PV/PVC/VolumeAttachment; CSI logs | Ensure correct access mode and detach safely; do not force detach without understanding data risk |
| Service has no endpoints | Selector mismatch, no matching Pods, Pods not ready | `get svc`, `get pods --show-labels`, EndpointSlices | Align selector/labels; fix readiness |
| Service returns connection refused | Wrong targetPort, no listener, wrong bind address | EndpointSlice; `ss`; app config | Correct port/listener/bind address |
| Service timeout | NetworkPolicy/CNI/routing/firewall or app not responding | DNS, Pod IP test, policy, CNI logs, flow logs | Fix blocked path or backend health |
| `NXDOMAIN` inside Pod | Wrong Service name/namespace, DNS record absent | `nslookup`, `/etc/resolv.conf`, CoreDNS logs | Correct FQDN/namespace; repair DNS config |
| DNS timeout in Pod | CoreDNS unavailable, blocked UDP/TCP 53, network issue | CoreDNS Pods/Service/endpoints; policy; logs | Restore CoreDNS or DNS network path |
| `no matches for kind ...` | Wrong apiVersion, CRD missing, unsupported API | `api-resources`; `api-versions`; CRDs | Install CRD/controller or use supported API version |
| `the server doesn't have a resource type` | API group/resource unavailable or typo | `api-resources`; context | Correct resource/API group or install required CRD |
| `Forbidden` | Authenticated identity lacks RBAC permission | `kubectl auth can-i`; role/binding | Grant least-privilege permission in correct scope |
| `Unauthorized` | Invalid/expired credentials or auth plugin issue | kubeconfig/context; identity provider | Refresh credentials or fix authentication |
| `certificate has expired` / x509 error | Expired cert, wrong CA, hostname mismatch, clock skew | kubeconfig, certificate chain, system time | Renew/replace correct cert or fix trust/hostname/time |
| `connection refused` to API server | API server endpoint not listening/reachable or wrong endpoint | kubeconfig endpoint; network; control-plane health | Correct endpoint/network or restore API server |
| `i/o timeout` to API server | Routing/firewall/DNS/control-plane issue | endpoint DNS, TCP reachability, cloud firewall | Restore network path or control-plane availability |
| `kubectl` context points to wrong cluster | Wrong current context | `config current-context`, `get-contexts` | Select correct context; confirm before mutation |
| Deployment rollout stuck | New Pods not ready, no capacity, image/config error, PDB/rollout constraints | `rollout status`; `describe`; ReplicaSets; events | Fix failing Pods/capacity; pause/rollback if needed |
| `ProgressDeadlineExceeded` | Deployment failed to make progress before deadline | Deployment conditions/events; Pod status | Fix rollout cause; adjust deadline only if startup legitimately needs more time |
| HPA `unknown` metrics | Metrics Server/API or custom metrics adapter issue | `describe hpa`; metrics API; adapter logs | Restore metrics pipeline; set requests; fix adapter |
| HPA not scaling | Missing metrics/requests, target not exceeded, max replicas reached | `describe hpa`; `top`; HPA events | Fix metrics/requests/targets or capacity |
| Node `NotReady` | Kubelet, runtime, network, disk, memory or API connectivity issue | `describe node`; kubelet/runtime logs; conditions | Restore node service/network/resources; replace node if unsafe |
| `DiskPressure` | Image/log/container storage exhausted | node filesystem, `df`, kubelet events | Rotate logs, clean unused images safely, expand/repair disk |
| `MemoryPressure` | Node memory exhaustion | node metrics, processes, Pod requests/usage | Right-size, reduce usage, add capacity |
| `NetworkPluginNotReady` | CNI not installed/ready or node networking broken | CNI DaemonSet, kubelet logs, CNI config | Restore CNI installation/config and node routes |
| Ingress returns 404 | Host/path rule mismatch, wrong IngressClass/controller | Ingress describe, controller logs, curl Host header | Fix DNS/host/path/class and backend route |
| Ingress returns 502 | No healthy endpoints, wrong backend port, upstream reset | Controller logs, Service, EndpointSlices, app listener | Correct backend/service/protocol and app health |
| Ingress returns 503 | No ready backend or controller/service unavailable | EndpointSlices, readiness, controller health | Restore healthy endpoints/capacity |
| Ingress returns 504 | Upstream timeout, slow app, network drop | Controller timeout/logs, app latency, network | Fix latency/path; tune timeout only after root cause |
| NetworkPolicy blocks DNS | Egress policy omits DNS | Policy, CoreDNS IP/port, CNI | Add narrowly scoped UDP/TCP 53 egress to DNS |
| `FailedCreate` / quota exceeded | ResourceQuota, LimitRange or admission policy | Events; quota; admission webhook logs | Adjust compliant requests/limits or approved quota |
| Webhook call failed | Admission webhook unavailable, TLS or network issue | API events; webhook Service/endpoints/cert | Restore webhook and certificate; review failure policy carefully |

### Specific debugging recipes

#### A. ImagePullBackOff

```bash
kubectl describe pod <pod> -n <ns>
kubectl get secret -n <ns>
kubectl get serviceaccount <sa> -n <ns> -o yaml
```

Check the exact event:
- `manifest unknown`: image/tag/digest does not exist.
- `unauthorized` / `denied`: registry credentials or permissions.
- `no such host`: DNS/resolver.
- timeout: egress/firewall/registry availability.
- `exec format error`: image architecture or executable format mismatch.

#### B. CrashLoopBackOff

```bash
kubectl logs <pod> -n <ns> --previous
kubectl describe pod <pod> -n <ns>
kubectl get pod <pod> -n <ns> -o yaml
```

Check command/args, exit code, missing env/config, file permissions, secrets, app dependencies, startup time and probe behaviour.

#### C. Pending Pod

```bash
kubectl describe pod <pod> -n <ns>
kubectl get nodes
kubectl describe node <node>
kubectl get pvc -n <ns>
kubectl get resourcequota -n <ns>
```

Read scheduler events; do not guess. Common blockers are resource shortage, taints, affinity, unbound storage and quota.

#### D. Service not reachable

```bash
kubectl get svc <svc> -n <ns> -o yaml
kubectl get pods -n <ns> --show-labels
kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=<svc>
kubectl describe networkpolicy -n <ns>
```

Confirm selector → endpoints → targetPort → process listener → network policy → CNI/routing.

#### E. PVC stuck Pending

```bash
kubectl describe pvc <pvc> -n <ns>
kubectl get storageclass
kubectl get pv
kubectl get events -n <ns> --sort-by=.metadata.creationTimestamp
```

Check StorageClass name, dynamic provisioner, capacity, access mode, volume binding mode, zone topology and cloud permissions.

#### F. Node NotReady

```bash
kubectl describe node <node>
kubectl get pods -A -o wide --field-selector spec.nodeName=<node>
```

On the node (with approved access), inspect:
```bash
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 200 --no-pager
sudo systemctl status containerd
sudo journalctl -u containerd -n 200 --no-pager
df -h
free -h
ip route
```

Do not restart kubelet/runtime blindly on a busy production node; understand workload impact and follow the runbook.

---

## 29. Production operations and reliability

### Production readiness principles

- Multi-AZ/node-pool resilience and sufficient spare capacity.
- Resource requests/limits based on observed behaviour.
- Startup/readiness/liveness probes designed correctly.
- PodDisruptionBudgets for appropriate voluntary disruption protection.
- Topology spread and anti-affinity for failure-domain separation.
- Graceful termination and application shutdown.
- Timeouts, retries with jitter and circuit breakers.
- Backward-compatible releases and database migration discipline.
- Tested backups and restore procedures.
- Monitoring, alerting, runbooks and on-call ownership.
- RBAC, network segmentation and secret rotation.
- Version pinning, upgrade policy and cluster lifecycle ownership.
- Capacity planning and cost monitoring.

### PodDisruptionBudget (PDB)

PDB limits how many selected Pods can be voluntarily disrupted at once, such as during a node drain. It does not prevent involuntary failures and does not guarantee application availability.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: api
```

Use a selector that matches the intended workload. A PDB that is too restrictive can block maintenance; a PDB does not create additional replicas.

### Graceful termination

Understand:
- SIGTERM.
- `terminationGracePeriodSeconds`.
- `preStop` lifecycle hook.
- Endpoint removal/readiness transition.
- Connection draining.
- App shutdown behaviour and in-flight request completion.

### Reliability concepts

- Availability and failure domains.
- SLI/SLO/error budgets.
- RTO and RPO.
- Backup vs replication.
- Disaster recovery testing.
- Incident severity, communication and postmortems.
- Change management and rollback.
- Capacity and cost trade-offs.

---

## 30. Managed Kubernetes and cloud integrations

Know the Kubernetes concepts first, then provider-specific implementation.

### Amazon EKS

Study:
- Control plane managed by AWS.
- Managed node groups and self-managed nodes.
- Fargate profiles (where suitable).
- VPC CNI and Pod IP allocation.
- EKS access entries and authentication modes.
- IAM Roles for Service Accounts (IRSA) and EKS Pod Identity.
- EBS/EFS CSI drivers.
- AWS Load Balancer Controller.
- Cluster Autoscaler or Karpenter.
- Private/public API endpoint access.
- CloudWatch and control-plane logging.

Links:
- [EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [EKS networking](https://docs.aws.amazon.com/eks/latest/userguide/eks-networking.html)
- [IRSA](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)
- [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

### Azure Kubernetes Service (AKS)

Study:
- Managed control plane and node pools.
- Azure CNI networking modes and kubenet legacy/context.
- Azure CNI Overlay.
- Azure Workload Identity.
- Managed identities.
- Azure Disk/File CSI drivers.
- Application Gateway/Ingress integrations.
- Azure Monitor and Container Insights.
- Upgrade channels and node image upgrades.

Links:
- [AKS documentation](https://learn.microsoft.com/en-us/azure/aks/)
- [AKS networking concepts](https://learn.microsoft.com/en-us/azure/aks/concepts-network)
- [Workload identity](https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview)

### Google Kubernetes Engine (GKE)

Study:
- Standard vs Autopilot.
- VPC-native clusters and alias IPs.
- Workload Identity Federation for GKE.
- GKE Gateway and Ingress.
- Persistent Disk/Filestore CSI.
- Node pools, autoscaling and release channels.
- Cloud Logging and Monitoring.

Links:
- [GKE documentation](https://cloud.google.com/kubernetes-engine/docs)
- [GKE networking](https://cloud.google.com/kubernetes-engine/docs/concepts/network-overview)
- [Workload Identity Federation for GKE](https://cloud.google.com/kubernetes-engine/docs/concepts/workload-identity)

### Cross-cloud interview expectation

Be able to explain what the cloud provider manages, what remains your responsibility, how Pod IPs are allocated, how workloads get cloud IAM permissions, how load balancers and storage are provisioned, and how cluster access is secured.

---

## 31. GitOps and CI/CD

### CI/CD flow

A common pipeline:
1. Developer commits code.
2. CI builds and tests application.
3. Image is scanned and published with immutable tag/digest.
4. Deployment configuration is updated in Git.
5. Review/approval validates the change.
6. GitOps controller or pipeline applies the desired state.
7. Rollout and smoke tests run.
8. Metrics/alerts verify health; rollback or forward fix is initiated if needed.

### GitOps

Git is the declarative source of truth; a controller continuously reconciles cluster state with the desired configuration.

Common tools:
- Argo CD.
- Flux.

Understand:
- Pull-based reconciliation.
- Drift detection and correction.
- Sync status and health status.
- App-of-apps / ApplicationSet concepts (Argo CD).
- Kustomize/Helm integration.
- Secret handling.
- RBAC and multi-tenancy.
- Progressive delivery integrations.

### Pipeline security

- Least-privilege deploy identity.
- Short-lived credentials/workload identity.
- Protected branches and review.
- Signed/verified images where implemented.
- SBOM and vulnerability scanning.
- Separate build and deploy permissions.
- No plaintext kubeconfig or cloud keys in repositories/logs.
- Promotion of the same immutable artifact across environments.

Read: [Argo CD documentation](https://argo-cd.readthedocs.io/en/stable/) · [Flux documentation](https://fluxcd.io/flux/) · [Kubernetes images](https://kubernetes.io/docs/concepts/containers/images/)

---

## 32. Advanced and ecosystem topics

These topics often appear in senior/platform/SRE roles. Learn the purpose, architecture, trade-offs and failure modes; depth depends on the job description.

### Service mesh

Examples: Istio, Linkerd, Cilium service mesh.

Understand:
- Sidecar vs ambient/data-plane models (implementation-specific).
- mTLS.
- Traffic splitting and retries.
- Circuit breaking and timeouts.
- Telemetry.
- Policy and identity.
- Added latency, complexity and debugging overhead.

### Policy as code

- OPA Gatekeeper.
- Kyverno.
- ValidatingAdmissionPolicy (version-dependent).
- Pod Security Admission.
- Policy exceptions and audit modes.

### Operators and CRDs

- CustomResourceDefinition (CRD).
- Custom Resource (CR).
- Controller reconciliation loop.
- Operator pattern.
- Finalizers and owner references.
- Versioning/conversion/webhook considerations.

### Cluster API and fleet management

Understand declarative cluster lifecycle, machine provisioning, fleet configuration and multi-cluster operations at a high level.

### eBPF and advanced networking

Understand eBPF-based observability/security/network dataplanes, Cilium architecture, identity-aware policy and troubleshooting implications.

### Multi-tenancy

- Namespace boundaries.
- RBAC and ServiceAccounts.
- NetworkPolicy.
- ResourceQuota/LimitRange.
- Admission policy.
- Dedicated node pools or clusters where stronger isolation is required.
- Shared control plane risks.

### Backup and disaster recovery

Study Velero and provider-native backup options, application-consistent backups, PV snapshots, etcd backup for self-managed control planes, restore validation, RPO/RTO and cross-region recovery.

Links:
- [Istio](https://istio.io/latest/docs/)
- [Linkerd](https://linkerd.io/2/overview/)
- [Cilium](https://docs.cilium.io/)
- [OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/)
- [Kyverno](https://kyverno.io/docs/)
- [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [Velero](https://velero.io/docs/)

---

## 33. Hands-on projects

Build progressively. Use local clusters (kind, minikube or k3d) for learning and managed cloud clusters for cloud integration. Keep cloud budgets and clean up billable resources.

### Project 1 — First application

- Create local cluster.
- Deploy NGINX.
- Expose with ClusterIP and port-forward.
- Inspect Pod, Deployment, ReplicaSet and Service.
- Delete a Pod and observe controller reconciliation.

**Deliverables:** YAML files, command notes and architecture diagram.

### Project 2 — Three-tier application

- Frontend, backend API and database.
- Separate namespaces or logical tiers.
- ClusterIP Services.
- ConfigMaps and Secrets.
- Persistent volume for database in a disposable lab.
- Readiness/liveness probes.
- Resource requests/limits.

**Deliverables:** manifests, traffic flow and troubleshooting notes.

### Project 3 — Ingress and TLS

- Deploy an Ingress controller or Gateway implementation.
- Configure host/path routing.
- Configure TLS using a lab certificate.
- Test 404, 502 and certificate mismatch scenarios.
- Inspect controller logs and backend endpoints.

### Project 4 — Helm chart

- Package the application as a chart.
- Add values for image, replica count, resources, service and ingress.
- Render, lint, install, upgrade and rollback.
- Keep dev and production values separate.

### Project 5 — Autoscaling and resilience

- Configure requests/limits.
- Configure HPA.
- Generate load.
- Observe scaling and metrics.
- Test a Pod/node disruption.
- Configure PDB and topology spread.

### Project 6 — Security

- Create dedicated ServiceAccounts.
- Write least-privilege Roles/RoleBindings.
- Apply NetworkPolicies.
- Run workloads as non-root.
- Restrict privilege escalation and capabilities.
- Scan images and document findings.

### Project 7 — Observability

- Deploy Prometheus and Grafana or a managed alternative.
- Collect cluster and application metrics.
- Centralise logs.
- Add alerts for high restart rate, unavailable replicas, CPU/memory pressure and HTTP errors.
- Create a runbook for each alert.

### Project 8 — GitOps delivery

- Store manifests or Helm chart in Git.
- Install Argo CD or Flux.
- Sync an environment from Git.
- Make a manual drift change and observe reconciliation.
- Promote a tested image digest from dev to staging.

### Project 9 — Cloud-managed cluster

Choose EKS, AKS or GKE:
- Create cluster and node pool.
- Configure workload identity.
- Deploy app and load balancer.
- Configure persistent storage.
- Inspect cloud network integration.
- Configure monitoring and upgrade plan.
- Destroy resources when finished.

### Project 10 — Production incident simulation

Break one item at a time:
- Wrong image tag.
- Invalid ConfigMap key.
- Missing Secret.
- Failed readiness probe.
- Wrong Service selector.
- NetworkPolicy blocking DNS.
- PVC stuck Pending.
- Node NotReady.
- Ingress backend port mismatch.
- HPA metrics unavailable.

Write a mini-postmortem: impact, timeline, detection, root cause, mitigation, verification and preventive actions.

---

## 34. Five-year interview scenarios

At this level, interviewers often assess operational judgement, diagnosis, design trade-offs and ownership—not just YAML syntax.

### Fundamentals and architecture

1. Explain what happens from `kubectl apply` until a container is running.
2. What happens when a worker node goes NotReady?
3. What is the difference between a Pod, ReplicaSet and Deployment?
4. Why does Kubernetes use controllers and reconciliation?
5. What is stored in etcd, and how would you protect/recover it?
6. What happens if the API server is unavailable while existing Pods are running?

### Scheduling and resources

7. A Pod is Pending. Walk through your investigation.
8. Explain requests vs limits and CPU throttling vs OOMKilled.
9. How do taints/tolerations differ from node affinity?
10. How would you spread replicas across zones?
11. Why might a PDB block node maintenance?
12. How do HPA and Cluster Autoscaler work together?

### Networking and service discovery

13. Explain Pod-to-Pod traffic across nodes.
14. A Service exists but has no endpoints. How do you diagnose it?
15. A Pod cannot resolve a Service DNS name. What do you inspect?
16. What does CNI do? How does your cluster implement it?
17. What happens when a NetworkPolicy selects a Pod?
18. Ingress returns 502 but Pods show Running. What next?
19. Explain kube-proxy and what changes in an eBPF-based dataplane.
20. How would you debug intermittent packet loss or MTU issues?

### Storage and stateful systems

21. PVC remains Pending. What are your checks?
22. Explain PV, PVC, StorageClass and CSI.
23. What does ReadWriteOnce actually mean?
24. How do you safely recover a stateful workload after node failure?
25. How would you test backup restoration and measure RPO/RTO?

### Security

26. Authentication vs authorisation vs admission?
27. Role vs ClusterRole and RoleBinding vs ClusterRoleBinding?
28. How should a Pod access AWS/Azure/GCP services without static keys?
29. How do you protect Kubernetes Secrets?
30. How do you enforce non-root and restricted workloads?
31. How would you investigate a webhook blocking deployments?

### Releases and operations

32. A rollout is stuck. How do you diagnose and decide whether to roll back?
33. Rolling vs blue/green vs canary—when would you choose each?
34. How do you make database schema changes compatible with rolling deployments?
35. How would you upgrade a production cluster with minimal disruption?
36. What is your process for draining a node safely?
37. How do you identify noisy alerts and define useful SLOs?
38. How would you reduce Kubernetes infrastructure cost without risking availability?
39. Describe an incident you owned from detection through postmortem.
40. What would you automate first in a cluster with repeated operational toil?

### Answer structure

Use this format:
1. Clarify impact, scope and recent changes.
2. State the relevant Kubernetes component/layer.
3. Gather evidence with commands, events, logs and metrics.
4. List plausible causes and eliminate them with tests.
5. Propose a safe mitigation and rollback.
6. Verify recovery from the user/workload perspective.
7. Explain prevention: monitoring, automation, tests, policy or runbook.

Do not invent production experience. If you have only practised a scenario in a lab, say so and explain the technical approach clearly.

---

## 35. Readiness checklist

### Beginner foundations
- [ ] Explain containers, images, registries and runtimes.
- [ ] Explain control plane vs worker node.
- [ ] Explain API server, etcd, scheduler, controllers, kubelet and runtime.
- [ ] Use kubeconfig and kubectl safely.
- [ ] Write and validate basic YAML.

### Core workloads
- [ ] Create and inspect Pods.
- [ ] Explain labels, selectors and namespaces.
- [ ] Create Deployments and perform rollout/rollback.
- [ ] Explain Services and EndpointSlices.
- [ ] Configure ConfigMaps and Secrets safely.
- [ ] Configure probes, requests and limits.

### Networking and storage
- [ ] Explain CNI, Pod networking and Service routing.
- [ ] Troubleshoot CoreDNS.
- [ ] Configure Ingress/Gateway and TLS.
- [ ] Apply and test NetworkPolicies.
- [ ] Explain PV, PVC, StorageClass and CSI.
- [ ] Troubleshoot Pending PVC and mount failures.

### Operations and scale
- [ ] Explain scheduling, taints, tolerations and affinity.
- [ ] Operate StatefulSets, DaemonSets, Jobs and CronJobs.
- [ ] Configure HPA and understand node autoscaling.
- [ ] Drain/cordon/uncordon nodes safely.
- [ ] Diagnose NotReady and resource pressure.
- [ ] Perform a controlled upgrade in a lab.

### Production and senior-level
- [ ] Implement RBAC and workload identity.
- [ ] Secure images, Pods, Secrets and network paths.
- [ ] Use Helm and Kustomize appropriately.
- [ ] Implement GitOps/CI/CD.
- [ ] Monitor logs, metrics, events and traces.
- [ ] Design multi-AZ resilient workloads.
- [ ] Understand PDB, graceful termination and disruption.
- [ ] Test backup/restore and disaster recovery.
- [ ] Lead structured incident troubleshooting and write a postmortem.

---

## 36. Command quick reference

### Context and cluster

```bash
kubectl config current-context
kubectl config get-contexts
kubectl cluster-info
kubectl get nodes -o wide
kubectl get namespaces
```

### Workloads

```bash
kubectl get pods -A -o wide
kubectl get deploy,rs,ds,sts -A
kubectl describe pod <pod> -n <ns>
kubectl logs <pod> -n <ns>
kubectl logs <pod> -n <ns> --previous
kubectl exec -it <pod> -n <ns> -- sh
kubectl rollout status deployment/<name> -n <ns>
kubectl rollout history deployment/<name> -n <ns>
kubectl rollout undo deployment/<name> -n <ns>
```

### Services and networking

```bash
kubectl get svc,ingress -A
kubectl get endpointslices -A
kubectl get networkpolicy -A
kubectl get pods -n kube-system
kubectl logs -n kube-system deploy/coredns
kubectl port-forward svc/<service> 8080:80 -n <ns>
```

### Storage

```bash
kubectl get pv,pvc -A
kubectl get storageclass
kubectl describe pvc <claim> -n <ns>
```

### Resources and scheduling

```bash
kubectl top nodes
kubectl top pods -A
kubectl describe node <node>
kubectl get resourcequota,limitrange -A
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

### Security

```bash
kubectl auth can-i get pods -n <ns>
kubectl auth can-i --list -n <ns>
kubectl get role,rolebinding -n <ns>
kubectl get clusterrole,clusterrolebinding
kubectl get serviceaccounts -A
```

### Apply and validate

```bash
kubectl apply --dry-run=client -f app.yaml
kubectl apply --dry-run=server -f app.yaml
kubectl diff -f app.yaml
kubectl apply -f app.yaml
kubectl delete -f app.yaml
```

**Warning:** `kubectl delete`, `drain`, `scale`, `rollout undo` and `apply` can affect live workloads. Confirm context, namespace, target and impact before executing.

---

## 37. Official documentation and learning links

### Kubernetes fundamentals
- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [Kubernetes Concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes Tutorials](https://kubernetes.io/docs/tutorials/)
- [Kubernetes Tasks](https://kubernetes.io/docs/tasks/)
- [kubectl reference](https://kubernetes.io/docs/reference/kubectl/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)

### Workloads and configuration
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [DaemonSets](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
- [Jobs and CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)

### Networking and storage
- [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Cluster networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
- [DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Gateway API](https://gateway-api.sigs.k8s.io/)
- [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [CSI](https://kubernetes-csi.github.io/docs/)

### Scheduling, security and operations
- [Scheduling](https://kubernetes.io/docs/concepts/scheduling-eviction/)
- [Taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Security checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Node management](https://kubernetes.io/docs/concepts/architecture/nodes/)
- [Version skew policy](https://kubernetes.io/releases/version-skew-policy/)
- [Troubleshooting applications](https://kubernetes.io/docs/tasks/debug/debug-application/)

### Ecosystem
- [Helm](https://helm.sh/docs/)
- [Kustomize](https://kubectl.docs.kubernetes.io/)
- [Argo CD](https://argo-cd.readthedocs.io/en/stable/)
- [Flux](https://fluxcd.io/flux/)
- [Prometheus](https://prometheus.io/docs/)
- [Grafana](https://grafana.com/docs/)
- [OpenTelemetry](https://opentelemetry.io/docs/)
- [Cilium](https://docs.cilium.io/)
- [Istio](https://istio.io/latest/docs/)
- [Kyverno](https://kyverno.io/docs/)
- [OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/)

### Cloud managed Kubernetes
- [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [Azure Kubernetes Service](https://learn.microsoft.com/en-us/azure/aks/)
- [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine/docs)

---

## Suggested learning roadmap

This is a suggested sequence, not a promise that every learner will master the subject in a fixed number of days.

| Stage | Focus | Practical milestone |
|---|---|---|
| 1. Beginner | Containers, cluster architecture, kubectl, YAML, Pods | Deploy and inspect a basic app |
| 2. Core Kubernetes | Deployments, Services, labels, ConfigMaps, Secrets, probes | Run a multi-tier app |
| 3. Intermediate | Networking, DNS, storage, scheduling, resources | Troubleshoot app connectivity and PVC |
| 4. Operations | Helm, Kustomize, HPA, RBAC, node operations | Release, scale and secure an app |
| 5. Advanced | CNI, CSI, GitOps, observability, upgrades, DR | Operate a production-style cluster |
| 6. Senior practice | Incident response, architecture trade-offs, reliability and cost | Explain and defend production decisions |

**Final principle:** A five-year-level Kubernetes engineer is not someone who remembers every YAML field. They understand the control plane and data plane, can trace a request through the cluster, know how workloads are scheduled and recovered, can diagnose failures from evidence, secure the platform, and make safe production changes with clear rollback and verification.
