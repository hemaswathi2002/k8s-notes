IMPERATIVE VS DECLARATIVE

* **Edge-Triggered (Imperative):** *"Run 3 instances of Service A."* If a packet drops or an agent misses an event, the system drifts out of sync.
* **Level-Triggered (Declarative):** *"The desired state is 3 instances of Service A."* The system constantly inspects current 

Example 1: One-time action

kubectl create pod mypod --image=nginx

You request the creation of a Pod.
- Kubernetes creates the Pod object.
- If the container crashes, the kubelet may restart the container inside that same Pod.
- If the Pod itself is deleted, Kubernetes does not recreate it just because you originally ran kubectl create pod.

Example 2: Imperative command that sets a desired state

kubectl scale deployment ecommerce --replicas=3

You set the Deployment's replica count to 3.
- One Pod crashes.
- The Deployment controller notices the replica is missing.
- It attempts to create a replacement.
The command doesn't need to run again because the Deployment controller keeps reconciling the desired state.

The key distinction:
Concept 	    Meaning
Imperative  	Tells the system what action to perform.
Declarative  	Describes the desired state.
Reconciliation	Repeatedly works to bring actual state toward desired state.


WHY ETCD CAN'T USE TRADITONAL DATABASE? 
It must reliably store the latest cluster state while multiple Kubernetes components interact with it.
Kubernetes needs a reliable way to coordinate changes across multiple etcd members. This is where distributed consensus becomes important.

RAFT CONSENSUS ALGORITHM:

NETWORK PARTITION:
A network partition means some servers cannot communicate with the others.
It can happen because of network failures, routing problems, or connectivity issues between machines.
It does not mean that the servers have stopped running. They might still be healthy individually but unable to communicate.

CAP THEOREM:
CAP stands for:
- C — Consistency: Clients see a consistent, up-to-date view of committed data.
- A — Availability: Every request to a non-failing node receives a response, even during a partition.
- P — Partition tolerance: The system continues operating despite communication failures between groups of nodes.

Suppose Server A cannot communicate with Servers B and C.
=> Consistency + Partition tolerance
A system may reject or delay a write because it cannot confirm that a majority agrees. This protects against conflicting committed updates.

=> Availability + Partition tolerance
A system may accept updates on both sides of the partition, potentially producing conflicting versions that must be reconciled later.

WHY RAFT WITH ETCD:
Raft is a consensus algorithm. It helps multiple etcd servers agree on which updates become committed.
Consider a three-member etcd cluster:
- A is the leader.
- B and C are followers.
- A majority requires 2 out of 3 members.

IF A ISOLATED FROM B AND C 
A cannot commit new writes alone because it has no majority.
B and C can elect a new leader and continue committing writes.
When A reconnects, it catches up with the committed cluster state.

an isolated server cannot independently commit a conflicting update.
Raft uses leader election, replicated logs, and majority agreement to ensure that committed changes remain consistent.
A leader election may temporarily delay writes, but it protects the integrity of the stored state.

What would happen if Kubernetes prioritized availability instead? - Conflicts between states
Cluster components depend on a reliable source of truth about desired configuration.

Term	                  Simple meaning
etcd         	        Stores Kubernetes cluster state
Raft                	Helps etcd members agree on committed changes
Network partition    	Servers cannot communicate with each other
Consistency         	Protecting the correctness of committed data
Availability        	Responding to requests
Quorum              	A majority of cluster members
CP behavior	During a partition, some requests may fail or wait to protect consistency

A Kubernetes cluster is divided into two distinct planes:
1. **The Control Plane (The Brain):** Manages cluster state, takes scheduling decisions, and drives reconciliation.
2. **The Worker Node / Data Plane (The Muscle):** Executes the container workloads and handles actual network packet routing.

CONTROL PLANE - COMPONENTS:


KUBE-API SERVER:
1. Authentication - Who are you? - Checks your identity.
2. Authorizationn - Are you allowed? - Checks your permissions.
3. mutating Admission Controllers - Should we modify or reject this request? - Can modify the object or check policies.
4. Validation - Is the object valid? - Checks the object's structure and rules. Follow Cluster policy?
5. Persistence - Save the object in etcd.commits to etcd via gRPC.


ETCD:
A. Key-value store:
- Key: Where the information is identified.
- Value: The information stored there.
strongly consistent, distributed key-value store
Key	Value:
/registry/deployments/default/shop	   Deployment configuration
/registry/pods/default/shop-abc	       Pod configuration and recorded state
/registry/services/default/shop    	   Service configuration

