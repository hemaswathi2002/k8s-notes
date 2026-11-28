# Kubernetes Architecture: From First Principles to Advanced Systems Internals

This architectural manual explains **how Kubernetes works under the hood**, focusing on distributed systems primitives, kernel interactions, control plane algorithms, and node-level execution.

---

## 1. The Fundamental Problem: Why Kubernetes?

To understand Kubernetes, we must strip away all abstractions and look at the bare metal problem:

```
+-----------------------------------------------------------------------------------------+
|                               DISTRIBUTED SYSTEM DILEMMA                                |
|                                                                                         |
|  You have:                                                                              |
|    - N physical/virtual machines with volatile lifecycles (power cuts, kernel panics).  |
|    - M applications with variable resource demands (CPU, RAM, storage, network IO).     |
|    - High-velocity deployments with zero downtime requirements.                         |
|                                                                                         |
|  Manual / Imperative Scripts Fail:                                                      |
|    `ssh host-04 && docker run -d -p 8080:80 my-app:v2`                                  |
|    - What happens when host-04's NIC fails?                                             |
|    - Who detects the dead container and relocates it?                                   |
|    - How do other services find the new IP address?                                     |
|    - How do you guarantee atomic rollouts and rollbacks?                                |
+-----------------------------------------------------------------------------------------+
```

### The Shift: Imperative vs. Declarative (Level-Triggered vs. Edge-Triggered)

* **Edge-Triggered (Imperative):** *"Run 3 instances of Service A."* If a packet drops or an agent misses an event, the system drifts out of sync.
* **Level-Triggered (Declarative):** *"The desired state is 3 instances of Service A."* The system constantly inspects current state, calculates delta:
  $$\Delta = \text{Desired State} - \text{Actual State}$$
  and acts to reduce $\Delta \to 0$.

This reconciliation loop is the single governing law of Kubernetes.

```mermaid
flowchart LR
    A["Target / Desired State\n(etcd)"] --> C["Reconciliation Loop\n(Diff Engine)"]
    B["Actual Observed State\n(Node / Pods / Kernel)"] --> C
    C -->|"Delta != 0"| D["Action / Mutation\n(API Calls / Syscalls)"]
    D --> B
```

---

## 2. High-Level Macro Architecture

A Kubernetes cluster is divided into two distinct planes:
1. **The Control Plane (The Brain):** Manages cluster state, takes scheduling decisions, and drives reconciliation.
2. **The Worker Node / Data Plane (The Muscle):** Executes the container workloads and handles actual network packet routing.

```mermaid
flowchart TD
    subgraph ControlPlane ["Control Plane (Master Nodes)"]
        ETCD[("etcd\n(Distributed Raft KV)")]
        APIS["kube-apiserver\n(Stateless REST API Engine)"]
        SCHED["kube-scheduler\n(Placement & Bin-Packing Engine)"]
        KCM["kube-controller-manager\n(Reconciliation Daemon)"]
        CCM["cloud-controller-manager\n(IaaS Integration)"]

        APIS <--> ETCD
        SCHED <--> APIS
        KCM <--> APIS
        CCM <--> APIS
    end

    subgraph WorkerNode ["Worker Node (Host / VM)"]
        KUBELET["kubelet\n(Node Agent / Daemon)"]
        KPROXY["kube-proxy\n(Network Mesh / iptables / IPVS)"]
        CRI["CRI Runtime\n(containerd / CRI-O)"]
        CNI["CNI Plugins\n(Calico / Cilium / Flannel)"]
        KERN["Linux Kernel\n(cgroups, namespaces, netfilter, eBPF)"]

        KUBELET <--> APIS
        KPROXY <--> APIS
        KUBELET -->|"gRPC (CRI)"| CRI
        CRI -->|"Calls"| CNI
        CRI -->|"runc / crun"| KERN
        KPROXY -->|"Rules / Maps"| KERN
    end
```

---

## 3. Control Plane Deep Dive

