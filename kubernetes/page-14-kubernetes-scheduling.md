---
description: 'Schedule Pod: Run a Pod in a Particular Worker Node'
---

# Page 14: Kubernetes Scheduling

Index:

[How kube-scheduler Works](page-14-kubernetes-scheduling.md#kube-scheduler)

[nodeName and nodeSelector](page-14-kubernetes-scheduling.md#nodename-and-nodeselector)

[Affinity & AntiAffinity](page-14-kubernetes-scheduling.md#nodeaffinity-and-antiaffinity)

[Inter-pod affinity and anti-affinity](page-14-kubernetes-scheduling.md#inter-pod-affinity-and-anti-affinity)

[Taint and Toleration](page-14-kubernetes-scheduling.md#taint-and-toleration)

[Topology Spread Constraints](page-14-kubernetes-scheduling.md#topology-spread-constraints)

[References](page-14-kubernetes-scheduling.md#references)

## kube-scheduler

It is a Control Plane component whose main purpose is to schedule the unassigned pods to the suitable or available Worker Nodes. A scheduler watches for newly created Pods that have no Node assigned. For every Pod that the scheduler discovers, the scheduler becomes responsible for finding the best Node for that Pod to run on.

Now, How these Worker Nodes are selected for the Pod?

1. Queueing: The **scheduler** watches for unscheduled Pods and puts them into scheduling queues (such as active, back-off, or unschedulable) so priority-sorted Pods are handled in order.&#x20;
2. kube-scheduler then selects a node for the pod in a 2-step operation:
   1. Filtering
   2. Scoring

The _filtering_ step **finds the set of Nodes where it's feasible to schedule the Pod.** For example, the **`PodFitsResources`** filter checks whether a candidate Node has enough available resources to meet a Pod's specific resource requests. \
After this step, the **node list** contains any suitable Nodes; often, there will be more than one. If the l**ist is empty,** that Pod isn't (yet) schedulable. The Pod stays `Pending` (and may trigger **post-filter preemption for higher-priority Pods** or signal a cluster autoscaler to add nodes). \
**Preemption** is the process of terminating Pods with lower <a href="https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#pod-priority" target="_blank">Priority</a> so that Pods with higher Priority can schedule on Nodes. **Eviction** is the process of terminating one or more Pods on Nodes.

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

Once the ideal node is identified, the scheduler reserves the resource allocation in its internal snapshot and updates the Pod’s nodeName binding via the API server using `specs.nodeName` attribute, where it is then persisted in `etcd`.\
The `kubelet` on that worker node notices the assigned Pod and starts the containers.

<mark style="color:red;">**NOTE**</mark>: If kube-scheduler is not deployed, no Pods will get deployed and will remain in Pending State.



While the `kube-scheduler` makes intelligent, **automated** decisions based on resources and health, administrators can influence or explicitly control where Pods are placed using several mechanisms. These allow for precise infrastructure management and workload isolation:

## Scheduling Influence Techniques:

* **nodeName:** The most direct method. By setting **`nodeName`** in the Pod specification, you bypass the scheduler entirely and force the Pod to bind to a specific node by name. This is generally used for debugging or specialized hardware requirements.
* **nodeSelector:** A simple, **label-based** approach. By defining a **`nodeSelector`** in the Pod spec, you instruct the scheduler to only consider nodes that possess a specific set of labels.
* **Node Affinity:** A more **expressive** evolution of `nodeSelector`. It allows for "**soft**" preferences (`preferredDuringSchedulingIgnoredDuringExecution`) and "**hard**" requirements (`requiredDuringSchedulingIgnoredDuringExecution`), as well as support for operators like `In`, `NotIn`, `Exists`, and `DoesNotExist`.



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



### NodeAffinity & AntiAffinity

##### **Node Affinity**

Node affinity is conceptually similar to `nodeSelector`, allowing you to constrain which nodes your Pod can be scheduled on based on node labels. But it is even more **flexible and** expressive in terms of using those labels.

You can specify node affinities using the **`.spec.affinity.nodeAffinity`** field in your Pod spec.

It supports both hard and soft requirements, unlike nodeSelector which is rigid and uses hard requirements(they need to be met) for selecting the nodes. Soft Requirements are softer in nature as in they only define preferences, so that even if node with defined labels are not found, the pod will still be scheduled on other nodes.

"**soft**" preferences: (`preferredDuringScheduling`**`Ignored`**`DuringExecution`): The scheduler tries to find a node that meets the rule. If a matching node is not available, the scheduler still schedules the Pod. and \
"**hard**" requirements: (`requiredDuringScheduling`**`Ignored`**`DuringExecution`): The scheduler can't schedule the Pod unless the rule is met. This **functions like `nodeSelector`**, but with a more expressive syntax.

> **NOTE**: `IgnoredDuringExecution` means that if the node labels change after Kubernetes schedules the Pod, the Pod continues to run.

{% code title="" overflow="wrap" %}
```yaml
nodeSelector
# A node must have both labels (disk=ssd AND env=prod). If no node has both, the Pod stays in Pending.  
spec:
  nodeSelector:
    disk: ssd
    env: prod


nodeAffinity with preferredDuringSchedulingIgnoredDuringExecution
disk: ssd or env: hdd    # either of one, will schedule pod on them, also ill schedule if both on same. Also., schedule on soiem other node, if no lable is fomd.
• Node has only disk: ssd: Gets a score of 50 → Scheduled.
• Node has only env: hdd: Gets a score of 50 → Scheduled.
• Node has BOTH (disk: ssd AND env: hdd): Gets a combined score of 100 (50 + 50) → Highest priority, scheduled first!
• No node has either label: Gets a score of 0, and because it is a preferred (soft) rule, Kubernetes still schedules the Pod on any available node.


```
{% endcode %}

**Node affinity weight (OPTIONAL)**: You can specify a `weight` between 1 and 100 for each instance of the `preferredDuringSchedulingIgnoredDuringExecution` affinity type. \
When the scheduler finds nodes that meet all the other scheduling requirements of the Pod, the scheduler iterates through every preferred rule that the node satisfies and adds the value of the `weight` for that expression to a sum.

The final sum is added to the score of other priority functions for the node. Nodes with the highest total score are prioritized when the scheduler makes a scheduling decision for the Pod.

You can also use the **`operator`** field to specify a logical operator for Kubernetes to use when interpreting the rules. You can use **`In`**, **`NotIn`**, **`Exists`**, **`DoesNotExist`**, **`Gt`** and **`Lt`**.

{% code title="" overflow="wrap" %}
```yaml
# nodeAffinity
# You can specify node affinities using the .spec.affinity.nodeAffinity field in your Pod specs.

apiVersion: v1
kind: Pod
metadata:
  name: with-node-affinity
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: topology.kubernetes.io/zone
            operator: In
            values:
            - antarctica-east1
            - antarctica-west1
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 8
        preference:
          matchExpressions:
          - key: another-node-label-key
            operator: In
            values:
            - another-node-label-value
  containers:
  - name: with-node-affinity
    image: registry.k8s.io/pause:3.8


```
{% endcode %}

#### Operators

The following are all the logical operators that you can use in the `operator` field for `nodeAffinity` and `podAffinity` mentioned above.

| Operator       | Behavior                                                        |
| -------------- | --------------------------------------------------------------- |
| `In`           | The label value is present in the supplied set of strings       |
| `NotIn`        | The label value is not contained in the supplied set of strings |
| `Exists`       | A label with this key exists on the object                      |
| `DoesNotExist` | No label with this key exists on the object                     |

The following operators can only be used with `nodeAffinity`. \
`Gt` and `Lt` operators **will not work** with **non-integer** values. If the given value doesn't parse as an integer, the **Pod will fail to get scheduled.**

| Operator | Behavior                                                                                                                                                         |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Gt`     | The field value will be parsed as an integer, and the integer that results from parsing the value of a label named by this selector is greater than this integer |
| `Lt`     | The field value will be parsed as an integer, and the integer that results from parsing the value of a label named by this selector is less than this integer    |

`NotIn` and `DoesNotExist` allow you to define **node anti-affinity behavior.** Alternatively, you can use node taints to repel Pods from specific nodes.

Affinity: schedule pods on specific nodes\
Anit-Affinity: Do not schedule pods on these specifc nodes. Repel pods from specific nodes.



### Inter-pod affinity and anti-affinity <a href="#inter-pod-affinity-and-anti-affinity" id="inter-pod-affinity-and-anti-affinity"></a>

They allows us to define, how pods should be scheduled relative to the other pods running on a particular node.

> ##### Note:
>
> Inter-pod affinity and anti-affinity require substantial amounts of processing which can slow down scheduling in large clusters significantly. We do not recommend using them in clusters larger than several hundred nodes.

Similar to node affinity, are two types of Pod affinity and anti-affinity as follows:

* `requiredDuringSchedulingIgnoredDuringExecution`
* `preferredDuringSchedulingIgnoredDuringExecution`





### Taint and Toleration:











### Topology Spread Constraints

Pod Topology Spread Constraints (**`topologySpreadConstraints`**) control how Pods are distributed across failure domains—like regions, availability zones, or individual nodes—to ensure high availability and even resource usage.

&#x20;To use it: **`.spec.topologySpreadConstraints`** field in your Pod spec.

Topology Spread Constraints let you define an exact **maximum imbalance (`maxSkew`)** across your cluster. Configuration components:

* **`maxSkew`** defines Maximum allowed difference in Pod count between the busiest domain and the least busy domain. `1` (means the difference between zones can never exceed 1 Pod).
* `topologyKey` The **node label** that defines your failure domains. eg: `topology.kubernetes.io/zone` (zones) or `kubernetes.io/hostname` (nodes).
* `whenUnsatisfiable` What the scheduler does if placing the Pod would break maxSkew.                       • `DoNotSchedule` (Hard rule — Pod stays Pending)\
  • `ScheduleAnyway` (Soft rule — tries to minimize skew, schedules anyway)
* `labelSelector` Selects which group of Pods should be counted and spread out. eg: **`matchLabels: { app: web }`**

{% code title="" overflow="wrap" %}
```yaml
spec:
  topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: web
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels:
        app: web

```
{% endcode %}

How `maxSkew` Works

Imagine you have **3 Availability Zones** (`zone-a`, `zone-b`, `zone-c`) and deploy **4 replicas** of `app: web` with `maxSkew: 1`:

1. **Pod 1** goes to `zone-a` → Distribution: `[1, 0, 0]` (Skew = `1 - 0 = 1` ≤ 1, valid)
2. **Pod 2** goes to `zone-b` → Distribution: `[1, 1, 0]` (Skew = `1 - 0 = 1` ≤ 1, valid)
3. **Pod 3** goes to `zone-c` → Distribution: `[1, 1, 1]` (Skew = `1 - 1 = 0` ≤ 1, valid)
4. **Pod 4** can go to _any_ zone, e.g., `zone-a` → Distribution: `[2, 1, 1]` (Skew = `2 - 1 = 1` ≤ 1, valid)
5. **Pod 5** **cannot** go to `zone-a` (that would make `[3, 1, 1]`, skew = `2 > 1`), so it **must** go to `zone-b` or `zone-c`.

















##### References:&#x20;

Kubernetes [Well-Known Labels, Annotations and Taints](http://kubernetes.io/docs/reference/labels-annotations-taints/)