=> Can keep copies across multiple machines

MVCC(Multi Version Concucurrency Control) 
Rather than thinking only about the latest value, etcd can track different versions of data over time.

Compaction removes older historical versions that are no longer retained for historical access. It does not simply delete the current value of every key.
The etcd server itself performs compaction when automatic compaction is configured. A cluster administrator can also trigger it manually using etcdctl
Optimistic Concurrency Control:
Kubernetes resources have a `metadata.resourceVersion`. Writes fail with `409 Conflict` if the version sent does not match etcd's current revision.
Eg:
1. Administrator A reads a Deployment at resource version 102.
2. Administrator B also reads version 102.
3. Administrator A updates the replica count and successfully saves it.
4. Administrator B attempts to update the old version of that object.
If B's update is based on stale state, Kubernetes can reject it with a 409 Conflict rather than silently overwriting A's change.

gRPC - how programs communicate 
watch stream - communication for updates(watch connection can use gRPC to communicate with etcd)

How does gRPC communication work?
gRPC (Google Remote Procedure Call) is a communication framework that allows one application or service to call a function on another application or service over a network

Pattern	         Client sends	   Server sends	                                Example
Unary	         One request     	One response                            	Get Pod status
Server           streaming       	One request	Multiple responses          	Receive resource updates
Client           streaming      	Multiple requests	One response        	Calculate average CPU
Bidirectional    streaming      	Multiple requests	Multiple responses   	Real-time monitoring and alerts

Suppose Computer A wants Computer B to perform an operation called GetPodStatus

1. Computer A makes a call.
   
   It requests GetPodStatus("shop-pod").
2. gRPC sends the request.
   
   It encodes the request and sends it over the network.
3. Computer B processes it.
   
   The receiving program runs the requested operation.
4. Computer B returns the result.
   
   For example, the result might say Running.
GetPodStatus("shop-pod") → Running

No other component touches etcd directly. `kube-apiserver` acts as a security gateway, schema validator, and caching proxy.


KUBE-SCHEDULER:

Plugin	                              explanation
ImageLocality	                      Can favor a node that already has the required image layers available locally.
NodeResourcesBalanced Allocation	 Can favor a node with a more balanced CPU and memory utilization ratio.
PodTopologySpread	                 Helps distribute Pods across specified topology domains, such as availability zones or nodes.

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


KUBE-CONTROLLER MANAGER:


Controllers do not continuously poll the API server. USES CLIENT-GO INFORMER
independent control loops 
* **DeploymentController:** Watches Deployments, creates/updates ReplicaSets.
* **ReplicaSetController:** Watches ReplicaSets, creates/deletes raw Pods.
* **NodeLifecycleController:** Evicts pods when node heartbeats stop arriving (after grace period).
* **EndpointSliceController:** Translates Pod IP changes into EndpointSlice objects for network routing(Contains the matching network endpoints, such as their IP addresses and ports, and is associated with the Service.)

=> Reflector: Performs an initial LIST and then WATCH operations to obtain resource information and changes from the Kubernetes API server.
=> DeltaFIFO: Queues resource changes, such as additions, updates, and deletions, for the informer to process.
=> Local Cache / Indexer: Stores resource objects in memory and supports efficient lookups and indexing.
=> Event Handler: Receives informer notifications and enqueues resource keys, commonly in namespace/name format, into the controller's workqueue.
=> Workqueue: Holds keys representing resources that need reconciliation. Multiple changes to a resource may be coalesced into one queued item.
=> Worker: Takes a key from the queue and runs the reconciliation logic.
=> Reconciliation: Compares the desired state with the observed state and creates, updates, or deletes resources through the API server as needed.

EXAMPLE:
Desired state: 3 replicas.
Actual state: 2 Pods.
The Reflector watches for resource changes.
The informer processes changes and updates its cache.
An event handler adds the relevant resource key to the workqueue.
A worker reads the current state from the cache.
The controller identifies that one Pod is missing.
The controller requests the necessary change through the API server.
The informer observes subsequent changes, and reconciliation continues until the desired state is achieved.

WATCHER doesn't repeatedly ask the API server, "Anything changed? Anything changed?"
It establishes a watch request and receives events when changes occur.

For example:
- 10:00 — Watch starts.
- 10:01 — No changes; it waits.
- 10:02 — A Pod is created; it receives an event.
- 10:03 — No changes; it waits.
- 10:04 — A Pod is deleted; it receives an event.

NODE PLANE - COMPONENTS:

KUBELET:


The kubelet is an agent that runs on every Kubernetes worker node. It makes sure the Pods assigned to that node are running as expected.
kubelet runs as a host-level process, often managed by systemd.

Kubernetes needs an agent to tell the runtime which Pods to run, The agent is Kubelet(if it is placed inside pod, again it needs some agent to start it)

=> Linux boots.
=> systemd starts kubelet.
=> Kubelet connects to the Kubernetes API server.
=> Kubelet identifies the Pods assigned to its node.
=> Kubelet asks the container runtime to create or update the required containers.
=> Kubelet continues checking whether the actual state matches the desired state.

CONTAINER RUNTIME(CRI AND OCI):


does not manage Linux namespaces or cgroups directly, speaks through Container Runtime Interface 
CRI — the communication language between kubelet and the runtime
containerd — manages the container's lifecycle.
runc — helps create the isolated container process.

A Pod sandbox is the environment that the container runtime creates for a Pod before running its application containers.

Think of a Pod as a small house.
- Pod sandbox: The house's foundation and shared environment.
- Pause container: A tiny helper container commonly used to keep that environment, especially the network namespace, alive.
- Application containers: The people living inside the house.
Let's understand why Kubernetes needs this.
2. Why do we need a Pod sandbox?
Imagine a Pod contains two containers:
- Container A: Frontend
- Container B: Sidecar proxy
Both containers need to communicate with each other using localhost.

Kubernetes allows containers in the same Pod to share a network namespace. That means they can share the same Pod IP address and communicate through localhost.

Who creates and maintains that shared network environment?
The container runtime creates a Pod sandbox to establish the Pod's environment, including its networking setup.
In common Linux implementations, a pause container helps keep the network namespace alive.

Suppose Kubernetes starts a Pod.
1. The kubelet asks the container runtime to create the Pod sandbox.
2. The runtime sets up the sandbox and its networking.
3. In common Linux implementations, the runtime starts a pause container.
4. The application containers are started in the sandbox's shared network namespace.
5. The application containers can use the same Pod IP and communicate through localhost

The pause container does not run your application, route all application traffic by itself, or create the whole Kubernetes Pod. It is a small infrastructure helper used by common container-runtime implementations.

CNI:


kubelet(Requests Pod sandbox creation) => CRI → container runtime(Prepares the Pod sandbox)
The container runtime invokes the configured networking plugin to set up the Pod's network.
Examples include Calico and Cilium
The plugin is responsible for configuring networking, which can include creating interfaces, allocating an IP and setting up routes.

It creates a virtual ethernet.
Pod's network namespace (eth0) The Pod's network interface => Virtual Ethernet cable (veth pair)Worker node's network namespace
                                                             vethXXXX
                                                             The host-side interface


IP Address Management(ipam) It is the component responsible for allocating and tracking IP addresses.
Depending on the CNI implementation, IPAM may allocate addresses from a node's Pod CIDR, a plugin-managed pool, or another configured source.

worker node learns where to send packets
Suppose another process on Worker Node A wants to send a packet to 10.244.1.2.
The host's networking system needs to know how to reach that address.
The networking plugin configures the necessary routes, forwarding rules or other packet-processing mechanisms.

kubelet: asks the runtime to create the Pod sandbox.
Container runtime: invokes the networking integration.
CNI plugin: connects the Pod to the host network, commonly using a veth pair.
IPAM: allocates an IP address, such as 10.244.1.2.
Networking configuration: establishes the routes or forwarding needed to deliver packets.

Overlay networking — VXLAN or Geneve
Original packet: 10.244.1.2 → 10.244.2.5 =>Encapsulation - Wrap the original packet in an outer packet - Outer destination: Worker Node B

The physical network might know how to reach the worker nodes but not know how to route individual Pod IP addresses.
The overlay solves this by wrapping the Pod packet inside a packet addressed to the destination worker.

Original packet:
Source IP:      10.244.1.2
Destination IP: 10.244.2.5

Outer packet:
Source IP:      Worker A's IP
Destination IP: Worker B's IP
UDP destination port: 4789 (commonly used by VXLAN)

VXLAN commonly uses UDP port 4789. Geneve is another encapsulation protocol, with UDP port 6081 as its default.

Direct routing — BGP or native routing
Now imagine the delivery company already knows the exact road to every destination. There is no need to put the parcel inside another outer package.
Suppose:
- Worker A owns Pod network 10.244.1.0/24.
- Worker B owns Pod network 10.244.2.0/24.
The network learns that Worker B is responsible for 10.244.2.0/24.