### 3.1 `etcd`: The Single Source of Truth
* **What it is:** A strongly consistent, distributed key-value store using the **Raft consensus algorithm**.
* **Key-Space Organization:** Keys are hierarchical, e.g., `/registry/pods/<namespace>/<pod-name>`, `/registry/deployments/<namespace>/<name>`.
* **Properties:**
  * **MVCC (Multi-Version Concurrency Control):** Every write increments a 64-bit cluster revision counter (`main_revision`). Old versions are kept until compacted, enabling historical queries and point-in-time watches.
  * **Optimistic Concurrency Control:** Kubernetes resources have a `metadata.resourceVersion`. Writes fail with `409 Conflict` if the version sent does not match etcd's current revision.
  * **Watch Streaming:** Clients open an HTTP/2 gRPC stream. When keys change, etcd pushes updates to subscribers without polling.
* **Why Only `kube-apiserver` Talks to etcd:** No other component touches etcd directly. `kube-apiserver` acts as a security gateway, schema validator, and caching proxy.

### 3.2 `kube-apiserver`: The Gateway & State Machine
The API server is stateless and horizontally scalable behind a load balancer. Every REST request traverses a strict synchronous pipeline:

```mermaid
flowchart LR
    REQ["HTTP Request\n(kubectl / kubelet)"] --> AUTH["1. Authentication\nx509, Webhook, Bearer Token"]
    AUTH --> AUTHZ["2. Authorization\nRBAC, Node, Webhook"]
    AUTHZ --> MUT["3. Mutating Webhook\nInject Sidecars, Defaults"]
    MUT --> VAL1["4. Schema Validation\nOpenAPI / Type Checks"]
    VAL1 --> VALWEB["5. Validating Webhook\nPolicy Enforcement (OPA/Kyverno)"]
    VALWEB --> STORAGE["6. Storage Transformation\netcd Serialization & Commit"]
```

1. **Authentication:** Determines *who* is calling (extracts Subject: User, Groups, ServiceAccount).
2. **Authorization:** Checks *can* this user perform `verb` (get, create, list) on `resource` (pods, services) in `namespace` (RBAC).
3. **Mutating Admission Controllers:** Can mutate/modify the object before validation (e.g., auto-injecting Istio envoy sidecars, default resource requests).
4. **Object Schema Validation:** Validates field types, mandatory properties against OpenAPI v3 schemas.
5. **Validating Admission Controllers:** Can reject requests based on fine-grained cluster policies (e.g., disallow running as `root`, require security tags).
6. **Persistence:** Encodes to Protobuf/JSON and commits to etcd via gRPC.

### 3.3 `kube-scheduler`: The Bin-Packing Optimizer
The scheduler is an independent loop that finds unbound pods (`spec.nodeName == ""`) and assigns them to an optimal node.

#### The 2-Phase Scheduling Cycle:
1. **Predicates / Filtering Phase (Hard Constraints):**
   * Can the node physically run this pod?
   * Evaluates: `NodeResourcesFit` (CPU/Memory available), `NodeNameMatch`, `PodFitsHostPorts`, `NodeAffinity`, `NodeSelector`, `Tolerations` (matching node Taints).
   * Result: A subset of eligible nodes. If none qualify, the Pod stays `Pending` with `ErrImagePullBackOff` or `Unschedulable`.
2. **Priorities / Scoring Phase (Soft Constraints):**
   * Ranks remaining eligible nodes from 0 to 100.
   * Plugins evaluated:
     * `ImageLocality`: Favors nodes that already cached the container image layers.
     * `NodeResourcesBalancedAllocation`: Balances CPU vs Memory usage ratios.
     * `PodTopologySpread`: Spreads pods evenly across failure domains (racks, availability zones).
   * The node with the highest cumulative weighted score wins.
3. **The Binding Phase (Optimistic Commit):**
   * The scheduler writes a `Binding` object to `kube-apiserver`: setting `spec.nodeName = chosen-node`.
   * It assumes success in memory immediately (**optimistic binding**) so subsequent pods can be scheduled without waiting for the slow etcd roundtrip.

