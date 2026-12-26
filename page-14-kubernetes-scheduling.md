---
description: 'Schedule Pod: Run a Pod in a Particular Worker Node'
---

# Page 14: Kubernetes Scheduling

1. ### nodeName and nodeSelector

kube-scheduler: It is a Control Plane component whose main purpose is to schedule the unassigned pods to the suitable or available Worker Nodes. A scheduler watches for newly created Pods that have no Node assigned. For every Pod that the scheduler discovers, the scheduler becomes responsible for finding the best Node for that Pod to run on.

Now, How these Worker Nodes are selected for the Pod?

1. Queueing: The **scheduler** watches for unscheduled Pods and puts them into scheduling queues (such as active, back-off, or unschedulable) so priority-sorted Pods are handled in order.&#x20;
2. kube-scheduler then selects a node for the pod in a 2-step operation:
   1. Filtering
   2. Scoring

The _filtering_ step **finds the set of Nodes where it's feasible to schedule the Pod.** For example, the **`PodFitsResources`** filter checks whether a candidate Node has enough available resources to meet a Pod's specific resource requests. After this step, the **node list** contains any suitable Nodes; often, there will be more than one. If the l**ist is empty,** that Pod isn't (yet) schedulable. The Pod stays `Pending` (and may trigger **post-filter preemption for higher-priority Pods** or signal a cluster autoscaler to add nodes). **Preemption** is the process of terminating Pods with lower <a href="https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#pod-priority" target="_blank">Priority</a> so that Pods with higher Priority can schedule on Nodes. **Eviction** is the process of terminating one or more Pods on Nodes.

Common checks include:

* **Resources:** Enough free CPU, memory, or requested capacity (`NodeResourcesFit` / `PodFitsResources`).
* **Schedulability & health:** Node isn't cordoned/unschedulable and doesn't fail health/pressure checks.
* **Placement rules:** Matching labels (`nodeSelector`), tolerations for taints, and host-port availability.
* **Volumes & topology:** Volume binding compatibility and topology spread constraints.

In the _scoring_ step, the scheduler **ranks** the remaining nodes **to choose the most suitable** Pod placement. The scheduler assigns a score to each Node that survived filtering, basing this score on the active scoring rules.

* **Resource balance / allocation:** For example, `LeastAllocated` favors nodes with more free headroom to spread workloads, while bin-packing strategies can pack Pods tighter to free up nodes for scale-down.
* **Image locality:** Bonus points if the container image is already cached on the node (faster startup).
* **Affinity & spread:** Preferences for node/Pod affinity or keeping replicas spread across failure domains.

Finally, kube-scheduler assigns the Pod to the Node with the highest ranking. If there is more than one node with equal scores, kube-scheduler selects one of these at random.

3. Reserving and Binding:

The scheduler reserves the allocation in its snapshot, then writes the chosen `nodeName` binding back through the API server (persisted in `etcd`).\
The `kubelet` on that worker node notices the assigned Pod and starts the containers