BGP (Border Gateway Protocol) lets routers exchange information about which network prefixes they can reach.
For example, a networking solution such as Calico can advertise Pod CIDR routes using BGP. Depending on the deployment, those routes may be exchanged with other nodes or with physical routers.
Once the route is known, packets can be forwarded directly toward the correct node.

eBPF — programmable networking inside the Linux kernel
Imagine a security guard inside a building who checks each visitor and decides where they should go, without sending every visitor to a separate office for inspection.
eBPF lets networking software run small, verified programs at specific points inside the Linux kernel. These programs can inspect packets, enforce policies and make forwarding decisions.
Cilium is a popular Kubernetes networking solution that uses eBPF.

Pod A sends a packet
1. Destination: Pod B    => eBPF program in the Linux kernel -Examines traffic and applies configured 


2. logicPolicy Allow or deny traffic
&&
 Forwarding
Choose how traffic proceeds

3. Packet continues toward Pod B


Feature	                    Overlay (VXLAN)	              Direct routing (BGP/native)	       eBPF
Basic idea	                Wrap the packet	                Route the original packet	Run programmable kernel logic
Extra overlay headers      	Yes	                                No                     	Depends on the design
Main requirement	        Reachable node network	          Appropriate Pod routes	Supported kernel and configured programs
Example	Flannel VXLAN	    Calico                              BGP	                        Cilium
What it describes	        Packet transport	                Packet routing	        Packet processing


KUBE PROXY & SERVICE ABSTRACTION:


clusterIp - The Service IP remains stable even when Pods change.
Watches Service and EndpointSlice updates from the Kubernetes API server.
Identifies the Service IP, ports and available backend endpoints.
Programs networking rules or kernel load-balancing structures.
The Linux kernel uses these rules to direct traffic to a selected backend Pod.

DNAT (Destination Network Address Translation): Rewrites the destination IP address and, when needed, the destination port so traffic can reach the selected backend.

Modes of Service forwarding
A. iptables mode
- kube-proxy creates rules in the Linux kernel's Netfilter/iptables infrastructure.
- Rules direct traffic from a ClusterIP to one of its backend Pods.
- Probabilistic rules can distribute connections among endpoints.
PREROUTING
    |
    v
KUBE-SERVICES
    |
    v
Service-specific chain
    |
    v
Endpoint-specific chain
    |
    v
DNAT to backend Pod IP:port


- Service: Provides a stable endpoint for accessing Pods.
- ClusterIP: Virtual IP used to access a Service.
- EndpointSlice: Contains information about backend endpoints.
- kube-proxy: Programs networking state for Service forwarding in its supported modes.
- DNAT: Rewrites the packet's destination to reach a selected backend.
- iptables: Uses Netfilter rules and chains.
- IPVS: Uses Linux kernel load-balancing functionality.
- eBPF: Enables programmable kernel networking; Cilium can use it as a kube-proxy replacement.

A. iptables mode
- kube-proxy creates rules in the Linux kernel's Netfilter/iptables infrastructure.
- Rules direct traffic from a ClusterIP to one of its backend Pods.
- Probabilistic rules can distribute connections among endpoints.
Simplified rule flow:
PREROUTING
    |
    v
KUBE-SERVICES
    |
    v
Service-specific chain
    |
    v
Endpoint-specific chain
    |
    v
DNAT to backend Pod IP:port


IPVS mode
IPVS (IP Virtual Server) is a Linux kernel Layer 4 load-balancing facility.
- kube-proxy configures virtual services and their backend servers.
- IPVS uses kernel data structures optimized for service and backend lookup.


eBPF mode — Cilium
eBPF (extended Berkeley Packet Filter) allows verified programs to execute at supported Linux kernel hooks.
Cilium can use eBPF to implement Kubernetes Service networking and replace kube-proxy in supported configurations.
- The Cilium agent watches Kubernetes resources and maintains networking state.
- eBPF programs use that state to select backend Pods and handle Service traffic.
- Depending on the configuration, processing can occur at socket-level or packet-level hooks.
- eBPF can also support network policies, load balancing and observability.

Service: Provides a stable endpoint for accessing Pods.


ClusterIP: Virtual IP used to access a Service.


EndpointSlice: Contains information about backend endpoints.
kube-proxy: Programs networking state for Service forwarding in its supported modes.
DNAT: Rewrites the packet's destination to reach a selected backend.
iptables: Uses Netfilter rules and chains.
IPVS: Uses Linux kernel load-balancing functionality.
eBPF: Enables programmable kernel networking; Cilium can use it as a kube-proxy replacement.