### 3.4 `kube-controller-manager` (KCM): The Reconciliation Hive
A single binary running dozens of independent control loops inside concurrent goroutines:
* **DeploymentController:** Watches Deployments, creates/updates ReplicaSets.
* **ReplicaSetController:** Watches ReplicaSets, creates/deletes raw Pods.
* **NodeLifecycleController:** Evicts pods when node heartbeats stop arriving (after grace period).
* **EndpointSliceController:** Translates Pod IP changes into EndpointSlice objects for network routing.

#### The Internal Architecture of a Controller:
Controllers do not continuously poll the API server. They use **client-go Informers**:

```mermaid
flowchart TD
    APIS["kube-apiserver"] -->|"Watch Stream (gRPC/HTTP2)"| REFLECTOR["Reflector"]
    REFLECTOR -->|"Delta Add/Update/Delete"| DELTAFIFO["DeltaFIFO Queue"]
    DELTAFIFO -->|"Pop"| INDEXER["Local Cache / Indexer\n(Thread-Safe In-Memory Store)"]
    INDEXER -->|"Push Key (namespace/name)"| WORKQ["RateLimiting Workqueue"]
    WORKQ -->|"Worker Threads"| RECONCILE["Reconcile(key)\n1. Read from Local Cache\n2. Compare with Reality\n3. Mutate via API Server"]
    RECONCILE -->|"If Error"| WORKQ
```

* **Why Informers Matter:** They eliminate API server query bottlenecks. Controllers read from a zero-latency local in-memory cache, receiving asynchronous streaming diffs via the `Reflector`.

---

## 4. Node Plane & Kernel Interactions (The Data Plane)

### 4.1 `kubelet`: The Node Commander
* Runs as a native `systemd` service directly on the Linux host OS.
* **Core Responsibilities:**
  1. **Node Registration & Heartbeats:** Updates Node Lease objects (`kube-node-lease` namespace) every 10 seconds.
  2. **Pod Synchronization:** Compares the desired pods assigned to this node (`spec.nodeName == this_host`) with running containers.
  3. **PLEG (Pod Lifecycle Event Generator):** Periodically wakes up (default 1s), asks the container runtime for container states, detects changes, and sends events to the pod sync loop.
  4. **Probes Execution:** Runs `exec`, `httpGet`, and `tcpSocket` health probes (Liveness, Readiness, Startup).
  5. **Resource Eviction:** Monitors filesystem, memory, and PID consumption. If thresholds cross limits (e.g. `memory.available < 100Mi`), it evicts pods based on QoS classes.

---

### 4.2 The Container Runtime: CRI and OCI (runc)
Kubernetes does not manage Linux namespaces or cgroups directly. It delegates via the **Container Runtime Interface (CRI)** gRPC API:

```
[kubelet] 
   │
   ▼ (gRPC CRI over UNIX domain socket /run/containerd/containerd.sock)
[containerd / CRI-O] 
   │
   ▼ (OCI Specification: bundle config.json + rootfs)
[runc / crun] (Low-level OCI Runtime)
   │
   ▼ (Linux Kernel Syscalls)
[clone() with CLONE_NEWNET, CLONE_NEWPID, CLONE_NEWNS... + cgroups setup]
```

#### What is a Pod at the Kernel Level?
A Pod is not a single container. A Pod is **a set of Linux namespaces and cgroups shared by multiple containers**:
1. When a Pod initializes, the runtime creates an **Infra / Pause Container**:
   * A tiny C program that does nothing except allocate namespaces (`net`, `ipc`, `uts`, and optionally `pid`) and call `pause()`.
2. All application containers inside the Pod are joined into the **Pause container's network namespace** via:
   `setns(/proc/<pause-pid>/ns/net, CLONE_NEWNET)`
3. **Consequence:** Containers within the same Pod share the exact same `localhost`, the same IP, and the same port space.

---

### 4.3 Container Network Interface (CNI) & The K8s Networking Model

