---
description: 'Schedule Pod: Run a Pod in a Particular Worker Node'
---

# Page 13: Kubernetes Scheduling

Index:

[How kube-scheduler Works](page-13-kubernetes-scheduling.md#kube-scheduler)

[nodeName and nodeSelector](page-13-kubernetes-scheduling.md#nodename-and-nodeselector)

[Affinity & AntiAffinity](page-13-kubernetes-scheduling.md#nodeaffinity-and-antiaffinity)

[Inter-pod affinity and anti-affinity](page-13-kubernetes-scheduling.md#inter-pod-affinity-and-anti-affinity)

[Taint and Toleration](page-13-kubernetes-scheduling.md#taint-and-toleration)

[Topology Spread Constraints](page-13-kubernetes-scheduling.md#topology-spread-constraints)

[References](page-13-kubernetes-scheduling.md#references)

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



<mark style="color:red;">**NOTE**</mark>: Considering the pod and node have same resources to start with, **empty node always scores higher on free resources than a node that already has a pod.**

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
kubectl label node <node-name> Key:Value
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

Pod scheduling in relation to another Pod. They allows us to define, how pods should be scheduled relative to the other pods, running on a particular node.&#x20;

**NOTE**: If that **prerequisite POD** is not present beforehand, the new pod will <mark style="color:red;">**FAIL**</mark>.

You want the pods to run close together because they perform better. eg: you may want the backend application pod to be scheduled on the same node having database pod to reduce network hops.

**How It Works:**  uses **`spec.affinity.podAffinity:`**\
kube-scheduler looks at the labels on already-running pods inside a **topology domain** (defined by `topologyKey`) and schedule the new pod on the node which have pods with label selectors match.

Similar to node affinity, are **two types** of Pod affinity :

* **`required`**`DuringScheduling`**`Ignored`**`DuringExecution` : Hard Rule&#x20;
* **`preferred`**`DuringScheduling`**`Ignored`**`DuringExecution` : Soft Rule

{% code title="" overflow="wrap" expandable="true" %}
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: backend-app
spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - database
          topologyKey: kubernetes.io/hostname
  containers:
    - name: api
      image: example/backend:latest

```
{% endcode %}

The `topologyKey` : It specifies a node label key that the scheduler uses to group nodes into logical domains. defines the "scope" or "boundary" for scheduling decisions. \
The scheduler ensures that the new pod is placed on a node where other pods meet your criteria _within_ that specific topology domain.

**Defining Failure Domains:** It allows you to tell the Kubernetes scheduler which nodes belong together. For example, if you set `topologyKey: kubernetes.io/hostname`, the scheduler treats each individual node as a unique domain. If you set `topologyKey: topology.kubernetes.io/zone`, the scheduler treats all nodes sharing the same zone label as a single domain.

**Commonly Used Keys:**

* `kubernetes.io/hostname`: Targets individual nodes.
* `topology.kubernetes.io/zone`: Targets availability zones (used for high availability).
* `topology.kubernetes.io/region`: Targets geographic regions.



> ##### Note:
>
> Inter-pod affinity and anti-affinity require substantial amounts of processing which can slow down scheduling in large clusters significantly. We do not recommend using them in clusters larger than several hundred nodes.



**Pod anti-affinity**: you want pods to never be close to each other so a node failure doesn't kill your whole workload.

[**EXAMPLE**](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#more-practical-use-cases)**:  Pod-affinity & anti-affinity**

imagine a **three-node cluster**. You use the cluster to run a web application and also an in-memory cache (such as Redis). For this example, also assume that latency between the web application and the memory cache should be as low as is practical. You could use inter-pod affinity and anti-affinity to co-locate the web servers with the cache as much as possible.

* A web application depends on Redis.
* ﻿﻿Each application is deployed with 3 replicas
* ﻿﻿No two Redis or webapp replicas should run on same node
* ﻿﻿All webapp instances should be deployed along side Redis cache to reduce the latency

{% code title="" overflow="wrap" expandable="true" %}
```yaml
# Deployment for the Redis cache, the replicas get the label app=store. 
# The podAntiAffinity rule tells the scheduler to avoid placing multiple replicas with the app=store label on a single node. This creates each cache in a separate node.

kind: Deployment
metadata:
  name: redis-cache
spec:
  selector:
    matchLabels:
      app: store
  replicas: 3
  template:
    metadata:
      labels:
        app: store
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - store
            topologyKey: "kubernetes.io/hostname"    # it means all nodes.
      containers:
      - name: redis-server
        image: redis:3.2-alpine

---
# Deployment for the web servers creates replicas with the label app=web-store. 
# The Pod-affinity rule tells the scheduler to place each replica on a node that has a Pod with the label app=store. The Pod anti-affinity rule tells the scheduler never to place multiple app=web-store servers on a single node.

apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-server
spec:
  selector:
    matchLabels:
      app: web-store
  replicas: 3
  template:
    metadata:
      labels:
        app: web-store
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - web-store
            topologyKey: "kubernetes.io/hostname"
        podAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - store
            topologyKey: "kubernetes.io/hostname"
      containers:
      - name: web-app
        image: nginx:1.16-alpine
        
```
{% endcode %}

| node-1        | node-2        | node-3        |
| ------------- | ------------- | ------------- |
| _webserver-1_ | _webserver-2_ | _webserver-3_ |
| _cache-1_     | _cache-2_     | _cache-3_     |



#### &#x20;<mark style="color:red;">Using</mark> `nodeName` <mark style="color:red;">overrules using</mark> `nodeSelector` <mark style="color:red;">or affinity and anti-affinity rules.</mark>

<br>









### Taint and Toleration:

#### Taint (Lock)

Applied at node level. Allows node to **repel** pod. Cluster master node is tainted by-default, and therefore repels all the worker pods in normal scenarios (unless toleration is provided to worker pods or using nodeName as selector).\
Opposite to Node Affinity where pod is attracted towards Node.

{% code title="" overflow="wrap" expandable="true" %}
```bash
kubectl describe node <node_name> | grep -i taint       # check for Taint

#Add taint
kubectl taint nodes <node-name> key=value:<taint-effect>
kubectl taint nodes node1 key1=value1:NoSchedule

#Remove taint (use "-" at last)
kubectl taint nodes <node-name> key=value:<taint-effect>-
kubectl taint nodes node1 key1=value1:NoSchedule-

```
{% endcode %}

##### Taint Effect: (Only Three)

The scheduler uses Taint Effects to determine how a Pod should be treated when it encounters a tainted node.

* **NoSchedule:** A "**hard**" requirement. Kubernetes **will not schedule** any new Pods onto a node if they do not have a matching toleration. \
  Existing Pods currently running on the node are unaffected and will continue to run even if they lack the required toleration.
* **PreferNoSchedule:** A "**soft**" requirement. The scheduler will attempt to **avoid** placing Pods on this node, but it is not a strict guarantee. \
  If there are no other suitable nodes available, the c**luster will ignore the taint** and schedule the Pods there regardless of whether they have a matching toleration.
* **NoExecute:** An active enforcement policy. Unlike the other effects, **this impacts both new and existing Pods.** \
  If a node is tainted with `NoExecute`, any Pods already running on the node that lack a matching toleration will be immediately evicted. \
  Furthermore, no new Pods can be scheduled on that node unless they have the corresponding toleration.

**Scenario:** A node already runs Pod A (no tolerations). You apply `kubectl taint nodes node1 env=prod:NoSchedule`. **What happens?** \
**Pod A continues running normally.** Only _future_ pods without `env=prod` are blocked from landing on `node1`. To kick Pod A off the node, you must use **`NoExecute`**.

#### Toleration (Key)

Applied at Pod level, using **`spec.tolerations:`**

A Pod should tolerate the Node's Taint in order to run in it.\
A toleration gives a Pod _permission_ to run on a tainted node—it does **not** force or attract the Pod onto that tainted node. The Pod is free to scheduled ie. **The Pod can be scheduled onto EITHER the tainted node (if its toleration matches) OR an untainted node.**

{% code title="" overflow="wrap" %}
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    env: test
spec:
  tolerations:
  - key: "example-key"
    operator: "Exists"
    effect: "NoSchedule"
  containers:
  - name: nginx
    image: nginx
    imagePullPolicy: IfNotPresent
  
    
---
tolerations:                # multiple toleration pod
- key: "key1"
  operator: "Equal"
  value: "value1"
  effect: "NoSchedule"
- key: "key1"
  operator: "Exists"
  effect: "NoSchedule"

```
{% endcode %}

Two most used operators here: (Can use Gt and Lt also)

Equal: default; values should be equal.

Exists: in this case no `value` should/needs-to be specified.

**Special cases:** \
If the `key` is empty, then the `operator` must be `Exists` .\
If the `effect` is empty: **???**



NOTE: <mark style="color:red;">Using</mark> `nodeName` <mark style="color:red;">overrules every other scheduling methods.</mark>

The default Kubernetes scheduler takes taints and tolerations into account when selecting a node to run a particular Pod. However, if you **manually specify the `.spec.nodeName` for a Pod**, that action bypasses the scheduler; the Pod is then bound onto the node where you assigned it, even if there are `NoSchedule` taints on that node that you selected. \
If this happens and the node also has a `NoExecute` taint set, the kubelet will eject the Pod unless there is an appropriate tolerance set.

<mark style="color:red;">**IMPORTANT:**</mark>

> &#x20;"If a cluster has both tainted and untainted nodes, where will a Pod with a matching toleration be schedule&#x64;**??**"
>
> **The Pod can be scheduled onto EITHER the tainted node (if its toleration matches) OR an untainted node.** A toleration gives a Pod _permission_ to run on a tainted node—it does **not** force or attract the Pod onto that tainted node.
>
> Example:
>
> If you taint a GPU or high-memory node (`dedicated=gpu:NoSchedule`) and add the matching toleration to your Pod, the Pod might still land on a regular untainted worker node if that node has enough CPU/memory and scores well during scheduling.
>
> How to Force Placement Onto Specific NodesTo make sure the Pod **only** lands on the tainted/dedicated nodes:
>
> 1. **Taint the dedicated nodes** (to keep unrelated pods out).
> 2. **Add a matching `toleration`** to your Pod (so it is allowed onto those tainted nodes).
> 3. <mark style="color:red;">**Add**</mark><mark style="color:red;">**&#x20;**</mark><mark style="color:red;">**`nodeSelector`**</mark><mark style="color:red;">**&#x20;**</mark><mark style="color:red;">**or**</mark><mark style="color:red;">**&#x20;**</mark><mark style="color:red;">**`nodeAffinity`**</mark> targeting a label on those dedicated nodes (so the scheduler is required to pick them rather than untainted general nodes).

##### Example Use Cases: <a href="#example-use-cases" id="example-use-cases"></a>

**Nodes with Special Hardware**: In a cluster where a small subset of nodes have specialized hardware (for example GPUs), it is desirable to keep pods that don't need the specialized hardware off of those nodes, thus leaving room for later-arriving pods that do need the specialized hardware.&#x20;

**Dedicated Nodes**: If you want to dedicate a set of nodes for exclusive use by a particular set of users, you can add a taint to those nodes (say, `kubectl taint nodes nodename dedicated=groupName:NoSchedule`) and then add a corresponding toleration to their pods.







### Topology Spread Constraints

[https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)

Pod Topology Spread Constraints (**`topologySpreadConstraints`**) control how Pods are distributed across failure domains—like regions, availability zones, or individual nodes—to ensure high availability and even resource usage.

&#x20;To use it: **`.spec.topologySpreadConstraints`** field in your Pod spec.

Topology Spread Constraints let you define an exact **maximum imbalance (`maxSkew`)** across your cluster. Configuration components:

* **`maxSkew`** defines Maximum allowed difference in Pod count between the busiest domain and the least busy domain. `1` (means the difference between zones can never exceed 1 Pod).
* `topologyKey` The **node label** that defines your failure domains. eg: `topology.kubernetes.io/zone` (zones) or `kubernetes.io/hostname` (nodes) or region ( `topology.kubernetes.io/region` )\
  It specifies a **node label key** that the scheduler uses to group nodes into logical domains. defines the "scope" or "boundary" for scheduling decisions. The scheduler uses the `topologyKey` to count how many pods are in each domain and ensures the distribution remains within your `maxSkew` limits across those domains.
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







#### <mark style="color:red;">Scenario Question: 3 Identical Nodes, 4 Identical Pods</mark>

<mark style="color:red;">**NOTE**</mark>: Considering the pod and node have same resources to start with, **empty node always scores higher on free resources than a node that already has a pod.**

**Assumptions:** All 3 nodes have identical CPU/RAM capacity, and all 4 pods have identical resource `requests`.

Case 1: Default / Automatic Scheduling

* **Outcome:** **`2 - 1 - 1`** distribution (**4 Running, 0 Pending**).
* **Scheduler Logic:**
  1. **Pods 1, 2, 3:** `kube-scheduler` uses the `LeastAllocated` scoring plugin (favors highest % of free resources). Each pod lands on an empty node (`1 - 1 - 1`).
  2. **Pod 4:** All 3 nodes now have identical remaining resources. The scheduler breaks the tie (randomly among equal top scores) and places Pod 4 on one of the nodes (`2 - 1 - 1`).
* **Exam/Interview Keyword:** Resource-based scoring (`LeastAllocated` / `NodeResourcesBalancedAllocation`).

Case 2: Hard Pod Anti-Affinity (`requiredDuringSchedulingIgnoredDuringExecution`)

* **Rule:** `topologyKey: kubernetes.io/hostname` (no two matching pods on the same node).
* **Outcome:** **`1 - 1 - 1`** distribution (**3 Running, 1 Pending**).
* **Scheduler Logic:**
  1. **Pods 1, 2, 3:** Placed one per node (`1 - 1 - 1`).
  2. **Pod 4:** During the **Filtering** phase, all 3 nodes fail the anti-affinity predicate because each already hosts a matching pod. Zero feasible nodes remain, so Pod 4 stays in **`Pending`** with a `FailedScheduling` event.
*   **Exam/Interview Keyword:** Hard filtering predicate; blocks scheduling when `Replicas > Nodes`.


*   Follow-Up Interview Questions

    **Q: What if we use&#x20;**_**Soft**_**&#x20;Pod Anti-Affinity (`preferredDuringSchedulingIgnoredDuringExecution`) instead?**

    **A:** Result is **`2 - 1 - 1` (all 4 Running)**. The scheduler avoids doubling up for Pods 1–3, then ignores the preference for Pod 4 rather than leaving it `Pending`.



Some Example of Which Scheduling Method to Use When:

| Your Goal                                                                       | Best Feature to Use                                                 | Why It Fits                                                                            |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **Keep regular pods off special nodes (GPUs, dedicated teams, draining nodes)** | Taints & Tolerations                                                | Nodes actively reject pods that lack the matching toleration.                          |
| **Dedicate nodes exclusively to one workload**                                  | Taints & Tolerations + Node Affinity                                | Taints keep other pods out; node affinity pulls your pods onto those specific nodes.   |
| **Spread replicas evenly across AZs (e.g., 6 pods across 3 AZs)**               | **Pod Topology Spread Constraints** (`topology.kubernetes.io/zone`) | Guarantees balanced counts (`maxSkew: 1`) without blocking pods once every AZ has one. |
| **Ensure zero overlap (never run two replicas on the same node)**               | **Pod Anti-Affinity** (`requiredDuringScheduling...`)               | Enforces strict 1-pod-per-domain separation.                                           |
| **Co-locate tightly coupled pods (backend + cache/DB on same node)**            | **Pod Affinity**                                                    | Attracts a pod to the node or zone where a matching pod already runs.                  |

##### Industry Use Cases:

How Teams Combine Them in Production: \
Most production deployments combine two or three rules to solve real operational problems:

1. **Dedicated AI/ML GPU Pool (Taints + Node Affinity)**
   * **Problem:** You want AI inference pods on GPU nodes, and you don't want non-AI pods crowding them out—nor do you want AI pods accidentally landing on cheap CPU nodes.
   * **Solution:** Add a **taint** on GPU nodes to keep standard pods out, add a matching **toleration** on the AI pod, and add **node affinity** (`requiredDuringScheduling...`) so the AI pod _only_ schedules onto GPU-labeled nodes.
2. **Cost-Optimized Web Tier on Spot Nodes (Topology Spread + Tolerations)**
   * **Problem:** You run 12 stateless web pods across 3 AZs using Spot instances to cut cloud bills by 60%, and you need the app to survive both an AZ failure and Spot reclamations.
   * **Solution:** Use **topology spread constraints** across both `topology.kubernetes.io/zone` and `kubernetes.io/hostname` to distribute pods evenly, paired with a **toleration** for the Spot node taint.
3. **Data Residency + Zero Single-Host Failure (Node Affinity + Pod Anti-Affinity)**
   * **Problem:** A banking microservice must stay inside India (`topology.kubernetes.io/region=ap-south-1`), and no two replicas can share a physical node.
   * **Solution:** Use **node affinity** to restrict pods to the compliant region and **pod anti-affinity** (`kubernetes.io/hostname`) to force each replica onto its own machine.









##### References:&#x20;

Kubernetes [Well-Known Labels, Annotations and Taints](http://kubernetes.io/docs/reference/labels-annotations-taints/)

kuberenetes.io/**hostname**\
kuberenetes.io/**os**\
kuberenetes.io/**arch**\
\
kuberenetes.io/**cluster-node=**

[**https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/**](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)

[https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)

[https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)

[https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)

