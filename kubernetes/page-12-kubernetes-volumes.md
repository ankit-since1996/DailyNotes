# Page 12: Kubernetes Volumes

## Volume

A Kubernetes **volume** is basically a shared directory attached to a Pod so its containers can access and modify shared files just like a local filesystem. _Kubernetes volumes provide a way for containers in a Pod to access and share data_ via their filesystem directly.&#x20;

Each container in a pod, has its own [**isolated filesystem**,](page-12-kubernetes-volumes.md#why-containers-in-the-same-pod-dont-share-a-filesystem) which comes from container's image. Normally, container's filesystem is temporary—if the container crashes and restarts, any files written inside it are wiped clean. \
<mark style="color:red;">**Also, two containers in the same Pod cannot see each other's files by default.**</mark>**&#x20;Logical Isolation:** Each container runs inside its own **Linux Mount (`mnt`) Namespace**, giving it a completely private root (`/`) filesystem.

### General Understanding on Volumes (for Containers)

**Without volumes, container data is stored on the host's node local disk (hard drive/SSD),** inside a union/overlay filesystem (like `overlay2`), not just in RAM.\
Even though we call container storage "temporary" (ephemeral), it is still physically written to the node's actual storage drive—usually inside a system directory like `/var/lib/containerd` or `/var/lib/docker`.

> When Kubernetes starts a container without a volume, the container runtime sets up an **Overlay Filesystem** directly on the host machine's hard drive:
>
> * **Read-Only Image Layers:** Your base Docker image (OS files, app code) sits on the host's disk as read-only layers.
> * **Writable Container Layer:** The runtime creates a brand-new, empty folder on the host's hard drive specifically for that container. Whenever your app creates, edits, or deletes a file inside the container, it is actually writing to this folder on the host's disk.
>
>
>
> It doesn't vanish because it was in RAM—it vanishes because **Kubernetes actively deletes that writable folder** from the host's hard drive the moment the container stops, crashes, or gets replaced.
>
> \
> <mark style="color:red;">**NOTE**</mark>: When you define a `VOLUME` in a `Dockerfile` and deploy that image to Kubernetes, **Kubernetes completely ignores the `VOLUME` instruction as a persistent storage mechanism and treats that directory as ephemeral container storage.**\
> \
> <mark style="color:red;">**Best Practice:**</mark> If your image is primarily meant for Kubernetes, **omit the `VOLUME` instruction from your `Dockerfile`**. Instead, manage all storage explicitly in your Kubernetes YAML manifests using `PersistentVolumeClaims` (for durable data) or `emptyDir` (for temporary scratch space).



_<mark style="color:red;">**SIdeNote**</mark>_<mark style="color:red;">**:**</mark>\
**A "Pod" does not actually exist inside the Linux kernel — to hold a Pod's shared environment together, Kubernetes creates a hidden, lightweight container called the** `pause` **container (the Pod Sandbox).**\
In Linux, namespaces (like Network or IPC) only stay alive as long as at least one process is actively running inside them.

* **The Problem:** If your main app container crashes and restarts, its Linux namespaces would be destroyed, causing the Pod to lose its IP address and network identity.
* **The Solution (`pause` container):** Before starting your application containers, Kubernetes starts a tiny, invisible infrastructure container running a `pause` binary. Its only job is to sleep forever (`pause()`) and **own the Pod's shared namespaces**.
* **The Pod Sandbox:** The `pause` container _is_ the sandbox. When your app containers start, Kubernetes attaches them directly to the `pause` container's existing Network, IPC, and UTS namespaces. If your app crashes, the `pause` container stays alive, keeping the Pod's IP address intact.

**An IPC (Inter-Process Communication) namespace is a Linux kernel feature that isolates how processes talk to each other directly in memory.** In Kubernetes, **all containers inside the same Pod share the exact same IPC namespace** (created and held by the `pause` container), while remaining completely isolated from other Pods and the host node.  <img src="../.gitbook/assets/image (68).png" alt="" data-size="original">

<figure><img src="../.gitbook/assets/image (66).png" alt="" width="563"><figcaption></figcaption></figure>



#### Why Containers in the Same Pod Don't Share a Filesystem

A Pod creates a shared sandbox (via the `pause` container) for **Network (`net`)**, **IPC (`ipc`)**, and **UTS (`uts`)** namespaces — meaning containers share an IP address and hostname.

However, **a Pod does not share the Mount (`mnt`) namespace.** Each container runs inside its own **Linux Mount (`mnt`) Namespace**, giving it a completely private root (`/`) filesystem.

* **The Reason:** Different containers in a Pod often use different base images (e.g., Alpine vs. Ubuntu). Keeping their mount namespaces separate prevents their `/bin`, `/lib`, and `/etc` directories from overwriting or conflicting with each other.&#x20;

Because their mount namespaces are isolated, Container A cannot see Container B's `/app` directory by default.

* When you define a **Volume**, the `kubelet` creates **or** attaches a directory on the host and performs a **bind-mount** into each container's separate mount namespace.

<figure><img src="../.gitbook/assets/image (67).png" alt=""><figcaption></figcaption></figure>



## Kubernetes Volume

A Kubernetes **volume** is basically a shared directory attached to a Pod so its containers access and modify shared files just like a local filesystem. _Kubernetes volumes provide a way for containers in a Pod to access and share data_ via their file system directly.&#x20;

Each container in a pod, has its own **isolated filesystem**, which comes from container's image. Normally, container filesystem is temporary—if the container crashes and restarts, any files written inside it are wiped clean. \
<mark style="color:red;">**Also, two containers in the same Pod cannot see each other's files by default.**</mark>&#x20;

A Kubernetes **Volume** solves both problems by acting like a shared external folder plugged into the containers:

* **Access:** Your app reads and writes to it using standard file operations (like saving logs, images, or database records), completely unaware of where the physical storage lives.
* **Share:** If you mount the exact same Volume to `/logs` in Container A and `/input` in Container B, anything Container A writes to `/logs` instantly appears in Container B's `/input` folder.

Data sharing can be between different local processes within a container, or between different containers, or between Pods.

By default, every data of a container is stored exclusively inside the container's ephemeral file system. Because this ephemeral storage is tied directly to the lifecycle of the container, means that if a container crashes or gets deleted, all data stored within it is also lost.  \
It is unsuitable for applications that require data persistence, such as databases or stateful services.&#x20;

**Kubernetes Volumes** provide a mechanism to decouple the storage lifecycle from the container lifecycle, allowing data to persist across container restarts, rescheduling, or **even node failures**.

### Why volumes are important

* **Data persistence:** On-disk files in a <a href="https://kubernetes.io/docs/concepts/containers/" target="_blank">container</a> are ephemeral, which presents some problems for non-trivial applications when running in containers. One problem occurs when a container crashes or is stopped; the container state is not saved, so all of the files that were created or modified during the lifetime of the container are lost. After a crash, kubelet restarts the container with a clean state.
* **Shared storage:** Another problem occurs when multiple containers are running in a `Pod` and need to share files. It can be challenging to set up and access a shared filesystem across all of the containers.

### Three Levels of Kubernetes Storage

0\. **Container-Level Storage:** This is ephemeral storage tied strictly to the container's lifecycle; when the container stops or crashes, all data within this layer is permanently lost.

1. <mark style="color:red;">**EPHEMERAL**</mark>**&#x20;(Pod-Level Storage):** This storage is independent of the individual container lifecycle but remains bound to the Pod's lifecycle. While data persists across container restarts within the same Pod, it is destroyed the moment the Pod is deleted or terminated. This is primarily used for temporary file sharing between sidecar containers within a single Pod.
2. **Node-Level Storage (Local):** This storage exists independently of both the container and Pod lifecycles, as it is anchored to the physical storage of a specific worker node (e.g., `hostPath`). Data survives Pod rescheduling, but remains inaccessible to containers running on other nodes. Because it is tied to the physical host, the data is lost if the node itself suffers a hardware failure or is decommissioned.
3. <mark style="color:red;">**PERSISTENT**</mark>**&#x20;(Cluster-Level Storage) (External):** This storage is fully decoupled from the lifecycle of containers, Pods, and nodes. Lives outside the cluster. By utilizing shared network-attached storage or cloud-based CSI drivers, the data resides outside the cluster infrastructure. This allows multiple Pods across different nodes to access the same volume simultaneously, ensuring that data remains intact and available even if individual nodes or the entire cluster experience failures.

<mark style="color:red;">**NOTE**</mark>: A container crashing does not remove a Pod from a Node.

#### Broad Classification of volumes

Ephemeral and Persistent.

1. Volumes that **share the Pod's lifecycle:** Ephemeral Volumes\
   Kubernetes creates these volumes when the Pod starts on a node, then deletes them when the Pod is removed. configMap, secretMap, projected, emptyDir, image etc.\
   This volume is independent of container lifecycle and lives outside the containers in the POD.
2. Volumes that reference storage by location:\
   These volumes connect to **storage that exists outside the Pod**. Their data persist after the Pod is removed. hostPath, nfs, local( can only use `local` in a PersistentVolume).
3.  Volumes that use a PersistentVolumeClaim:\
    These volumes request storage from a PersistentVolumeClaim. You can only use these types in a Pod.

    * `persistentVolumeClaim`: durable storage that you request through a PersistentVolumeClaim.
    * [`ephemeral`](https://kubernetes.io/docs/reference/storage/volume-types/#ephemeral): a PersistentVolumeClaim that Kubernetes creates and deletes with the Pod.

    \
    The PersistentVolumeClaim binds to a PersistentVolume, which provides the underlying storage. A PersistentVolume can use these non-legacy types, like nfs, local, csi(recommended)
4. Volumes from out-of-tree plugins:\
   These types use out-of-tree <a href="https://kubernetes.io/docs/reference/glossary/?all=true#term-volume-plugin" target="_blank">volume plugins</a>. These are plugins developed by storage vendors outside of the Kubernetes code base. \
   You can use these types in a Pod or in a PersistentVolume.
   * [`csi`](https://kubernetes.io/docs/concepts/storage/volumes/#csi): a driver that implements the <a href="https://kubernetes.io/docs/concepts/storage/volumes/#csi" target="_blank">Container Storage Interface</a> (CSI).



### **Use volumes in Containers**

**DECLARE** and then **MOUNT** in container, using **Pod** manifest file.

1. **Declare volume**: declare volume using `spec.volumes` . It can take multiple volumes as array.
2. **Mount:** mount a volume to the container using `spec.container.volumeMounts` at  `mountPath` location.

* **Mapping Logic**: The `name` field in `volumeMounts` must match the `name` defined in the `volumes` list to **establish the connection** between the storage resource and the container directory.
* **Flexibility**: You can define **multiple entries** in both the `volumes` and `volumeMounts` arrays, allowing a single container to mount multiple storage sources simultaneously for different application requirements.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-example-pod
spec:
  containers:
  - name: my-container
    image: nginx
    volumeMounts:
    - name: my-volume-storage
      mountPath: /usr/share/nginx/html
  volumes:
  - name: my-volume-storage
    emptyDir: {}
```

> * **`spec.volumes`:** This section defines the volume source (in this case, an `emptyDir` type) and assigns it a unique name (`my-volume-storage`) that acts as a reference for the Pod.
> * **`spec.containers.volumeMounts`**: This section maps the defined volume to a specific path inside the container's file system (`/usr/share/nginx/html`).



### Common Kubernetes Volume Types:

* **emptyDir**: Provides temporary storage that shares the lifecycle of the Pod.
* **hostPath**: Mounts files or directories from the worker node's filesystem directly into the Pod.
* **ConfigMap and Secret**: Used to inject configuration data or sensitive information into Pods as files.
* **PersistentVolume (PV)**: Provides durable, cluster-level storage that is decoupled from the lifecycle of any individual Pod or node.

#### &#x20;emptyDir

`emptyDir` is a temporary volume type in Kubernetes that is created as soon as a Pod is assigned to a specific node. it is initialized empty and is permanently deleted if the Pod is removed from the node.\
Because it is ephemeral, its lifecycle is strictly tied to that of the Pod; if the Pod is removed from the node, the data within the emptyDir is permanently deleted. \
It is used to share data across containers in same Pod. All the container in a Pod, can read and write to this volume after mounting it at some path in their file system.

**Common Use Cases:**

* **Temporary Caching:** Storing temporary files that are needed during the Pod's execution.
* **Inter-container Communication:** Passing small amounts of data between sidecar containers and the main application container.
* **Checkpointing:** Storing periodic states or snapshots for long-running processes that need to recover after an application-level restart (but not a full Pod deletion).



<mark style="color:red;">**NOTE**</mark>: \
A container crashing does not remove a Pod from a Node, whether it is a single or multi container Pod. \
Because POD uses a `pause` container and the  `pause` **container only collapses when the Pod itself is deleted, evicted, or terminated—never when an individual app container crashes.** \
Because the `pause` container's only job is to run an idle `sleep` loop, it almost never crashes on its own. It acts as the anchor for the Pod's lifecycle on the node.

* **When an App Container Crashes:**
  * The `pause` container stays alive, holding onto the Pod's IP address, network, and IPC namespaces.
  * Kubelet simply spins up a new app container and re-attaches it to the existing `pause` container.

**When the `pause` Container or POD Actually Collapses:**

* **Pod Deletion:** Manual or during Deployment Update. \
  Running `kubectl delete pod` (or scaling **down** a Deployment) terminates all containers and destroys the `pause` container.
* **Node Eviction:** The node runs out of resources (RAM/disk) and kicks the entire Pod off the node.
* **Pod Completion:** A one-off `Job` finishes (`Succeeded` or `Failed` state with `restartPolicy: Never`/`OnFailure`).
* **Node / Runtime Failure:** The worker node reboots, `containerd` crashes, or someone manually kills the `pause` process on the host (forcing kubelet to build a brand-new sandbox with a new IP).<br>

**You cannot mount an `emptyDir` volume directly at `/` (the root directory) in** Kubernetes, as it\
**Wipes Out the Container Image:** Mounting a volume over a directory hides whatever was originally in that path inside your Docker image. Because an `emptyDir` starts completely empty, mounting it at `/` would cover up `/bin`, `/usr`, `/lib`, and your application executable—leaving the container with no operating system or binaries to run.

{% code title="" overflow="wrap" expandable="true" %}
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-nginx-pod
  labels:
    app.kubernetes.io/name: myapp
spec:
  volumes:
    - name: local-dir
      emptyDir: {}
  initContainers:
    - name: prepare
      image: busybox:1.36
      command: [ "sh", "-c", "echo '<h1> AKS </h1>' > /tmp/emptydir/index.html" ]
      volumeMounts:
        - name: local-dir
          mountPath: /tmp/emptydir
  containers:
  - name: nginx
    image: nginx:1.25
    resources: {}
    volumeMounts:
      - name: local-dir
        mountPath: /usr/share/nginx/html/
    ports:
      - containerPort: 80

```
{% endcode %}

#### hostPath

Mounts a file or directory from the host node's filesystem directly into the Pod. \
A key **benefit** of this approach is that the **data persists even if the container or Pod crashes,** as the storage is independent of the Pod's lifecycle and resides on the underlying node.

In a multi-node cluster, a Pod using **`hostPath`** is strictly bound to the specific node where it is running. This creates two primary architectural challenges:

1. **Lack of Data Synchronization:** Since the storage is local to a specific node, there is no automatic replication or synchronization of data across other nodes in the cluster.
2. **Scheduling Dependency:** If the Pod is rescheduled or moved to a different node, the application will encounter "File Not Found" errors or configuration mismatches because the specific file path on the new host node does not contain the expected data.

Furthermore, if the host node becomes unstable or the filesystem becomes unreachable, the dependent container may experience crash-loop backoffs or permanent failures, as the volume is a direct reflection of the host's health and accessibility.

**Best Practic for hostPath:**

<mark style="color:red;">**NOT RECOMMENDED;**</mark> as it presents many security risks. Try to avoid it as much as possible.

* **Use sparingly:** Only use `hostPath` for system-level agents or monitoring tools that specifically require access to the node’s internal structures. or use in **single-nod**e cluster.
* **Avoid for Application Data:** **Never** use `hostPath` for **persistent application data in production**, as it violates the portability and self-healing principles of Kubernetes.
* **Prioritize PV/PVC:** For persistent storage, utilize Persistent Volumes (PV) and Persistent Volume Claims (PVC) with cloud-native providers (like AWS EBS, GCP PD, or Azure Disk) or distributed filesystems (like NFS or Ceph) to ensure data availability regardless of node scheduling.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hostPath-pod
spec:
  os: [ name: linux ]
  nodeSelector:
    kubernetes.io/os: linux
  volumes:
  - name: hostPath-volume-storage
    hostPath:
    - mountPath: /tmp
      type: DirectoryOrCreate    #Directory, File, FileOrCreate, Socket, BlockDevice etc... 
  containers:
  - name: my-container
    image: nginx
    volumeMounts:
    - name: hostPath-volume-storage
      mountPath: /cache
  
```



#### configMap & secretMap

{% code title="" overflow="wrap" expandable="true" %}
```yaml
# kubectl create configmap dashboard-config --namespace=lesson15 --save-config --dry-run=client  -o yaml > config.yml
apiVersion: v1
data:
  config.json: "{}"
kind: ConfigMap
metadata:
  name: dashboard-config
  namespace: lesson15
# kubectl edit configmap dashboard-config

---
# kubectl create deployment dashboard --image=nginx:alpine --replicas=2 --namespace=lesson15 --dry-run=client  -o yaml > deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: dashboard
  name: dashboard
  namespace: lesson15

spec:
  replicas: 2

  selector:
    matchLabels:
      app: dashboard

  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate

  template:
    metadata:
      labels:
        app: dashboard
    spec:
      volumes:
        - name: dash-config
          configMap:
            name: dashboard-config
      containers:
      - image: nginx:alpine
        imagePullPolicy: IfNotPresent
        name: nginx
        resources: {}
        volumeMounts:
          - name: dash-config
            mountPath: "/etc/dashboard"
            readOnly: true
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File

      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30

```
{% endcode %}



#### persistentVolume



#### CSI Driver