#### The 3 Golden Rules of Kubernetes Networking:
1. Every Pod gets its own real IP address (Routable inside the cluster).
2. All Pods can communicate with all other Pods on any node without NAT.
3. Agents on a node (e.g., `kubelet`) can communicate with all Pods on that same node.

#### How a Pod gets an IP (CNI Workflow):
1. `kubelet` tells CRI: "Create pod sandbox".
2. CRI calls the CNI plugin binary (e.g., `/opt/cni/bin/calico`, `cilium-cni`).
3. CNI creates a **virtual ethernet pair (`veth`)**:
   * One end (`eth0`) is moved into the Pod's network namespace.
   * The other end (`vethXXXX`) remains in the host's root network namespace.
4. An IP from the node's allocated CIDR block (IPAM plugin) is assigned to the Pod's `eth0`.
5. CNI sets up the host routing table so traffic destined for the Pod IP routes into the `veth` endpoint.

```
+------------------------------------+      +------------------------------------+
|            WORKER NODE A           |      |            WORKER NODE B           |
|                                    |      |                                    |
|   +----------------------------+   |      |   +----------------------------+   |
|   | Pod 1 (10.244.1.2)         |   |      |   | Pod 2 (10.244.2.5)         |   |
|   | [eth0]                     |   |      |   | [eth0]                     |   |
|   +---|------------------------+   |      |   +---|------------------------+   |
|       | veth-pair                  |      |       | veth-pair                  |
|   +---|------------------------+   |      |   +---|------------------------+   |
|   | [veth0a1b]                 |   |      |   | [veth9c8d]                 |   |
|   | Host Route / Bridge / eBPF |   |      |   | Host Route / Bridge / eBPF |   |
|   +---|------------------------+   |      |   +---|------------------------+   |
|       |                            |      |       |                            |
|     [eth0 of Host A]               |      |     [eth0 of Host B]               |
+-------|----------------------------+      +-------|----------------------------+
        |                                           |
        +======== Physical Network / Overlay =======+
```

#### Overlay (VXLAN/Geneve) vs. Routed (BGP/Direct) vs. eBPF:
* **Overlay (e.g., Flannel VXLAN):** Encapsulates the Pod IP packet inside an outer UDP packet on port 4789. Works on any cloud provider without network layer changes, but incurs CPU overhead for encapsulation/decapsulation.
* **Direct Routing (e.g., Calico BGP):** The node advertises its Pod CIDR to physical top-of-rack routers via BGP. Zero packet overhead, native line-rate speed.
* **eBPF (e.g., Cilium):** Attaches eBPF programs to `tc` (Traffic Control) and `XDP` (eXpress Data Path) hooks inside the Linux kernel. Bypasses the entire Linux network stack (`iptables`, `conntrack`), forwarding packets directly between socket layers.

---

### 4.4 `kube-proxy` & Service Abstraction
A `Service` with `type: ClusterIP` has an IP that **does not exist on any physical or virtual network interface**. It is a **virtual VIP**.

When a pod sends a packet to `10.96.0.10:80` (ClusterIP), `kube-proxy` ensures that the kernel rewrites the destination IP to an actual running Pod IP (`10.244.1.4:8080`) before the packet leaves the host.

#### Modes of `kube-proxy`:
1. **iptables Mode:**
   * Reads Service and EndpointSlice changes from API server.
   * Writes chains into the kernel `nat` table:
     * `PREROUTING -> KUBE-SERVICES -> KUBE-SVC-XXXX -> KUBE-SEP-XXXX (DNAT to Pod IP)`.
   * Random load balancing is achieved using the iptables `statistic` module (`--mode random --probability 0.5`).
   * **Limitation:** Scale bottleneck. Traversing $O(N)$ sequential iptables rules with 10,000+ services degrades packet throughput.
2. **IPVS (IP Virtual Server) Mode:**
   * Uses Linux LVS (Layer 4 transport load balancer) inside Netfilter.
   * Stores VIPs and backends in in-kernel **Hash Tables** ($O(1)$ lookup time). Supports advanced balancing (least connection, round-robin, weighted).
