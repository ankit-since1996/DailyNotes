---
description: 'Schedule Pod: Run a Pod in a Particular Worker Node'
---

# Page 14: Kubernetes Scheduling

Index:

[How kube-scheduler Works](page-14-kubernetes-scheduling.md#kube-scheduler)

[nodeName and nodeSelector](page-14-kubernetes-scheduling.md#nodename-and-nodeselector)

[nodeAffinity & antiAffinity](page-14-kubernetes-scheduling.md#nodeaffinity-and-antiaffinity)



##### kube-scheduler

It is a Control Plane component whose main purpose is to schedule the unassigned pods to the suitable or available Worker Nodes. A scheduler watches for newly created Pods that have no Node assigned. For every Pod that the scheduler discovers, the scheduler becomes responsible for finding the best Node for that Pod to run on.

Now, How these Worker Nodes are selected for the Pod?

1. Queueing: The **scheduler** watches for unscheduled Pods and puts them into scheduling queues (such as active, back-off, or unschedulable) so priority-sorted Pods are handled in order.&#x20;
2. kube-scheduler then selects a node for the pod in a 2-step operation:
   1. Filtering
   2. Scoring

The _filtering_ step **finds the set of Nodes where it's feasible to schedule the Pod.** For example, the **`PodFitsResources`** filter checks whether a candidate Node has enough available resources to meet a Pod's specific resource requests. After this step, the **node list** contains any suitable Nodes; often, there will be more than one. If the l**ist is empty,** that Pod isn't (yet) schedulable. The Pod stays `Pending` (and may trigger **post-filter preemption for higher-priority Pods** or signal a cluster autoscaler to add nodes). **Preemption** is the process of terminating Pods with lower <a href="https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#pod-priority" target="_blank">Priority</a> so that Pods with higher Priority can schedule on Nodes. **Eviction** is the process of terminating one or more Pods on Nodes.

Common filter checks include:

* **Resources:** Enough free CPU, memory, or requested capacity (`NodeResourcesFit` / `PodFitsResources`).
* **Schedulability & health:** Node isn't cordoned/unschedulable and doesn't fail health/pressure checks.
* **Placement rules:** Matching labels (`nodeSelector`), tolerations for taints, and host-port availability.
* **Volumes & topology:** Volume binding compatibility and topology spread constraints.

In the _scoring_ step, the scheduler **ranks** the remaining nodes **to choose the most suitable** Pod placement. The scheduler assigns a score to each Node that survived filtering, basing this score on the active scoring rules.

* **Resource balance / allocation:** For example, `LeastAllocated` favors nodes with more free headroom to spread workloads, while bin-packing strategies can pack Pods tighter to free up nodes for scale-down.
* **Image locality:** Bonus points if the container image is already cached on the node (faster startup).
* **Affinity & spread:** Preferences for node/Pod affinity or keeping replicas spread across failure domains.

Finally, kube-scheduler assigns the Pod to the Node with the highest ranking using `spec.nodeName` automatically. If there is more than one node with equal scores, kube-scheduler selects one of these at random.

3. Reserving and Binding:

Once the ideal node is identified, the scheduler reserves the resource allocation in its internal snapshot and updates the Pod’s nodeName binding via the API server using `specs.nodeName` attrubute, where it is then persisted in `etcd`.\
The `kubelet` on that worker node notices the assigned Pod and starts the containers.

<mark style="color:red;">**NOTE**</mark>: If kube-scheduler is not deployed, no Pods will get deployed and will remain in Pending State.



While the `kube-scheduler` makes intelligent, **automated** decisions based on resources and health, administrators can influence or explicitly control where Pods are placed using several mechanisms. These allow for precise infrastructure management and workload isolation:

#### Scheduling Influence Techniques:

* **nodeName:** The most direct method. By setting **`nodeName`** in the Pod specification, you bypass the scheduler entirely and force the Pod to bind to a specific node by name. This is generally used for debugging or specialized hardware requirements.
* **nodeSelector:** A simple, **label-based** approach. By defining a **`nodeSelector`** in the Pod spec, you instruct the scheduler to only consider nodes that possess a specific set of labels.
* **Node Affinity and Anti-Affinity:** A more **expressive** evolution of `nodeSelector`. It allows for "**soft**" preferences (`preferredDuringSchedulingIgnoredDuringExecution`) and "**hard**" requirements (`requiredDuringSchedulingIgnoredDuringExecution`), as well as support for operators like `In`, `NotIn`, `Exists`, and `DoesNotExist`.



* **Taints and Tolerations:** These work in opposition to node selectors. Taints are applied to nodes to "repel" Pods unless the Pod has a matching "toleration." This is commonly used to dedicate specific nodes to specialized workloads (e.g., GPU nodes or dedicated memory nodes).
* **Pod Affinity and Anti-Affinity:** These allow you to constrain where a Pod is scheduled based on the labels of other Pods already running on the nodes.
  * **Affinity:** Useful for keeping related microservices close to each other to minimize network latency.
  * **Anti-Affinity:** Useful for ensuring high availability by spreading replicas of a service across different nodes or availability zones.
* **Topology Spread Constraints:** This feature ensures that **Pods are evenly distributed across** defined failure domains (such as **regions**, **zones**, or **nodes**) to prevent single points of failure and ensure optimal resource utilization.

**NOTE**: Recommended approach is to use "[**labels and selectors**](page5-labels-and-selectors.md)**"** to match/select appropriate nodes.



### nodeName and nodeSelector

##### `nodeName`

When scheduler finds no nodeName, it automatically add and assigns the pod to any available node. We can schedule **Pod on Master** by using this method.

**LIMITATION**: \
• In case, no node with the mentioned name is found, scheduler will not be able to assign the node for the pod, and therefore pod will remain in `pending` state . \
• If namedNode does not have resources to accommodate the Pod, Pod will fail.

{% code title="" overflow="wrap" %}
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeName: node-001
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80

```
{% endcode %}



##### `nodeSelector`

Unlike **nodeName**, which is **immutable and unique**; Once a node is created, you cannot rename it, and no two nodes in the same cluster can share the exact same `nodeName` ,&#x20;

labels are: **mutable** and non-unique (can be similar)**;** \
You can add, edit, or delete labels on a node at any time after it has been created (e.g., using **`kubectl label node`**), and \
Multiple nodes can share identical label key-value pairs (for example, `environment=production` or `disktype=ssd`)\
**Multiple labels are supported:** A single node can have as many labels attached to it as you need.<br>

If matching nodes are not available(using labels and nodeSelector), Pod will remain in `pending` state.\
We can use any label, user defined or default/ pre-defined.

{% code title="" overflow="wrap" %}
```bash
kubectl get nodes --show-labels 
kubectl describe node <node-name>

#set/add label on node
kubectl label node <node-name> labelKey:labelValue
kubectl label node node-001 env=prod

#unset/delete the label
kubectl label node node-001 env-

#edit/overwrite the set label
kubectl label node node-001 env=stage --overwrite
 
#Some common label on nodes(incl master):
kubernetes.io/arch=amd64
kubernetes.io/hostname=name
kubernetes.io/os=linux

#Select something with the use of labels:
kubectl get nodes -l env=prod
kubectl get pods -l env=prod
kubectl get svc -l env=stage
```
{% endcode %}

{% code title="" overflow="wrap" %}
```yaml
apiVersion: v1
kind: pod
metadata:
  name: nginx
spec:
  #K8 nodeSelector can accept multiple labels,and a node has to match all of them(logical AND)
  nodeSelector:
    env: "prod"                      #if set label is env=prod
    kubernetes.io/os: "linux"        #default/pre-set lablel
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```
{% endcode %}

Kubernetes **`nodeSelector`** can accept multiple labels,and a node has to match all of them (logical **AND)**. Use **`nodeAffinity`** instead if you need `OR` logic, multiple allowed values for one key (`In`), exclusions (`NotIn` / `DoesNotExist`).



### nodeAffinity & antiAffinity