3. **eBPF Mode (Cilium replacement):**
   * Eliminates `kube-proxy` entirely.
   * Intercepts `connect()` syscall at the socket layer (`sock_ops`). When a container calls `connect(10.96.0.10:80)`, eBPF transparently mutates the destination address in the socket structure before the packet is even created.

---

## 5. End-to-End Execution Trace: `kubectl apply -f deployment.yaml`

What happens step-by-step when you submit a Deployment?

```mermaid
sequenceDiagram
    autonumber
    actor Admin as User (kubectl)
    participant API as kube-apiserver
    participant ETCD as etcd
    participant KCM as kube-controller-mgr
    participant Sched as kube-scheduler
    participant Kubelet as kubelet (Node A)
    participant Runtime as containerd / runc
    participant CNI as CNI Plugin

    Admin->>API: POST /apis/apps/v1/namespaces/default/deployments
    Note over API: AuthN -> AuthZ -> Mutating -> Schema -> Validating
    API->>ETCD: Commit Deployment resource (Revision: 101)
    ETCD-->>API: OK

    Note over KCM: DeploymentController Informer fires
    KCM->>API: POST /apis/apps/v1/replicasets (Desired: 3)
    API->>ETCD: Commit ReplicaSet
    Note over KCM: ReplicaSetController Informer fires
    KCM->>API: POST /api/v1/pods (Pod 1, 2, 3 - spec.nodeName="")
    API->>ETCD: Commit Pods (Pending state)

    Note over Sched: Scheduler Informer fires on unscheduled pods
    Note over Sched: 1. Filter nodes (CPU, Mem, Taints)<br/>2. Score nodes (Locality, Topology)
    Sched->>API: POST /api/v1/bindings (Set Pod 1 nodeName = Node A)
    API->>ETCD: Commit Binding

    Note over Kubelet: Kubelet Informer watches pods on Node A
    Kubelet->>Runtime: RunPodSandbox (gRPC CRI)
    Runtime->>CNI: AddNetworkList (Create veth, allocate IP)
    CNI-->>Runtime: IP: 10.244.1.5
    Runtime-->>Kubelet: Sandbox Ready (Pause container active)
    Kubelet->>Runtime: PullImage (app:v1)
    Runtime-->>Kubelet: Image cached
    Kubelet->>Runtime: CreateContainer + StartContainer
    Runtime->>Runtime: runc clone() namespaces & apply cgroups
    Kubelet->>API: PATCH /api/v1/pods/pod1/status (Running, IP: 10.244.1.5)
    API->>ETCD: Commit Status
```

---

## 6. Linux Kernel Primitives: The Foundation of Containers

Containers do not exist as physical objects in the Linux kernel. A container is simply a standard Linux process governed by two isolation features:

### 6.1 Namespaces (What the process can SEE):
| Namespace | Flag | Isolation Boundary |
|---|---|---|
| **PID** | `CLONE_NEWPID` | Process IDs (container PID 1 is host PID 34521) |
| **NET** | `CLONE_NEWNET` | IP addresses, routing tables, iptables, ports |
| **MNT** | `CLONE_NEWNS` | File system mount points (rootfs via `pivot_root`) |
| **IPC** | `CLONE_NEWIPC` | POSIX message queues, shared memory segments |
| **UTS** | `CLONE_NEWUTS` | Hostname and NIS domain name |
| **USER** | `CLONE_NEWUSER`| UID/GID mapping (root in container is non-root on host) |
| **CGROUP**| `CLONE_NEWCGROUP`| Cgroup hierarchy visibility |

### 6.2 Control Groups (cgroups v1/v2 - What the process can USE):
* **CPU Limits:** Configured via CFS (Completely Fair Scheduler) quota:
  * `cpu.cfs_quota_us` / `cpu.cfs_period_us`.
  * E.g., `500m` CPU on a `100ms` period sets quota to `50,000us`. If the process consumes 50ms within 100ms, the kernel throttles it until the next period.
* **Memory Limits:** Configured via `memory.max` (cgroups v2) or `memory.limit_in_bytes` (cgroups v1).
  * If memory usage breaches `limits.memory`, the Linux kernel triggers the **OOM Killer** (`Out-Of-Memory Killer`). The process with the highest `oom_score` is sent `SIGKILL` (Exit Code 137).

### 6.3 Kubernetes QoS Classes & OOM Score Calculation:
| QoS Class | Condition | Kernel `oom_score_adj` | Kill Priority |
|---|---|---|---|
| **Guaranteed** | `requests == limits` for both CPU & Memory | `-997` | Killed last |
| **Burstable** | `requests < limits` | `min(max(2, 1000 - (1000 * req) / total), 999)` | Killed on memory pressure |
| **BestEffort** | No requests or limits specified | `1000` | Killed first immediately |

---

## 7. Storage Under the Hood: Container Storage Interface (CSI)

How does dynamic volume provisioning work across distributed SAN/Cloud block devices?

```mermaid
flowchart TD
    subgraph ControlPlaneStorage ["Control Plane (KCM)"]
        PVCC["PersistentVolumeController\n(Binds PVC to PV)"]
        EXTPROV["csi-provisioner\n(Calls CreateVolume on Cloud API)"]
        EXTATT["csi-attacher\n(Calls AttachDisk to Node VM)"]
    end

    subgraph NodeStorage ["Worker Node (Kubelet)"]
        KUBEVOL["Kubelet Volume Manager"]
        CSINODE["csi-driver-registrar\n(Registers node plugin via socket)"]
        CSIPLUG["CSI Node Plugin (DaemonSet)"]
    end

    PVCC --> EXTPROV
    EXTPROV -->|"Volume Created"| EXTATT
    EXTATT -->|"Disk Attached as /dev/sdX"| KUBEVOL
    KUBEVOL -->|"gRPC NodeStageVolume\n(Format ext4/xfs)"| CSIPLUG
    CSIPLUG -->|"gRPC NodePublishVolume\n(bind-mount into pod rootfs)"| CSIPLUG
```

1. **Provision:** User declares `PersistentVolumeClaim`. The `csi-provisioner` sidecar intercepts it and invokes cloud/storage APIs (e.g., AWS EBS `CreateVolume`).
2. **Attach:** `csi-attacher` instructs the hypervisor/cloud to attach `/dev/xvdf` to the worker node VM.
3. **Stage:** `kubelet` calls `NodeStageVolume` on the node's CSI plugin: formats the device with `ext4/xfs` and mounts it to a staging path (`/var/lib/kubelet/plugins/...`).
4. **Publish:** `kubelet` calls `NodePublishVolume`: performs a Linux **bind mount** from the staging path directly into the container's isolated mount namespace (`/var/lib/kubelet/pods/<pod-uid>/volumes/...`).

---

## 8. Summary Architectural Matrix

| Component | Nature | Primary Communication | State Store |
|---|---|---|---|
| **kube-apiserver** | Stateless / Scalable | HTTP/1.1, HTTP/2 REST / Protobuf | Reads/Writes to etcd |
| **etcd** | Stateful / Quorum-based | HTTP/2 gRPC Raft | BoltDB (B+ Tree local files) |
| **kube-scheduler** | Stateless Leader-Elected | Watches API Server | In-memory cache + optimistic bind |
| **kube-controller-manager** | Stateless Leader-Elected | Watches API Server (Informers) | In-memory delta queues |
| **kubelet** | Node Agent | gRPC (CRI/CSI), HTTP (APIServer) | Local state file (`/var/lib/kubelet`) |
| **kube-proxy** | Node Network Router | Watches API Server | Netfilter / IPVS / eBPF maps |
| **containerd/CRI-O** | Low-Level Runtime Mgr | gRPC over Unix Socket | `/var/run/containerd` |
