---
description: Container Management System
---

# Amazon EKS - Knowledge Badge

[Reference URL](https://skillbuilder.aws/learning-plan/FRN6Z7KMRY/amazon-eks--knowledge-badge-readiness-path)

## INDEX

* Container Basics
* Why AWS EKS for Kubernetes Workloads
* [Introduction to Kubernetes Core Concepts](amazon-eks-knowledge-badge.md#introduction-to-kubernetes-core-concepts)
* [Introduction to AWS EKS Cluster](amazon-eks-knowledge-badge.md#introduction-to-aws-eks-cluster)



* [Deploying Microservices to Amazon EKS](amazon-eks-knowledge-badge.md#deploying-microservices-to-amazon-eks)
* [EKS Security](amazon-eks-knowledge-badge.md#eks-security)
* [EKS Networking](amazon-eks-knowledge-badge.md#eks-networking)
* Observability
* [Autoscaling and Cost Optimization](amazon-eks-knowledge-badge.md#autoscaling-and-cost-optimisation)
* [GitOps](amazon-eks-knowledge-badge.md#gitops-for-eks)

***

### Why AWS EKS for Kubernetes Workloads

Why run your Kubernetes workloads on Amazon Elastic Kubernetes Service (EKS)?

Access to the vast ecosystem, Karpenter for Auto Scaling

***

### Introduction to Kubernetes Core Concepts

The lesson covers fundamental concepts including **clusters**, **control plane nodes**, **worker nodes,** and **pods**, demonstrating how these components work together to provide scalability and fault tolerance.

Through a practical three-tier web application example, we will explore how traditional application hosting evolves into a containerized Kubernetes environment.

* Front-End Application Layer
* Backend Application Logic Layer
* DataBase  Layer

Then come containers, so that we can bundle our application code and its dependencies together.

**Kubernetes Objects: Persistent** entities in Kubernetes that represent the state of your cluster\
These objects tell Kubernetes what we want in our cluster, like how our cluster should look: \
what applications you want to run\
what kind of resources they will require, &\
how they should behave.

\
We define these objects in **YAML files** and submit them to the Kubernetes API Server, and then K8s decides how to provision/configure and manage them.

\
**eg:** \
Workload Objects: These objects manage your containers and ensure they stay running: Pod, Deployment, StatefulSet, DaemonSets, Jobs & CronJobs.  \
Networking Objects (Connecting & Exposing Apps): Because Pods are temporary and their IP addresses change whenever they restart, Kubernetes uses networking objects to provide stable endpoints: Service and Ingress\
Configuration & Storage Objects (Data & Settings): These keep your configuration and data separate from your container images. Secret, Configmap, PV/PVC\
\
etc...

***

**Cluster:** a group of machines (called nodes) that work together to run containerized applications. Two main components:\
\
**Control Plane Nodes**: Kubernetes Orchestration (management) Unit.\
Control plane nodes are responsible for orchestration-related tasks such as scaling, updating, and launching applications, essentially serving as the "**brain**" of the cluster.\
Running Components in Control Plane Nodes:\
• **ETCD:** the cluster's database storing all cluster state in key-value pairs. Stateful.\
• **kube-API Server**: handles all API operations. Exposes Kubernetes APIs. Front door to the Kubernetes control plane. All API clients, whether they're external tools like kubectl or internal components like the scheduler or controller manager, communicate with the cluster through the API Server. Central management entity that processes and validates all REST requests. Responsible for persisting the cluster's state in etcd. Acts as a central communication hub.\
• **kube-Controller Manager**: runs controller processes. eg node controller, deployment controller, etc. Provides **self-healing** ability to the cluster. Controllers continuously monitor the cluster's state, and when they detect a deviation from the desired state (such as when a pod fails, or when there aren't enough replicas running), they automatically take corrective action\
• **kube-Scheduler:** responsible for scheduling pods on nodes.

• Cloud Controller Manager: Initially part of K8s. Later, cloud providers shipped with their own.

\
&#x20;

<div align="left"><figure><img src=".gitbook/assets/image (30).png" alt="" width="563"><figcaption></figcaption></figure></div>

\
**Worker Nodes**: Kubernetes workload units. The application lives here.\
Nodes/Machines where the actual application workloads run, hosting the pods that contain your containerized applications.

\
Management component running in data Plane Nodes(Worker nodes):\
• **kubelet**: Listens for instructions from the control plane and performs the requested actions. It's responsible for starting, stopping, and maintaining application containers as directed by the control plane. By having a kubelet on **each node,** Kubernetes ensures that every node can be managed centrally. Native OS process. managed by Host init system (e.g., `systemd`).  `systemctl status kubelet.`\
• **kube-proxy:** Handles networking in worker nodes. tuns as DaemonSets\
• **Container Runtime Engine**: like containerd, Docker Engine.

**Runs directly on the host OS.** The `kubelet` is installed as a native background service (daemon) on the underlying operating system, usually managed by `systemd` . `kubelet` is the very agent responsible for receiving Pod specifications and starting containers on a node. Because the `kubelet` is required to run Pods in the first place, Kubernetes cannot deploy the `kubelet` as a Pod or DaemonSet.

<div align="left"><figure><img src=".gitbook/assets/image (26).png" alt="" width="563"><figcaption></figcaption></figure></div>

<div align="left"><figure><img src=".gitbook/assets/image (28).png" alt="" width="375"><figcaption><p>Fault Tolerant + Hogh Availabilty</p></figcaption></figure></div>

POD: A **Pod** is the smallest deployable unit in Kubernetes that wraps one or more containers.\
While it's technically possible to have multiple containers in a pod, the Best Practice/Recommended approach is to keep one container per pod for **non-tightly** coupled microservices. This design principle aligns with the single responsibility concept and makes applications easier to manage, scale, and troubleshoot.

A **Pod** is a group of Linux processes (containers) that share the same **isolated Linux namespaces**—specifically the **network namespace**, **IPC namespace**, and **storage volumes**—so they behave as if they are running inside the same virtual machine.

**IMPORTANT**: Each Pod is allocated its own single IP address. \
If an application needs its own unique IP address, then it needs its own POD.

* **Shared within Pods** (across containers): Containers on the same Pod can communicate with each other as if they are on the same machine, but still isolated from each other.
  * **Network:** All containers share one IP address and port space, meaning they talk to each other via **`localhost`** (and cannot bind to the same port number). i.e in **multi-container pods**, they behave as if they are in a single network and share the same IP address.
  * **Storage:** Mounted volumes (directories) can be read and written by all containers in the Pod.
  * **IPC (Inter-Process Communication):** Processes can communicate via System V IPC or POSIX message queues.
* **Isolated per Container:**
  * **Filesystem (Mount Namespace):** Each container still has its own independent root filesystem from its container image (e.g., an Ubuntu base vs. an Alpine base).
  * **Process Tree (PID Namespace):** By default, each container only sees its own processes (though PID sharing can be enabled).
  * **Resource Limits (cgroups):** CPU and memory limits are enforced individually per container process.

So, in case containers are **tightly packed** and need to communicate with each other frequently, with shared storage requirements, we can have multiple containers in a single pod.

**NOTE**: Because PODS are the smallest deployable unit in K8s and are scaled up and down as a unit, any number of containers it holds will also scale accordingly.\
\
By placing each microservice in its own pod, you gain several advantages: \
• independent scaling (each service can scale based on its own demands), \
• simpler resource management (clearer resource allocation per service), \
• easier updates and rollbacks (changes to one service don't affect others),\
• better fault isolation (if one service fails, it doesn't impact the other), and \
• Easier monitoring and debugging as metrics and logs are cleanly separated per service.



**IMPORTANT**: Pods are **immutable**: Once a Pod has been created, it cannot be changed.\
If anything related to a Pod needs to be changed/updated after its launch, it needs to be replaced by new Pods.

&#x20;

<div align="left" data-with-frame="true"><figure><img src=".gitbook/assets/image (25).png" alt="" width="300"><figcaption><p>Node -> POD -> Container -> Image</p></figcaption></figure></div>

Node: **A physical** or virtual machine that provides the computing hardware to run those Pods.\
**One-to-Many Relationship:** A single **Node** can host multiple **Pods** simultaneously, depending on its CPU and RAM capacity.

For **fault tolerance** and **high availability**, at least start with a minimum of 2 Nodes or more, depending on the workload. In case a Node fails, any Pods running on that node will also go down.  Node and Pod scheduling is automatically handled by Kubernetes itself due to its self-healing nature. Cluster Control Plane is highly responsible for managing all this.

\
**INFO**: We can configure it to run certain Pods on certain Nodes using **Taints** and **Tolerations**.



#### Namespaces and Labels: Cluster Object Organization

A namespace is essentially a "**virtual cluster**" inside your physical cluster that **groups** and **isolates** resources.&#x20;

* **Use a Namespace when you need boundaries:**
  * Separating environments (`dev`, `staging`, `prod`) or different teams (`team-payments`, `team-search`).
  * Applying security permissions (e.g., Team A can only deploy inside `namespace: team-a`).

\
Resources in a namespace need to be **uniquely** named. Not across the whole cluster.

By default, 4 K8s namespaces are created:\
**kube-system:** objects created directly by Kubernetes live in this namespace; kube-proxy, kube-dns \
kube-public\
kube-node-lease\
**default**: everything else

**Recommendation**: Do not use default namespaces.

Unlike namespaces, which **create hard boundaries** and are better suited for multi-team or multi-tenant scenarios, \
labels provide a lightweight way to organize and query resources without adding unnecessary complexity. You can easily add multiple labels to the same resource.

Labels: \
Add l**ogical** key-value **metadata** tags to Kubernetes objects like services, deployments, pods, etc. \
Can be used to group/organize objects/resources under a single identity depending upon the use-case/logic they implement, and \
can be used later for **filtering** and finding specific objects using **label Selector**<br>

#### ReplicaSets and Deployment Sets: Deploying Applications

**ReplicaSets:** Using ReplicaSets, define how many **identical** pods should always be running; i.e., they maintain a stable set of replica/identical Pods.\
ReplicaSets continuously monitor the state of pods and automatically create or delete pods to maintain the desired count. Providing high availability\
ReplicaSets by themselves do not update the Pods in case of updates to the containers or Pods<br>

While **Deployments** are often used to **manage** ReplicaSets, for simple **pod count maintenance**, **ReplicaSets** are the fundamental building block.\
Unlike directly editing a ReplicaSet, which doesn't automatically update existing pods, Deployments ensure zero-downtime updates by gradually replacing old pods with new ones. This approach maintains application availability while updating, and if issues arise, you can easily roll back to the previous version

\
**Deployments** manage ReplicaSets to provide declarative updates and advanced deployment strategies like rolling updates, scaling, and version control.\
Describes the number of **desired identical pod replicas** and the preferred update strategy to use when updating. Rolling update is its default strategy. \
Rolling updates, Rollbacks, and pausing the deployment/updates.

Kubernetes creates a new ReplicaSet each time a new Deployment config is deployed and also keeps the old ReplicaSet, so we can roll back to the previous state with the old ReplicaSet.

<figure><img src=".gitbook/assets/image (32).png" alt="" width="383"><figcaption></figcaption></figure>

#### Services: Network Connectivity&#x20;

**Why are services needed?**

1. How do pods communicate: Through IP or DNS name
2. Pods are **ephemeral**. When they die, a new pod takes their place with a **new IP** address and a new name. If a deployment controller manages them, each pod will have a **random hash** appended to the name of the pod
3. So we cannot rely on the pod IP/DNS names, as they change whenever a pod dies, and a new one replaces it with a completely new identity.
4. How do we **load balance** the incoming requests among various pod replicas? If there are 3 back-end pod replicas, how do we ensure requests are distributed to avoid overloading a single pod?
5. How to **expose the pods outside the cluster** to make the application available for public use?



Groups identical pods together and exposes them over the network using a single fixed source or endpoint, and also provides load balancing to the pods in the group.&#x20;

Services are not the running components; they are just like other objects, like pods. It is simply a logical configuration defined using template files.

**Dynamic Grouping via Labels:** A Service doesn't keep a hardcoded list of Pod IPs. Instead, it uses a **Label Selector** (e.g., `app: backend`). Any Pod with that label automatically gets added to the Service's routing pool.

**Single Fixed Endpoint:** The Service gets a stable internal **ClusterIP** and a permanent **DNS name.**

**Built-in Load Balancing:** By default, `kube-proxy` on every Node configures Linux networking rules (`iptables` or `IPVS`) to distribute incoming requests across all healthy matching Pods (typically round-robin or random).

<div align="left"><figure><img src=".gitbook/assets/image (33).png" alt="" width="563"><figcaption><p>Without Services</p></figcaption></figure></div>

<div align="left"><figure><img src=".gitbook/assets/image (34).png" alt="" width="563"><figcaption><p>With Services: Stable Network Abstraction layer in front of Pods</p></figcaption></figure></div>

A Service only looks at **IP addresses and TCP/UDP ports**. It forwards raw network packets to Pods without inspecting the HTTP data inside.

4 main Types:

• **ClusterIP**: Exposes the Service on an internal IP, only reachable _inside_ the cluster (great for databases or internal microservices).\
\
• **NodePort**: Opens a static port (between `30000–32767`) on _every_ Worker Node's IP address, allowing external traffic via `<NodeIP>:<NodePort>`.\
\
• **LoadBalancer**: Provisions an external cloud load balancer (like AWS ELB or GCP Load Balancer) with a public IP that routes internet traffic into your cluster.\
\
Services can route traffic to backends outside the cluster (like an external database, legacy VM, or third-party API):

**ExternalName**: Use this when your **external service is managed via a domain name** whose **IP might change** (like an AWS RDS database or SaaS API). It creates a DNS `CNAME` alias inside CoreDNS instead of proxying traffic through `kube-proxy`.

**Use Selector-less Service + EndpointSlice:** if you have **IP addresses**, need to **remap ports** (e.g., internal port `80` -> external port `8080`), or want Kubernetes to **load-balance across multiple external servers**.



<br>

Normally, they are used for Pod communication within the cluster. A Service exists only within the **namespace** it is created in. Tied to the namespace.

```
Service endpoint: my-service.dev.svc.cluster.local

Here:
my-service → Service name
dev → Namespace
svc.cluster.local → Kubernetes service domain
```

\
**A** standard Kubernetes **Service** is a **Layer 4 (TCP/UDP) load balancer** (like an AWS **NLB** — Network Load Balancer), whereas \
An **AWS ALB** (Application Load Balancer) operates at **Layer 7 (HTTP/HTTPS)**—which in Kubernetes is the job of an **Ingress** (or Gateway API).



* **What it CANNOT do:**
  * Route `/api` to one set of Pods and `/login` to another.
  * Terminate SSL/TLS certificates (`https://`) on its own.
  * Inspect HTTP headers, cookies, or authentication tokens.

<div data-with-frame="true"><figure><img src=".gitbook/assets/image (36).png" alt=""><figcaption></figcaption></figure></div>

#### Ingress: Manage external access to services within a Kubernetes cluster.

By default, Kubernetes provides isolation between the cluster and the outside world.\
So, if we want to expose our Applications running inside the cluster to the outside world, we can use

a **Service** (specifically `NodePort` or `LoadBalancer`) \
**type: LoadBalancer:** Automatically provisions an external cloud load balancer (like AWS ELB/NLB, GCP Load Balancer, or Azure Load Balancer) with a public IP address that routes external traffic straight to your Pods. Use for exposing a single app quickly.

**OR**

\
An **Ingress** (or **Gateway API**) resource.&#x20;

**Ingress**: Sits in front of internal `ClusterIP` Services to expose multiple web apps through a **single external IP address**, routing traffic based on **domain names** `://example.com` and **URL paths** (`/api`, `/login`) while **handling SSL/TLS certificates.** \
This is the standard production choice for web applications and APIs.

Two **core** **components** of Ingress:\
The object spec(Ingress): for defining traffic rules\
The controller: for implementing them. \
An **Ingress** is a Kubernetes YAML configuration object that defines HTTP/HTTPS routing rules (like which URL path or domain goes to which Service), while \
an **Ingress Controller** is the actual reverse-proxy application (like NGINX, Traefik, or AWS ALB) running inside your cluster that reads those rules and routes the live network traffic.

An **Ingress** is only a YAML file with routing rules (e.g., "`/api` goes to service A"). It does nothing by itself. Something has to read those rules and enforce them, and that something is the **Ingress Controller**.

**Model 1:** In-cluster controller (NGINX, Traefik, HAProxy): The controller is a Pod, so the proxy lives inside the cluster. To reach it from outside, you put a Service in front of it.

The difference is where the reverse proxy runs.

**Model 2:** AWS Load Balancer Controller (ALB): The ALB is the reverse proxy, and it lives outside the cluster as a managed AWS resource.

An **Ingress Controller** is just a regular Pod running inside your cluster, so on its own, it is still trapped behind Kubernetes' internal network isolation. To let the outside world reach that Ingress Controller Pod, you expose **the Ingress Controller itself** using a single **`Service` (typically `type: LoadBalancer` or `NodePort`)**, and then point your public **DNS (`A` or `CNAME` record)** to that single external IP!

```
Internet → Cloud LB (NLB/AlB) → NodePort → NGINX Pod → Service → App Pods
```

<figure><img src=".gitbook/assets/image (37).png" alt=""><figcaption></figcaption></figure>





**Security**: Applications in private subnets only, while the Cloud Load Balancer is public.\
**Cost Efficiency:** Instead of paying for 20 separate Cloud Load Balancers for 20 microservices, you pay for **1 Cloud Load Balancer** that feeds into your Ingress Controller.



Cloud-Managed Ingress Controller (AWS Load Balancer Controller, GKE Ingress): As it is a controller, it will sit in the Control plane.<br>

Here, the **AWS Load Balancer Controller** runs as a lightweight management Pod inside your cluster, **but it does NOT proxy any user traffic itself**. Instead, whenever you create an `Ingress` YAML, it calls the AWS API to configure a real **AWS Application Load Balancer (ALB)** living directly in your public subnets.

\
Ingress operates at Layer 7 of the OSI model, using host-based and path-based routing to direct traffic to appropriate backend services.\
Path-based routing allows you to direct traffic based on URL paths (like /api or /admin), while host-based routing enables routing based on different domain names.

_**Fun fact:**_ \
_When you deploy an **Ingress** on AWS EKS using the AWS Load Balancer Controller, Kubernetes literally provisions a real **AWS ALB** under the hood!_



#### Kubectl

* **Kubectl** is the command-line utility used to **interact with a Kubernetes cluster**, like a client.
* Kubernetes is **fully controlled through its REST API**. Every Kubernetes operation is exposed as an **API endpoint** and can be executed via **HTTP requests**.
* `kubectl` Interacts with the cluster by consuming these API endpoints.
* The process involves taking human-readable YAML/JSON **manifest files(**&#x75;sed to define the objects in Kubernetes that need to be created) and converting them into JSON payloads that are then sent securely over HTTPS to the API server. This architecture ensures **consistent** and **secure communication** while allowing users to work with more human-friendly YAML files for resource definitions.&#x20;

```
kubectl get pods/replicasets/deploymentsets/svc
kubectl create -f manifest.yaml
kubectl describe pod <name>
kubectl delete pod/svc <name>
kubectl delete pod client1 --grace-period=0 --force

#IMPORTANT
kubectl get svc nginx -o yaml
kubectl get pod/svc nginx -o wide

# Creates a Service; creates a Service by looking up an existing resource (like a Pod or Deployment), copying its labels, and using them as the Service's selector.
kubectl expose pod nginx --port 80
kubectl expose pod nginx --port 80 --type LoadBalancer

# Creates a Pod & a Service with matching labels and selectors; use kubectl run with the --expose flag:
kubectl run nginx --image=nginx --port=80 --expose

#Create a Service Without an Existing Pod
kubectl create service clusterip nginx --tcp=80:80

# Run a pod interactively using alpine image in EKS cluster                         
kubectl run client1 --rm -it --image=alpine/curl -- sh

kubectl port-forward svc/myapp 8080 -n 3-example
```

***

### Introduction to AWS EKS Cluster

AWS-managed service; manages the Control Plane. EKS removes the operational burden of maintaining Kubernetes infrastructure by automatically handling high availability, scaling, and security patches across multiple availability zones for the Control Plane Nodes.

#### EKS's architecture: Single-tenant control

<figure><img src=".gitbook/assets/image (41).png" alt=""><figcaption><p>All this is abstractedn form us, amanged by AWS solely.</p></figcaption></figure>

Node Group Types: (based on **control** and **convenience**)\
Managed Node Group: EKS creates and manages the EC2 instances for us(including OS/AMI)\
Self-managed Node Group: We create & manage EC2, select our preferred Instance type, OS/AMI.\
Fargate: Serverless, on-demand. We don't have control over our EC2.

**Cluster DNS:** Entry Point to the Kubernetes cluster. It points to the API server.

**Launch AWS EKS Cluster:**

**Cluster IAM Role/Cluster Service Role**:  \
An IAM role that allows the EKS service to create and manage AWS resources necessary for operating your Kubernetes cluster, such as EC2 instances or load balancers. Without this role, EKS would not be able to interact with other AWS services, severely limiting its functionality.

**The Control Plane IAM Role** is only for managing cluster infrastructure (like creating load balancers or network interfaces), whereas \
Y**our application Pods on Worker Nodes** use a separate IAM role (via **IRSA** or **EKS Pod Identity**) to access AWS services like S3.\
**Cluster IAM Role** (for the Control Plane) is strictly for **Kubernetes infrastructure operations**, not your business logic:

* Provisioning AWS Load Balancers when you create a `Service` of `type: LoadBalancer`.
* Managing Elastic Network Interfaces (ENIs) and security groups for Pods.
* Sending cluster logs to CloudWatch and pulling metrics.



_Your application Pods never inherit or use this Control Plane IAM role._

What Happens When Your **App** Needs to Access S3 (Worker Nodes / Pods): Your application code runs inside a **Pod on a Worker Node**, so the **Pod** makes the API call directly to S3. There are two ways it gets AWS permissions:

The Modern Best Practice: Pod-Level IAM (**EKS Pod Identity** or **IRSA**)\
Instead of giving permissions to the entire Worker Node (which would let _every_ Pod on that server read your S3 bucket), you attach an IAM Role directly to a specific Kubernetes **ServiceAccount** used by your Pod:

1. You create an **IAM Role** with `s3:GetObject` permission for your bucket.
2. You link that IAM Role to a Kubernetes **ServiceAccount** (using **EKS Pod Identity** or **IRSA** — _IAM Roles for Service Accounts_).
3. In your Pod/Deployment YAML, you specify `serviceAccountName: my-s3-reader`.
4. **Under the hood:** EKS automatically injects temporary, short-lived AWS credentials (rotated automatically) into that Pod's environment variables. When your app's AWS SDK calls `s3.getObject()`, it uses those temporary credentials to fetch the file directly from S3 over HTTPS—**the Control Plane isn't involved at all.**

The Old / Less Secure Way: Worker Node **Instance Profile:** Every EC2 Worker Node also has an **EC2 Node IAM Role** (used by `kubelet` to pull Docker images from ECR and join the cluster).

If you don't set up Pod Identity/IRSA, any Pod on that Worker Node falls back to using the **Worker Node's EC2 IAM Role**.



#### EKS Compute&#x20;

#### Node group

A node group is a group of EC2 instances that supply compute capacity to your Amazon EKS cluster. You can add multiple node groups to your cluster.

**Node IAM role**\
To access other AWS services and resources, your nodes need an IAM role. Choose a rolwith the right permissions for your Nodes.\
The node IAM role **gives permissions to the `kubelet`** running on the node to make calls to the Kubernetes API and other AWS APIs on your behalf. This includes permissions to access **container registries** where your application containers are stored.

When you create a managed node group, Amazon **EKS will create a service-linked role** for Amazon EKS to use to create and manage the managed node groups.

Trusted Identity: AWS Services (Services that can assume this Role)\
Use Case: EC2\
\
Policy: \
• **AmazonEKSWorkerNodePolicy**: Allows AWS Amazon EKS worker nodes to connect to Amazon EKS Clusters.\
• **AmazonEC2ContainerRegistryReadOnly**: Provides read-only access to Amazon EC2 Container Registry repositories.\
• **AmazonElasticContainerRegistryPublicReadOnly**: Provides read-only access to Amazon ECR Public repositories.\
• **Amazon\_EKS\_CNI\_Policy**: This policy provides the Amazon VPC CNI Plugin (amazon-vpc-cni-k8s) the permissions it requires to modify the IP address configuration on your EKS worker nodes. This permission set allows the CNI to list, describe, and modify Elastic Network Interfaces on your behalf. https://github.com/aws/amazon-vpc-cni-k8s<br>

**NOTE**: **Bottlerocket** is an open-source operating system(AMI) developed by AWS specifically for running containers. It's designed with security, operations, and manageability in mind, featuring a minimalist design that reduces the attack surface and improves resource utilization.

#### Fargate Profile

Fargate profiles let you use Fargate to run Kubernetes pods.<br>

#### Kubeconfig File

**`kubectl`** is the command-line tool you use to talk to a Kubernetes cluster, and \
**`kubeconfig`** is the configuration file (typically stored at **`~/.kube/config`**) that \
tells `kubectl` _which_ cluster to connect to, _where_ its API server is located, & _**how**_**&#x20;to authenticate you.**

A `kubeconfig` file is just a YAML file organized into three main sections:

* **`clusters`:** The connection details for each Kubernetes cluster you have access to (the API Server's HTTPS URL and its Certificate Authority data to verify TLS).
* **`users`:** Your login credentials (client certificates, bearer tokens, or an `exec` plugin command like `aws eks get-token` that fetches temporary credentials).
* **`contexts`:** The glue that pairs a **Cluster** + a **User** + a default **Namespace** under a friendly nickname (e.g., `dev-cluster` vs. `prod-cluster`), so you can switch between multiple clusters with one command.

1\. How They Work Together. \
Every time you type a command like `kubectl get pods`:

1. **`kubectl`** reads your **`kubeconfig`** file to find your currently active **context**.
2. It grabs the **API Server URL** and your **authentication credentials** (like a certificate or AWS IAM token) from that context.
3. It sends an HTTPS REST API request to your cluster's Control Plane and displays the result in your terminal.

```bash
#Generating / Updating kubeconfig on AWS EKS
#Once your EKS cluster finishes creating, you don't write the kubeconfig file by hand
#—the AWS CLI generates and merges it into ~/.kube/config automatically:

aws eks update-kubeconfig --region ap-south-1 --name my-cluster-name

kubectl config view
kubectl config get-contexts

```

#### EKS Cluster Version Upgrade

Kubernetes is a very fast-paced, open-source, ongoing project. Because EKS is based on it, AWS also updates EKS regularly.  So we have to also keep our EKS cluster updated.

3-step Process:\
**Upgrade the Control Plane:**\
Each major update brings a lot of changes. Make sure to double-check these features in the AWS EKS docs and Kubernetes docs, and fail-safe your application before updating the EKS cluster by using a **rolling update strategy** to **minimize downtime** and **maintain high availability** during the upgrade process.\
It updates the Kubernetes version running on the A**WS-managed Control plane** using a rolling update strategy.&#x20;

**Upgrade the Data Plane (Worker Node Group)**\
No upgrade to the **Data Plane.** ie K8s components working on Worker Nodes are still using the previous version components. Kubernetes allows one backward version compatibility for Worker Node Groups compared to the Control Plane. The **one-version difference** allowance provides **flexibility** in the upgrade process, enabling you to upgrade the control plane first and then bring the nodes up to date. You must upgrade this Worker Node group version manually after the control plane version upgrade. \
It offers **Rolling Update** as well as **Force Update**. Once updated, Old Nodes running the previous version of K8s will be replaced by New Nodes with the upgraded version. A **rolling update strategy gradually** replaces old nodes with new ones, ensuring that there's always sufficient capacity to run your workloads. This approach **minimizes downtime** and risk, as it allows you to carefully control the pace of the update and quickly roll back if issues are detected.

**Upgrade the add-ons:**\
Add-ons need to be upgraded separately to match the current Cluster version.



***

## Deploying Microservices to Amazon EKS

#### Imperative vs Declarative

**Imperative** means telling Kubernetes _how_ to do something step-by-step using direct `kubectl` commands, whereas \
**Declarative** means defining _what_ final state you want inside YAML files and letting Kubernetes figure out how to achieve it. i.e using, **YAML Manifests + `kubectl apply`**

**Pro Tip**: Combine Both (The Hybrid Workflow): \
Use **imperative commands** to generate clean YAML files quickly, then manage them **declaratively**:

```bash
# Generate YAML imperatively without creating anything yet
kubectl create deployment my-app --image=nginx --dry-run=client -o yaml > app.yaml

# Deploy and manage declaratively from now on
kubectl apply -f app.yaml

```



Every Kubernetes YAML file follows the same **4-part skeleton** \
&#x20;**A-K-M-S:**  `apiVersion`, `kind`, `metadata`, `spec`

```yaml
apiVersion: apps/v1      # 1. A - Which version of the K8s API to use
kind: Deployment         # 2. K - What OBJECT you want to create (Pod, Service, Deployment etc..)
metadata:                # 3. M - Data that identifies this object (name, labels, namespaces)
  name: my-app
  labels:
    app: my-app
    
spec:                    # 4. S - Desired state (what you actually want K8s to build)
  # Everything specific to the "kind" goes here

```

**Boilerplate** (Deployment + Service)    **A.K.M.S**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 2                    # How many copies of the Pod to run
  selector:
    matchLabels:
      app: web-app               # Must match the template labels below!
      
  template:                      # <-- This entire section is just a Pod blueprint
    metadata:
      labels:
        app: web-app
    spec:
      containers:
      - name: nginx              # Note the hyphen (-) for list items
        image: nginx:latest
        ports:
        - containerPort: 80
        
---

apiVersion: v1
kind: Service
metadata:
  name: web-app-service
spec:
  type: ClusterIP                # Use LoadBalancer or NodePort for external access
  selector:
    app: web-app                 # Routes traffic to Pods with this label
  ports:
  - port: 80                     # Port exposed by the Service
    targetPort: 80               # Port your container is listening on

```

**Annotations** are non-identifying metadata key-value pairs attached to Kubernetes objects to pass **extra configuration instructions to external controllers, tools, or cloud providers** (like the AWS Load Balancer Controller) that don't fit inside Kubernetes' standard `spec:` fields.

**Labels vs. Annotations** (How to Know Which One to Use)\
Both live under `metadata:` and look like `key: value` pairs. Use this simple rule:

* **Labels = For Kubernetes to select & group objects** (e.g., matching a Service to Pods, or filtering with `kubectl get pods -l app=orders` ).
* **Annotations = For external controllers & humans to read extra settings** (e.g., telling AWS how to configure an ALB, attaching an SSL certificate ARN, or storing Git commit info). \
  _&#x4B;ubernetes itself ignores annotations—only the controller watching that object reads them._

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: alb-ingress
  namespace: ecommerce
  labels:
    app.kubernetes.io/name: alb-ingress
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing 
    alb.ingress.kubernetes.io/target-type: ip 
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}]'


#Because Kubernetes' built-in Ingress spec only knows about basic host and path rules, 
#the AWS Load Balancer Controller uses alb.ingress.kubernetes.io/... annotations to know how to build the AWS ALB:
• kubernetes.io/ingress.class: alb (Note: In modern K8s networking.k8s.io/v1, spec.ingressClassName: alb is the newer replacement for this annotation, though AWS still supports both). Tells the AWS Load Balancer Controller: "Hey, this Ingress belongs to you—don't let NGINX touch it."
• alb.ingress.kubernetes.io/scheme: internet-facing: Tells AWS to create a public ALB in your public subnets with a public DNS name (as opposed to internal, which creates a private VPC-only ALB).
• alb.ingress.kubernetes.io/target-type: ip: Tells the AWS ALB to register Pod IPs directly as targets (required for Fargate and best for EKS VPC CNI), rather than routing through EC2 NodePorts (instance).
• alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}]': Tells the ALB which ports to open on its listener (e.g., HTTP on 80, or '[{"HTTP": 80}, {"HTTPS": 443}]' when adding SSL).

```

**3 situations when you need an annotation**:

1. **You are configuring a cloud-specific feature that doesn't exist in standard Kubernetes:**
   * _Examples:_ Making an AWS ALB `internet-facing`, attaching an AWS ACM SSL certificate (`alb.ingress.kubernetes.io/certificate-arn`) or requesting an internal AWS NLB on a `Service`.
   * _How to find it:_ Search `"AWS Load Balancer Controller annotations"`—every single one starts with `alb.ingress.kubernetes.io/` (for Ingress) or `service.beta.kubernetes.io/aws-load-balancer-` (for Services).
2. **You are configuring a third-party Ingress Controller's behavior:**
   * _Examples:_ URL rewriting, rate-limiting, or max body upload size in NGINX (`nginx.ingress.kubernetes.io/rewrite-target`).
3. **You are integrating an add-on tool (like `cert-manager` or `external-dns`):**
   * _Examples:_ Telling `cert-manager` to auto-generate a Let's Encrypt SSL certificate (`cert-manager.io/cluster-issuer: letsencrypt-prod`).



#### Stateful Workload:

While Kubernetes is primarily recognized for orchestrating **stateless microservices applications**, preserving data is a critical requirement for complex production environments.&#x20;

> **Stateless microservices applications does not maintain any local memory or state of themselves.** Are designed so that each request is processed independently, without the application maintaining any local memory or state of its own, between interactions. \
> \
> Because the application does not store its own history or session data locally, it can be scaled horizontally or destroyed and recreated at any time without losing critical business logic or continuity. \
> In this architecture, any necessary state—such as user sessions, temporary files, or transaction history—is offloaded to an external data store (like a database or cache) or a persistent volume, ensuring the application remains lightweight and highly available.

**Primary Purposes for Preserving Data:**

* **Persistence:** Retaining essential information across the entire lifecycle of a container, pod, or node. This is standard for relational and NoSQL databases where data must survive restarts or pod rescheduling.
* **Streaming:** Managing and processing continuous data flows in real-time. This is often required for message brokers or analytics engines where data needs to be buffered or stored during transit.
* **Batch Processing:** Storing input data, intermediate states, and final results for large-scale, high-compute tasks that run periodically.

**Common Storage Architectures:**

* **File Storage (e.g., Amazon EFS):** A shared file system that allows multiple pods across different nodes to read and write to the same data source simultaneously. It is ideal for content management systems or shared configuration.
* **Block Storage (e.g., Amazon EBS):** High-performance, low-latency disk storage attached to a single node. This is the preferred choice for high-transaction databases that require dedicated, high-speed input/output performance.
* **Object Storage (e.g., Amazon S3):** Highly scalable, unstructured storage used for massive datasets, logs, backups, or static assets that do not require file-system level interaction.

**Practical Application:** In practice, these storage types are consumed by applications to handle concerns such as persistent database files or shared session data. By leveraging Kubernetes Volumes, developers can decouple storage lifecycles from pod lifecycles, ensuring that even as pods are destroyed and recreated by the cluster, the underlying data remains intact and available to the new instances.

**A "Pod" does not actually exist inside the Linux kernel. A Pod is not a real OS process — it’s just a logical sandbox held together by a `pause` container to share a network and environment.** \
Under the hood, a container is a standard Linux process isolated by **Namespaces** (limiting what it can see) and **Cgroups** (limiting the CPU/RAM it can use).



Pods are **ephemeral** by nature, meaning their containers-- and any data written to a container's isolated `overlay2` layer local filesystem— are lost upon restart or deletion. \
So, to make their data persist beyond their lifecycle, we need to store data to disk\
\
Enter **Kubernetes Volumes.** Volumes allow containers to store data on disk that will persist regardless/independent of the container as well as Pod lifecycle. decouple storage lifecycles from pod lifecycles, ensuring that even as pods are destroyed and recreated by the cluster, the underlying data remains intact and available to the new instances.

Volumes solve the critical problem of data persistence in containerized environments - while containers are ephemeral and lose their data when they restart, volumes provide a way to store data that persists beyond the container's lifecycle. \
This is crucial for applications like **databases**, **file storage systems**, or any application that needs to maintain state like Redis.

<div data-with-frame="true"><figure><img src=".gitbook/assets/image (38).png" alt="" width="367"><figcaption><p>Kubernetes Volumes</p></figcaption></figure></div>

#### Kubernetes Volume Types

* **Ephemeral Volumes:** These are intended for temporary use and follow the lifecycle of the Pod. Once the Pod is deleted, the data in an ephemeral volume is permanently lost. These are often used for scratch space or temporary caches.
* **Local Volumes:** These represent a mounted local storage device, such as a disk, partition, or directory. They are tied to a specific node and provide higher performance than network-attached storage, but they are not portable across nodes.
* **Persistent Volumes (PV):** These provide long-term, durable storage that exists independently of the Pod lifecycle. They are designed for data that must survive pod restarts, rescheduling, or node failures.

#### Core Persistent Volume Components

**Persistent Volumes (PV):** The actual piece of storage resource in the cluster, either provisioned manually by an administrator (Static) or automatically by a StorageClass (Dynamic). PVs are **cluster-scoped** resources.

**Persistent Volume Claims (PVC):** A request for storage made by a user or an application. The PVC defines the size, access modes (e.g., ReadWriteOnce), and specific storage requirements. The Pod consumes storage by mounting the PVC.

**Storage Classes:** A template that allows for dynamic provisioning of storage. It **defines** the "class" of storage (e.g., SSD vs. HDD), the storage provider (e.g., AWS EBS), and the reclaim policy, enabling Kubernetes to automatically create a PV when a PVC is submitted.

#### The Kubernetes Storage Workflow

1. **The Request (PersistentVolumeClaim - PVC):** The application developer defines a **PVC** in their YAML file. This document acts as a "shopping list," specifying the amount of storage needed (e.g., 5Gi), the desired performance (the **StorageClass**), and how it should be accessed (**AccessModes** like ReadWriteOnce). The developer does not need to know where the physical disk lives; they only need to describe what they require.
2. **The Provisioner (StorageClass - SC):** Once the PVC is submitted to the cluster, the **StorageClass** acts as the automated architect. It watches for the incoming request and communicates with the underlying infrastructure provider (such as AWS EBS). If dynamic provisioning is enabled, the StorageClass triggers the creation of the actual physical storage asset.
3. **The Creation (PersistentVolume - PV):** It is the representation of the physical disk (or network mount) within the Kubernetes cluster. \
   The PV is a cluster-wide resource that maps directly to the backend storage capacity created by the StorageClass.
4. **The Binding (The Marriage):** Kubernetes looks for a PV that matches the requirements defined in the PVC. Once a suitable PV is found (or created), the system "binds" the two together in a one-to-one, exclusive relationship. The PVC is now "Bound" to that specific PV.
5. **The Mount (Pod Consumption):** Finally, the **Pod** references the PVC in its volume mount configuration. When the Pod starts, the node hosting the Pod attaches the storage associated with the bound PVC into the container's filesystem.

#### Persistent Storage YAML Example: Dynamic Provisioning

```yaml
# 1. StorageClass: Defines the storage tier and how disks are dynamically created
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd-storage
provisioner: aws.com               # Cloud/storage driver (e.g., AWS EBS, pd.csi.storage.gke.io, or rancher.io/local-path)
parameters:
  type: gp3                                # Hardware disk tier (e.g., gp3 SSD on AWS)
  encrypted: "true"                        # Encrypt data at rest
reclaimPolicy: Retain                      # Keep the underlying cloud disk even if the PVC is deleted (Retain | Delete)
volumeBindingMode: WaitForFirstConsumer    # Wait until a Pod is scheduled so the disk is created in the exact same Availability Zone
allowVolumeExpansion: true                 # Allows increasing storage size later without recreating the PVC

---
# 2. PersistentVolumeClaim (PVC): The developer's request for durable storage
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data-pvc
spec:
  storageClassName: fast-ssd-storage       # Must match the StorageClass name above
  accessModes:
    - ReadWriteOnce                        # Mountable as read-write by a single node (standard for block storage)
  resources:
    requests:
      storage: 10Gi                        # Requesting 10 GiB of disk space

---
# 3. Pod: Consumes the PVC and mounts it into the container's filesystem
apiVersion: v1
kind: Pod
metadata:
  name: web-app-pod
spec:
  containers:
    - name: app-container
      image: nginx:alpine
      volumeMounts:
        - name: persistent-storage         # Links to the volume name defined below
          mountPath: /usr/share/nginx/html # Directory inside the container where the disk appears
  volumes:
    - name: persistent-storage
      persistentVolumeClaim:
        claimName: app-data-pvc            # Must match the PVC name above

```



Persistent Volumes define the actual storage resources available for the cluster — they're like an inventory of available storage. PVCs, on the other hand, are requests for storage by users/applications.<br>

<figure><img src=".gitbook/assets/image (39).png" alt="" width="563"><figcaption></figcaption></figure>



A PV is the actual piece of physical or cloud storage in the cluster. \
While Pods and PVCs belong to a specific namespace, PVs exist at the cluster level.

**How it gets created:** \
**Static Provisioning:** An administrator explicitly creates a storage manually ahead of time using YAML manifest file. Here, a PVC binds to an entire PV, not a "segment" or slice of it.&#x20;

> The 1-to-1 Binding Rule (**Crucial Nuance)**: \
> When you use **Static Provisioning**, if an administrator manually creates a **`100Gi`**  PV and your application's PVC only asks for **`10Gi`** Kubernetes will bind that PVC to the **entire `100Gi` PV**.
>
> * The remaining `90Gi` cannot be claimed by another PVC—it is effectively wasted .
> * Because of this 1-to-1 relationship, static PVs must be sized carefully to match the expected PVC requests.

**OR**&#x20;

\
**Dynamic Provisioning**: Don't have to explicitly create the PVs. **No** manual `PersistentVolume` YAML is needed ahead of time. \
StorageClass automatically generates it the moment a PVC asks for space. The developer creates a `PersistentVolumeClaim` pointing to a **StorageClass (SC)**.\
The StorageClass automatically talks to the storage provider (like AWS EBS, GCP PD, or Azure Disk), provisions a disk of the _**exact**_**&#x20;size** requested by the PVC, generates the PV object behind the scenes, and binds them together.

#### Persistent Storage YAML Example: Static Provisioning

{% code title="" overflow="wrap" %}
```yaml
# 1. PersistentVolume (PV): Manually created by the cluster admin
apiVersion: v1
kind: PersistentVolume
metadata:
  name: manual-static-pv
spec:
  capacity:
    storage: 10Gi                          # Total size of the existing storage
  volumeMode: Filesystem                   # Mounted as a standard directory (or 'Block' for raw block devices)
  accessModes:
    - ReadWriteOnce                        # Must match what the PVC requests
  persistentVolumeReclaimPolicy: Retain    # Keep the data if the PVC is deleted (Retain | Recycle | Delete)
  storageClassName: ""                     # Empty string explicitly disables dynamic StorageClass provisioning
  hostPath:                                # Storage backend (replace with nfs, csi, etc. in multi-node clusters)
    path: /mnt/data/app-storage            # Existing directory path on the worker node
    type: DirectoryOrCreate                # Creates the folder on the node if it doesn't already exist

---
# 2. PersistentVolumeClaim (PVC): Developer's request that binds to the static PV
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: static-app-pvc
spec:
  storageClassName: ""                     # Must match the PV's storageClassName ("") so it doesn't trigger a default StorageClass
  accessModes:
    - ReadWriteOnce                        # Must match the PV's accessModes
  resources:
    requests:
      storage: 5Gi                         # Binds to any matching PV with >= 5Gi capacity (will bind to the 10Gi PV above)
  # volumeName: manual-static-pv           # Optional: Uncomment to force binding to this exact PV by name

---
# 3. Pod: Mounts the bound PVC into the container's filesystem
apiVersion: v1
kind: Pod
metadata:
  name: static-storage-pod
spec:
  containers:
    - name: app-container
      image: nginx:alpine
      volumeMounts:
        - name: static-vol
          mountPath: /usr/share/nginx/html
  volumes:
    - name: static-vol
      persistentVolumeClaim:
        claimName: static-app-pvc

```
{% endcode %}

**Lifecycle:** Once a PV is matched (or **bound**) to a PVC, it belongs exclusively to that claim until the PVC is deleted.



A PVC is a request for storage made by a developer/application. Your <mark style="color:red;">**Pod mounts the PVC**</mark><mark style="color:red;">,</mark> **not the underlying disk directly.**

A PVC and PV bind **one-to-one** and exclusively - once bound, the pairing holds until the PVC is deleted. \
When a PVC is deleted, the PV moves to **`Released`** and its **reclaim policy** decides what happens: `Delete` removes the backing PV; \
`Retain` keeps the PV (and data) but it will not rebind automatically — an admin must clean it and remove the old `claimRef` first. A `Released` PV that "won't bind" to a new PVC is expected behavior, not a bug.

**What it defines:** \
How much space the app needs (e.g., `10Gi`), \
Which StorageClass tier it wants, and \
How the volume will be accessed (`AccessModes`):&#x20;

* **ReadWriteOnce (RWO):** Can be mounted as read-write by a _single_ node (standard for most databases).
* **ReadOnlyMany (ROX):** Can be mounted as read-only by _many_ nodes simultaneously.
* **ReadWriteMany (RWX):** Can be mounted as read-write by _many_ nodes at the same time (common for shared file uploads using NFS or EFS).



StorageClass: A template that tells Kubernetes how to dynamically create storage on the fly when a PVC is requested. \
**What it defines:**&#x20;

1. The storage provider (e.g., AWS EBS, Google Persistent Disk, Azure Disk, or local NFS),
2. Performance tiers (SSD vs. HDD), **and**&#x20;
   1. What happens to the data when a user is done with it (**`ReclaimPolicy`**: either `Delete` the disk or `Retain` the data).



#### StatefulSets and ReplicaSets

**Headless services:** A Headless Service (<mark style="color:red;">**`clusterIP: None`**</mark>**)** is a K8s Service that does not allocate a single virtual IP and **does not load-balance traffic.**  No proxying; the client connects directly to the Pod IP.\
**Instead**, it returns the individual DNS records (IPs) of each backing Pod so clients can connect to specific Pods directly.

Unlike Deployments or ReplicaSets, where pods get random identifiers, StatefulSets maintain a stable, predictable identity for each pod, even after rescheduling. \
This stable identity is crucial for stateful applications because it ensures consistent network identities, stable persistent storage, and ordered deployment and scaling.

**Each pod** in a StatefulSet gets its **own dedicated PVC**, ensuring that even if a pod is rescheduled to a different node, it will still have access to its own unique persistent storage. This is vital for stateful applications where each instance needs its own stable storage

StatefulSets are for workloads that need stable identity and persistent storage per replica. \
Typical examples include databases, queue brokers, and clustered stateful systems.

• Stable name: Stable pod ordinal names: `app-0`, `app-1`, `app-2`

• Stable DNS address: Stable DNS names through a headless service

• Stable volume: One PersistentVolumeClaim per pod from `volumeClaimTemplates`

• Ordered rollout and scale behavior by default

A StatefulSet also provides an important safety property: **at most one pod per identity**. \
Before replacing `app-1`, the controller must be certain the old `app-1` is gone — two processes writing the same volume or claiming the same cluster membership would corrupt data. \
This is why StatefulSet pods on a failed node are not replaced automatically until the node object is deleted or the pod is force-deleted.



#### Required Companion: Headless Service <a href="#required-companion-headless-service" id="required-companion-headless-service"></a>

StatefulSets rely on a headless Service for stable DNS records.

**Why StatefulSets Need a Headless Service**\
Imagine a 3-node database cluster (`db-0` is primary, `db-1` and `db-2` are read replicas):

* With a **regular Service**, hitting `db-svc` randomly routes a write query to `db-1` (a read-only replica), causing errors.
* With a **Headless Service** (`serviceName: db-headless`), Kubernetes creates predictable per-Pod DNS entries:
  * `db-0.db-headless.default.svc.cluster.local` → points directly to `db-0`'s Pod IP
  * `db-1.db-headless.default.svc.cluster.local` → points directly to `db-1`'s Pod IP

When `db-0` dies and gets rescheduled with a **new IP**, CoreDNS automatically updates `db-0.db-headless...` to point to the new IP.



**StatefulSets**: Kubernetes resource that allows you to manage stateful workloads using stable naming and state. Stateful apps (Databases, Kafka, ZooKeeper, Elasticsearch)

Similar to ReplicaSets in that both manage the lifecycle of an identical set of Pods. **BUT**,\
StatefulSets make sure Pods **retain their identity(in what sense?)** even after they are rescheduled, & it manage Pods with ordered indexing; like if we have two replica Pods, they will have a suffix in an ordered approach, unlike ReplicaSets, which have unique naming.

ReplicaSets share PVCs across all their Pods, whereas StatefulSets create PVCs per pod replica(again, confused??)

_Does a Headless Service use `kube-proxy`?_\
**Answer:** No. Because there is no `ClusterIP`, `kube-proxy` creates no `iptables`/`IPVS` rules for it. Service discovery happens purely through **CoreDNS**.



<div data-with-frame="true"><figure><img src=".gitbook/assets/image (40).png" alt="" width="563"><figcaption></figcaption></figure></div>



> **Question:** Why does a regular Service break stateful apps??
>
> \
> **Answer**: A regular Service breaks stateful apps because it uses random load balancing behind a single IP, treating all Pods as identical when stateful Pods actually have distinct roles and data. \
> A regular Service assumes Pods are interchangeable and stateless, so it hides their identities behind a load balancer. But StatefulSet Pods have unique roles and data, requiring a Headless Service so clients and peers can address specific Pods directly by DNS name.

{% code expandable="true" %}
```
Interview Answer:
1. Asymmetric Roles (Primary vs. Replica)

• The problem: In a database cluster (like PostgreSQL or MySQL), db-0 is the Primary (handles writes) and db-1/db-2 are Replicas (read-only).
• What breaks: A regular ClusterIP Service blindly round-robins traffic across all three Pods. A WRITE request sent to the Service has a 66% chance of landing on a read-only replica and failing.

2. Peer-to-Peer Discovery & Leader Election

• The problem: Distributed systems (like Kafka, ZooKeeper, etcd, or Cassandra) need nodes to talk directly to each other to sync data, form a quorum, and elect a leader.
• What breaks: Nodes must know the exact list of peers (e.g., "I am node 0, talking to node 1 and node 2"). A regular Service hides individual nodes behind one IP, so a node might accidentally talk to itself or fail to build a cluster membership list.

3. Data Sharding / Partitioning

• The problem: In systems like Redis Cluster or Elasticsearch, data is split across shards—for example, shard-0 holds users A–M, and shard-1 holds users N–Z.
• What breaks: If a client queries a regular Service for User Z, the Service might route the request to shard-0, which doesn't have that data. Clients need direct addressing to hit the exact Pod holding that shard.

4. Broken Replication & Split-Brain Risks

• The problem: Replica Pods (db-1) need a stable target to pull transaction logs from (db-0).
• What breaks: If db-1 tries to replicate from a regular Service IP, it could connect to another replica or itself instead of the primary, halting replication or causing cluster inconsistency.

```
{% endcode %}



If the workload is replaceable and does not require replica identity, use Deployment for simpler operations. Do not use StatefulSet just because an app writes logs or temp files.

```yaml
# 1. Headless Service: Provides stable DNS records for each Pod (e.g., db-0.db-headless.default.svc.cluster.local)
apiVersion: v1
kind: Service
metadata:
  name: db-headless
spec:
  clusterIP: None                     # Required for StatefulSet network identity
  selector:                           # service still uses older selctor
    app: postgres
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432

---
# 2. StatefulSet: Manages ordered Pods + dedicated PVCs per replica
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db-headless
  replicas: 3
  podManagementPolicy: OrderedReady   # Starts db-0, waits for Ready, then db-1, then db-2
  selector:
    matchLabels:                      # new ver of selector, allows matchLabels or matchExpressions
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
              name: postgres
          env:
            - name: POSTGRES_DB
              value: appdb
            - name: POSTGRES_USER
              value: appuser
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata # Subdir avoids lost+found issues on mounted disks
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes:
          - ReadWriteOnce
        storageClassName: fast-ssd-storage # Matches the StorageClass from your earlier example
        resources:
          requests:
            storage: 20Gi

```

**CSI Driver Controller:**\
A CSI (Container Storage Interface) driver controller in Amazon EKS manages volume lifecycle operations—such as provisioning, attaching/detaching, and snapshotting—for Kubernetes workloads across EBS, EFS, and S3.&#x20;

EBS CSI Driver Controller (`ebs.csi.aws.com`)

* **Role:** Runs as a Kubernetes Deployment (`ebs-csi-controller`) using a service account `ebs-csi-controller-sa` with IAM permissions (e.g., `AmazonEBSCSIDriverPolicyV2`) to create, delete, attach, detach, and snapshot EBS volumes.&#x20;
* **Storage Type & Access:** Block storage (`ReadWriteOnce`), bound to a **single Availability Zone** (AZ).&#x20;
* **Best For:** **Single-pod stateful** workloads and **databases** (PostgreSQL, MySQL) needing low-latency block I/O.
* **Key Notes:** Runs on EC2 nodes (not supported on Fargate or EKS Hybrid Nodes); \
  Volume attachment/detachment can add startup latency during pod rescheduling.

EFS CSI Driver Controller (`efs.csi.aws.com`)

* **Role:** Deploys `efs-csi-controller` (using `efs-csi-controller-sa`) to provision volumes/access points, paired with the `efs-csi-node` DaemonSet to mount NFS file systems onto nodes.
* **Storage Type & Access:** Elastic NFS file system supporting `ReadWriteMany` across **multiple AZs** and pods simultaneously. (EFS CSI driver v3.0.0+ also supports mounting Amazon S3 file systems).
* **Best For:** **Shared multi-pod**, **multi-AZ** file storage, CMS platforms, and POSIX-compliant workloads.
* **Key Notes:** Requires EFS mount targets in worker subnets and security group rules allowing NFS traffic.

S3 CSI Driver Controller (`s3.csi.aws.com`)

* **Role:** Integrates Amazon S3 object storage with Kubernetes PersistentVolumes/PersistentVolumeClaims via Mountpoint for Amazon S3.
* **Storage Type & Access:** Object storage exposed as a file system interface (not POSIX-compliant, eventually consistent; traditionally static provisioning, with v2 mountpoint pods requiring capacity/headroom planning).
* **Best For:** **Read-heavy workloads**, data lakes, **analytics**, and **large object/file access**.



**Other Notables:**\
**Amazon EC2 Instance Store CSI Driver (`lis.csi.aws.com`).**\
**Amazon FSx for Lustre (`fsx.csi.aws.com`):** High-performance parallel file system geared toward **HPC**, **AI/ML** training, and massive batch data processing rather than transactional databases.\
**Longhorn:** Cloud-agnostic, Lightweight, CNCF-backed distributed **block storage** that replicates volumes across nodes and backs up snapshots to S3



#### Kubernetes StatefulSets, Replication & AWS DevOps Architecture&#x20;

1\. **Why Databases Need Separate Storage Per Pod.** When running databases in Kubernetes `StatefulSet`, each pod gets its own dedicated `PersistentVolumeClaim` (`volumeClaimTemplates`) rather than sharing a single volume:

* **Data Corruption Prevention:** Standard databases cache data in RAM (Buffer Pools). If a secondary pod reads disk files while the primary modifies them in memory, it reads incomplete writes ("torn pages") and corrupted indexes.
* **Split-Brain Protection:** If a network glitch promotes a secondary pod while the primary is still alive, shared storage causes both primaries to overwrite the exact same disk blocks simultaneously, permanently destroying the database.
* **No Single Point of Failure (SPOF):** If one shared volume or availability zone fails, all replicas go down together. Separate disks ensure independent, full data copies.
* **IOPS Isolation:** Shared volumes force read replicas to compete with the primary for disk I/O, bottlenecking critical write operations.
* **Storage Protocol Limits:** Fast cloud block storage (AWS EBS) is **ReadWriteOnce (RWO)** (single-node attachment only). Sharing across nodes requires network storage like NFS (**ReadWriteMany / RWX**), adding unacceptable latency.

2\. **How Replicas Stay Updated** (Application-Level Replication): Instead of disk sharing, databases replicate over the network via **Transaction Log Streaming** (**WAL** in Postgres, **Binlog** in MySQL, **Oplog** in MongoDB):

1. Client sends a write to the **Primary** pod.
2. Primary commits the change to its own transaction log and dedicated disk.
3. Primary streams that tiny log entry over the network to **Read Replicas**.
4. Replicas apply the log entry to their **own separate disks** and memory caches.

3\. Replication Modes & The "Zero Lag" Myth. True physical zero lag is impossible due to network transit and disk write times, managed via two modes:

| Feature            | Asynchronous _(Default)_                                                                     | Synchronous _(Near-Zero Lag)_                                                                        |
| ------------------ | -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Mechanism**      | Primary commits locally, confirms "Success" immediately, and streams logs in the background. | Primary sends logs and **waits** for replica confirmation before confirming "Success" to the client. |
| **Lag**            | **Milliseconds** (typically 5ms–50ms).                                                       | **Effectively zero** for committed data.                                                             |
| **Write Speed**    | **Fastest** (no network wait).                                                               | **Slower** (waits for network round-trip).                                                           |
| **Data Loss Risk** | Recent unstreamed writes can be lost on primary crash.                                       | **Zero data loss** on failover.                                                                      |

4\. Handling Replication Lag in Production

* **Read-Your-Own-Writes:** Route a user's reads to the **Primary** for a few seconds immediately after they make an update, while routing general traffic to Replicas.
* **Lag-Aware Proxies:** Tools like **ProxySQL** or **PgBouncer/HAProxy** monitor replica lag and temporarily remove lagging replicas from read rotation.
* **Critical Read Routing:** Route financial/auth reads to Primary; route analytics/browsing reads to Replicas.

5\. Why StatefulSets Are Still Essential

* **Stable Network IDs:** Predictable DNS names (`db-0`, `db-1`) allow reliable peer discovery.
* **Sticky Storage:** Re-attaches the exact `PersistentVolumeClaim` if a pod reschedules to another node.
* **Ordered Operations:** Creates and updates pods sequentially (`0 -> 1 -> 2`) to prevent simultaneous downtime.

***

6\. Industry Standard: Managed Cloud vs. Kubernetes Operators

* **Default Standard (90% of companies):** Keep stateless apps in **Kubernetes** and stateful data outside in **Managed Cloud Services** (AWS RDS, Aurora, DynamoDB, GCP AlloyDB).
  * _Why:_ Zero-day-2 maintenance (automated patching, backups, failovers), smaller blast radius during K8s upgrades, and custom disaggregated storage (like Aurora) that avoids EBS single-AZ attachment limits.
* **When Databases Run&#x20;**_**Inside**_**&#x20;Kubernetes (10% of companies):** Managed via **Kubernetes Operators** (e.g., **CloudNativePG** for Postgres, **Vitess** for MySQL) instead of raw StatefulSets.
  * _Used for:_ Massive hyper-scale cost savings, strict multi-cloud/on-prem requirements, custom DB extensions, or ephemeral CI/CD test environments.

7\. AWS DevOps Production Blueprint (EKS + Managed DB)

* **Architecture & Networking:** Stateless apps run in **Amazon EKS** (Private Subnets); **RDS / Aurora / DynamoDB** live outside EKS in **Isolated Private Subnets**. Security Groups allow DB port traffic (`5432`/`3306`) strictly from EKS worker node Security Groups.
* **Secretless / Secure Connections:**
  * **IAM Database Auth (Gold Standard):** Use **EKS Pod Identity** so pods fetch short-lived (15-min) AWS STS tokens—zero static passwords.
  * **Secret Rotation:** Store credentials in **AWS Secrets Manager** and sync them into EKS via **External Secrets Operator (ESO)**.
* **Connection Pooling:** Place **Amazon RDS Proxy** between EKS and RDS/Aurora so rapid pod auto-scaling does not exhaust the database, `max_connections` and failovers happen up to 66% faster.
* **IaC & CI/CD Separation:** Provision VPC, EKS, and RDS with **Terraform / OpenTofu**; deploy apps via **GitOps (ArgoCD)**; run schema migrations via **Kubernetes `Jobs`** (Flyway/Liquibase) as ArgoCD pre-sync hooks.

#### Helm Package Manager

A Kubernetes cluster can consist of a large number of resources depending on applications, and creating and managing so many manifest files individually (including for separate envs) for these applications can be a daunting and inflexible task. Impacts Productivity.\
Hard to standardize the resources across envs and can easily miss best practices.

HELM.&#x20;

1. It is a package manager for Kubernetes. As a package manager, Helm serves a similar purpose to tools like **apt** or **npm**, allowing you to package, distribute, and install Kubernetes applications as a single unit.&#x20;

And like other package managers, it:\
• Supports single-command installation for relevant resources.\
• Solves relevant dependencies for the installation package<br>

2. Templating Engine and Lifecycle Management Capabilities: It helps manage the release lifecycle of Kubernetes applications. Helm provides powerful capabilities for deploying, upgrading, rolling back, and managing the entire lifecycle of your Kubernetes applications. It also works as a template engine: it automatically generates manifest files from a set of given templates.

Standardizing Kubernetes deployments. Improves productivity by reducing repetitive configuration tasks and minimizing deployment errors across environments.

**Helm Charts**: Used to package application resources and dependencies together.&#x20;

Helm Chart Structure:\
chart-name/            # Helm Chart Name \
&#x20; \-  chart.yaml           # Data and MetaData regarding the application, including dependencies\
&#x20; \-  values.yaml         # Configuration values for parameters in Helm chart templates\
&#x20; \-  templates/           # Templates used by Helm to generate manifests.\
&#x20; \-  charts/                 # Dependent charts to be used in this current chart

A chart contains all the resource definitions needed to run an application, including templates, values, dependencies, and metadata. This bundling makes it possible to version, share, and deploy complex applications as a single unit

<pre class="language-bash" data-expandable="true"><code class="lang-bash"><strong># Important Helm Commands
</strong><strong>helm create &#x3C;helm-chart-name>
</strong>
helm template orders . -f values.yaml > orders.yaml

helm install orders . -f values.yaml

helm upgrade orders . -f values.yaml

</code></pre>

#### &#x20;Kubernetes probes - Startup, Liveness, and Readiness

Kubernetes probes are **periodic health checks** run by the **`kubelet`** on a container to decide whether it has finished booting, should keep running, or is ready to take traffic. Probes are essential for maintaining application availability and ensuring robust traffic management within a cluster.

**Startup Probe:** Has the application in the container started running or not? Determines if the application within the container has successfully initialized. This is particularly useful for legacy or slow-starting applications that require extra time before liveness or readiness checks begin.\
**What happens on failure**: Restarts the container (after `failureThreshold` misses)

**Liveness**: Automatically and periodically checks whether the container application is in a healthy and available state or not. If not, it will automatically trigger the restart of the container to try to resolve the issue. \
This is different from Readiness Probes in that Liveness Probes focus on detecting and recovering from application failures rather than managing traffic flow.\
**What happens on failure:** Restarts the container (honoring `restartPolicy` / `terminationGracePeriodSeconds`)

**Readiness**: Determines when a container application is ready to serve/accept user requests. \
<mark style="color:red;">**IMPORTANT**</mark>: Incoming traffic **will not be forwarded** to the particular Pod until its container has passed all the readiness checks defined by the readiness probe. \
Readiness Probes serve as a traffic control mechanism — if a pod fails its readiness check, it's removed from the service's endpoint list, ensuring that no traffic is routed to pods that aren't ready to handle requests.\
**What happens on failure:** Removes Pod IP from Service `EndpointSlices` (no restart)

<mark style="color:red;">**NOTE**</mark>: While a `startupProbe` is running, `livenessProbe` and `readinessProbe` stay paused so slow boots don't trigger restart loops



> How `kubelet` Checks Them
>
> * **`httpGet`:** Expects a `2xx`–`399` response.
> * **`tcpSocket`:** Checks whether a TCP connection opens on the port.
> * **`exec`:** Runs a command inside the container; exit code `0` means healthy.

```yaml
containers:
  - name: api
    image: my-app:latest
    ports:
      - containerPort: 8080
    startupProbe:
      httpGet:
        path: /healthz
        port: 8080
      periodSeconds: 10
      failureThreshold: 30        # Up to 300s; startup budget
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
      periodSeconds: 10
      failureThreshold: 3
    readinessProbe:
      httpGet:
        path: /readyz
        port: 8080
      periodSeconds: 5
      timeoutSeconds: 2


---
#TcpSocket only proves the port accepts connections,
#a hung or half-dead process can still pass it. 

containers:
  - name: redis
    image: redis:7-alpine
    ports:
      - containerPort: 6379
    livenessProbe:
      tcpSocket:
        port: 6379
      initialDelaySeconds: 5
      periodSeconds: 10
      failureThreshold: 3

---

containers:
  - name: postgres
    image: postgres:16-alpine
    livenessProbe:
      exec:
        command:
          - sh
          - -c
          - pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"
      periodSeconds: 10
      timeoutSeconds: 3
      failureThreshold: 3
    readinessProbe:
      exec:
        command:
          - test
          - -f
          - /tmp/app-ready
      periodSeconds: 5

```



#### Using GitHub Actions to Deploy to EKS (OIDC)

```yaml
name: 'Deploy Orders Helm Chart to EKS'

on:
  push:
    branches:
      - main
    paths:
      - 'helm/orders/**.'
      - '.github/workflows/main.yaml'
  workflow_dispatch:
    inputs:
      image_tag:
        description: 'Docker image tag to deploy (defaults to commit SHA if empty)'
        required: false
        default: ''

permissions:
  id-token: write   # Required for requesting the AWS OIDC JWT token
  contents: read    # Required for actions/checkout

env:
  AWS_REGION: ${{ secrets.EKS_REGION }}
  EKS_CLUSTER: ${{ secrets.EKS_CLUSTER }}
  HELM_VERSION: v3.16.3

jobs:
  deploy:
    name: Deploy Orders Service
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Checkout helm directory
        uses: actions/checkout@v4
        with:
          sparse-checkout: |
            helm/orders

      - name: Configure AWS credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_IAM_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Install Helm
        uses: azure/setup-helm@v4
        with:
          version: ${{ env.HELM_VERSION }}

      - name: Connect to EKS cluster
        run: aws eks update-kubeconfig --region "$AWS_REGION" --name "$EKS_CLUSTER"

      - name: Deploy Orders Helm chart to EKS
        env:
          IMAGE_TAG: ${{ github.event.inputs.image_tag || github.sha }}
        run: |
          cd helm/orders
          helm lint . -f values.yaml
          helm upgrade --install orders . \
            --namespace ecommerce \
            --create-namespace \
            --atomic \
            --timeout 5m \
            -f values.yaml \
            --set image.tag="$IMAGE_TAG"

      - name: Verify deployment
        run: kubectl rollout status deployment/orders -n ecommerce --timeout=120s
```



***

### EKS Security

#### Securing Images

1. Base Images: Use alpine or Distroless (it lacks `/bin/sh` and `apk`/`apt` ) Base images or Scratch images
2. Use Official Images (note: they may, still contain **high/critical** vulnerability)\
   Images are **Immutable**. They cannot be edited, any edit will create a new image ver.
3. Use Images with their proper tags or say **Pin the Images with Tags**. Using **tag:latest** is generally not recommended as it keeps changing.

<div align="left"><figure><img src=".gitbook/assets/image (64).png" alt="" width="310"><figcaption></figcaption></figure></div>

<div align="right"><figure><img src=".gitbook/assets/image (65).png" alt="" width="312"><figcaption></figcaption></figure></div>

3. Use **SAST** ie Image vulnerability scanner like **Trivy/Docker Scout/AWS ECR**

{% code title="" overflow="wrap" expandable="true" %}
```bash
trivy image nginx:1.26.1 --severity HIGH,CRITICAL
```
{% endcode %}

With AWS ECR, it uses in-house **AWS Inspector** for the vulnerability scanning. It is Disabled by default.  It scans Images OS and Programming language packages and send the reports to **AWS Security HUB,** so better audit management.\
Also, we can enable continuous scanning.



4. Do not use Root user in Image. Create a **non-privileged user** for image operations. \
   In container security, the **root user** refers to the identity inside the container (User ID `0`), while **privileged** refers to the level of kernel and hardware access granted to the container itself.

If an attacker compromises an app running as **root** inside a standard container, they already have full control inside that container, making it much easier to exploit a vulnerability and break out onto the host machine.

If that container is also **privileged**, breaking out gives the attacker immediate, unrestricted control over the host machine. A "**privileged**" user is any account with elevated system permissions beyond a standard user—which includes **`root`**, users with **`sudo`** access, or processes granted special Linux kernel capabilities. When a container is run in `--`**`privileged`** mode, it strips away almost all security isolation, giving the container direct access to the host's hardware, devices, and kernel

To implement this security best practice in your Dockerfile, you should define a specific user and group, ensuring the application processes do not run with root-level privileges.

#### Recommended Dockerfile Implementation:

```dockerfile
FROM python:3.11-slim

# 1. Install dependencies while still root
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 2. Create a non-privileged, non-root user and group (UID/GID 10001)
RUN groupadd -g 10001 appgroup && \
    useradd -u 10001 -g appgroup -s /sbin/nologin -M appuser

# 3. Copy application files and give ownership to the new user
COPY --chown=appuser:appgroup . .

# 4. Switch to the non-root user for runtime operations
USER appuser

CMD ["python", "app.py"]    
```

#### Key Considerations:

* **Principle of Least Privilege:** By running as a non-root user, you minimize the blast radius if an attacker manages to exploit a vulnerability in your application.
* **File System Permissions:** Ensure that any logs, temporary directories, or configuration files the application needs to write to are explicitly owned by the non-privileged user created in the Dockerfile.
* **Preventing Host Escalation:** Running as root inside a container can sometimes be leveraged to gain host-level access if the container runtime is misconfigured or if specific security capabilities (like `--privileged`) are enabled. Using a dedicated user effectively mitigates this risk.

_**Note**: Ensure your application runs on a port higher than `1024`, such as `8080`, because non-privileged users are blocked by Linux from binding to ports `80` or `443`._

**The `--privileged`** flag essentially turns off container isolation, turning a container's `root` user into the actual `root` user of the host machin&#x65;**.** By default, even if you run as **`root`** inside a container, Docker puts strict walls around what that `root` user can touch on the host. Adding `--privileged` knocks those walls down

* **Without `--privileged` (as container `root`):** If you try to mount the host's main hard drive (`mount /dev/sda1 /mnt`) or change a host kernel setting (`echo 1 > /proc/sys/...`), the host kernel blocks you with `Permission denied` or `Read-only file system`.
* **With `--privileged` (as container `root`):** Both commands succeed.An attacker inside this privileged container can read your Host SSH keys, overwrite host system files, or install malware directly onto the host server.

5. LINTING: Linting can used for **DockerFiles(Hadolint)** in addition to programming code as well as IAC code. Best Practise is go use liniting fo dockerfiles in repo before building the image and uploading to Image Repos.
6. Enable **Tag Immutability** in Image Repos. Enabling tag immutability prevents anyone—including compromised CI/CD pipelines or malicious insiders—from overwriting an existing image tag (like `v1.2.0` or `prod`\
   **Stops Supply Chain Tampering:** Once `myapp:v1.0.4` is pushed, it is locked forever. Any attempt to push a new image with the `v1.0.4` tag is rejected by the registry. Stops bad habits like repeatedly overwriting `:latest` or `:prod` in production deployments.
   1. **Tag with Git Commit SHA or Build ID:** Push images using unique identifiers like `myapp:git-8f92a1b` or semantic versions like `myapp:1.4.2`.
   2. **Pin by Digest in Production:** For maximum security, deploy using the immutable SHA-256 digest (`myapp@sha256:9f86d08...`) in your Kubernetes manifests or Docker Compose files.

#### Service Account

A **Service Account** is an **identity for a&#x20;**_**pod**_ inside Kubernetes, the same way a user account is an identity for a _person_. When a pod runs, it runs "as" a service account. By **default**, every namespace has one called `default`.

It is used for two things:

1. **Inside Kubernetes:** deciding what the pod can do against the Kubernetes API (via RBAC). For example, "this pod may list other pods."
2. **Towards AWS:** with IRSA or Pod Identity, a service account is linked to an IAM role. Any pod using that service account gets that role's AWS permissions.

```yml
#This pod can now access S3 through my-app-s3-role, and 
#a different pod without this service-account cannot.
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: prod
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/my-app-s3-role   # IRSA
---
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  namespace: prod
spec:
  serviceAccountName: my-app-sa    # pod runs as this identity
  containers:
    - name: app
      image: my-app:latest
```

#### Cluster Access Management

**User Access** \
Managing user access in Amazon EKS relies on the integration between Kubernetes RBAC (Role-Based Access Control) and AWS IAM. \
**Authentication** is handled by the AWS IAM Authenticator, which maps AWS IAM users or roles to Kubernetes groups and users.

Kubernetes does not have native objects to represent user accounts. It offloads it on the K8 administrators, to provide a way to user access and **authentication**..\
Once authentication is being handled, then that **user** needs to be **authorized** to perform any actions in the cluster. In K8, this is handled by native RBAC using roles and rolebindings.

**RBAC:** A standard Kubernetes **authorization** method that:\
uses **Roles** and ClusterRoles to define permissions (what actions can be performed), and **RoleBindings** to assign those permissions to specific users, groups, or service accounts.

<mark style="color:$danger;">**IMPORTANT**</mark>: \
1\. Both Role and ClusterRole only supports "**allow-only permissions**". strictly additive ("allow-only"), **everything is denied by default.** Cannot add deny rules.\
**You can access everything right away** after cluster creation is because, your initial cluster credentials are pre-bound to the built-in `cluster-admin` rol&#x65;**.** When you create a cluster, the provisioning tool automatically generates an initial admin identity.

* Every Kubernetes cluster comes with default `ClusterRoles` and `ClusterRoleBindings` already created at startup. The `cluster-admin` role grants `*` (all actions) on `*` (all resources) across the entire cluster.
* In case of EKS cluster, AWS automatically maps the IAM user or role that created the cluster into Kubernetes as a cluster administrator (either via EKS Access Entries or the `aws-auth` ConfigMap bound to `cluster-admin`).

You only experience the "**default-deny**" behavior when you create **secondary** identities; A new `ServiceAccount` for a Pod or A new IAM user/role in AWS that didn't create the cluster.

\
2\. Roles are namespace scoped i.e **When you create a `Role`, it only defines permissions for resources within a single, specific namespace.** Roles are applied to namespaced objects like depl, pods, ingress etc whereas ClusterRole applies to the whole cluster level, eg: node etc.&#x20;

{% code title="#Role applied only to All Deployments in a Namespace
" expandable="true" %}
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: deployment-manager
rules:
- apiGroups: ["apps"]          # Deployments live in the "apps" API group
  resources: ["deployments"]   # Only affects Deployments, nothing else
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  
---

apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: single-deployment-editor
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  resourceNames: ["web-frontend"] # Strictly limited to this Deployment name
  verbs: ["get", "update", "patch"]

---
#Full Namespace Access (Role).Better alternative available using the Built-In admin ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: dev-namespace-admin
rules:
- apiGroups: ["*"]    # Covers core (""), apps, batch, networking.k8s.io, etc.
  resources: ["*"]    # Covers all resource types (Pods, Deployments, Secrets, etc.)
  verbs: ["*"]        # Covers all actions (get, list, create, update, delete, etc.)

  

```
{% endcode %}

**Bindings:** The mechanism that connects an K8s native **identity** (User, Group, or ServiceAccount) to a specific set of permissions defined in a Role or ClusterRole. `RoleBindings` and `ClusterRoleBinding`

<figure><img src=".gitbook/assets/image (60).png" alt=""><figcaption></figcaption></figure>

1\. <mark style="color:red;">**Authentication (AuthN)**</mark>: "Who are you?"\
Standard Kubernetes\
In vanilla Kubernetes, the API server does not have a built-in user database. You must configure and maintain the identity providers yourself:

* **Human Users:** Typically authenticated via client X.509 certificates signed by the cluster's Certificate Authority (CA), or by configuring the API server with an external **OIDC (OpenID Connect)** provider (like Okta, Keycloak, or Dex).
* **Workloads (Pods):** Authenticated internally using **ServiceAccount** tokens (projected JWTs) to talk to the Kubernetes API. Giving pods access to external cloud resources requires manually managing secrets or third-party tools.

Amazon EKS\
EKS **offloads identity verification to AWS** while keeping Kubernetes-native options available:

* **Human & CI/CD Users (IAM Integration):** Users **authenticate** using AWS credentials (`aws eks get-token`). EKS automatically validates the <a href="https://docs.aws.amazon.com/STS/latest/APIReference/Welcome.html" target="_blank">AWS STS</a> caller identity and maps it to a Kubernetes user/group.
* **Pod-to-AWS Services:** EKS provides two native mechanisms so pods never need static AWS keys:
  * **EKS Pod Identity (Recommended):** Uses a lightweight agent(DaemonSets) on worker nodes to exchange a pod's ServiceAccount token for temporary AWS IAM credentials.
  * **IRSA (IAM Roles for Service Accounts):** Uses an OIDC identity provider per cluster to let ServiceAccounts assume IAM roles via AWS STS.

2\. <mark style="color:red;">**Authorization (AuthZ)**</mark><mark style="color:red;">:</mark> "What can you do?"\
Standard Kubernetes\
Once authenticated, the API server evaluates permissions primarily through **RBAC**:

* You define `Roles` or `ClusterRoles` (sets of API verbs like `get`, `list`, `create` on resources like `pods` or `deployments`).
* You attach them to subjects (Users, Groups, ServiceAccounts) using `RoleBindings` or `ClusterRoleBindings`.
* _Challenge:_ Managing RBAC YAML manifests across dozens of clusters requires GitOps pipelines or custom tooling.

Amazon EKS\
EKS supports standard Kubernetes RBAC, **plus** an AWS-native authorization layer:

* **EKS Access Entries & Access Policies:** Instead of editing a fragile `aws-auth` ConfigMap or writing boilerplate RBAC YAML for cluster admins, you manage permissions directly via the AWS API, CLI, or Terraform. You attach **AWS-managed Pre set Access policies** (e.g., <mark style="color:$danger;">**`AmazonEKSClusterAdminPolicy`**</mark>, `AmazonEKSViewPolicy`) directly to IAM principals.\
  Cluster-Wide Control: `AmazonEKSAdminPolicy` & `AmazonEKSAdminViewPolicy`\
  Namespce Control: `AmazonEKSEditPolicy` & `AmazonEKSViewPolicy`<br>
* **Hybrid Evaluation:** When a request hits an EKS cluster, EKS checks **both** its native Access Policies and standard Kubernetes RBAC—allowing access if _either_ grants permission (depending on the cluster's authentication mode).



**IRSA (IAM Roles for Service Accounts):** An AWS-specific feature that utilizes **OIDC** providers to **map** an **IAM role to a Kubernetes ServiceAccount**. This allows pods to receive temporary, scoped AWS credentials through environment variables without needing long-lived node-level permissions.

**Pod Identity:** A newer, simplified AWS method that automates the management of IAM credentials for pods using the **Amazon EKS Pod Identity Agent (a daemonset)**. It removes the need for OIDC configuration, making it easier to manage permissions across multiple clusters and accounts.



#### Federated IAM Users and Roles in EKS

In an Amazon EKS environment, "Federation" refers to the ability to use your existing corporate identity (e.g., AWS IAM users, roles, or external providers connected to AWS) to authenticate with the Kubernetes API. Federation means an external IdP (SAML, OIDC, AWS IAM Identity Center) vouches for someone, and STS exchanges that for temporary credentials on an IAM role. By leveraging AWS IAM, you avoid the need to manage a separate, manual database of user accounts inside Kubernetes.

<figure><img src=".gitbook/assets/image (61).png" alt="" width="375"><figcaption></figcaption></figure>

##### Kubernetes Cluster Users & Access Models:

* **Cluster Creator (The Bootstrap Admin):**
  * The IAM principal that creates the cluster, can be bootstrapped as cluster admin via an access entry (`bootstrapClusterCreatorAdminPermissions`). It's on by default in the API and console. **Better practice**: turn it off and grant admin explicitly to a dedicated admin role.
  * This identity acts as the initial super-user, possessing full administrative control over the Kubernetes API. They are responsible for configuring Access Entries to map additional IAM identities to Kubernetes RBAC groups or policies.&#x20;
  * **NOTE**: The cluster's authentication mode must be `API` or `API_AND_CONFIG_MAP` for access entries to work.
* **Federated IAM Users (Access Entries):** EKS only ever sees the role session. So the access entry should map the role the federated users assume, not an individual user.
  * Instead of creating "internal" Kubernetes users, administrators use **EKS Access Entries**.
  * You map an IAM ARN (e.g., `arn:aws:iam::[############]:role/developer-name`) directly to the cluster.
  * By attaching AWS-managed **Access Policies** (e.g., `AmazonEKSEditPolicy`), these users/roles gain granular permissions without requiring local `User` objects within the cluster. Also these IAM users/roles are namespace scoped, meaning we can restrict cluster access permissions.
  * <mark style="color:red;">**NOTE**</mark>: The principal needs `eks:DescribeCluster` to run `aws eks update-kubeconfig`. That is separate from Kubernetes authorization.
* **Standard Kubernetes Users (RBAC-Bound):**
  * If you choose to bypass IAM-based access for specific service accounts or internal testing, you can define traditional Kubernetes `User` objects.
  * These users rely entirely on **RBAC (Role-Based Access Control)**. Their capabilities are constrained by `Roles` (namespace-scoped) or `ClusterRoles` (cluster-wide), paired with `RoleBindings` or `ClusterRoleBindings`.
  * **Note:** These users do not exist in IAM; they are authenticated via certificates or OIDC tokens, making them more difficult to manage at scale compared to Federated IAM identities.







#### **Network Access**&#x20;

**WHY**<mark style="color:red;">**:  By default, all traffic between pods is un-restricted and un-encrypted.**</mark>

Network access controls ensure that traffic flows securely between pods, services, and external resources. This is primarily managed through:

* **Security Groups for Pods:** Allows you to apply specific AWS security groups to individual pods, enabling native AWS firewall rules at the pod level rather than the node level.
* **Kubernetes Network Policies:** Acts as a virtual firewall for pods, allowing you to define granular ingress and egress rules based on labels, namespaces, or IP blocks.
* **Network Access Control Lists (NACLs) & VPC Security Groups:** Protects the cluster infrastructure at the subnet and node levels, managing traffic entering or leaving the VPC environment.

##### **Kubernetes Network Policies**

By default, Kubernetes implements a flat networking model where all pods within a cluster gets its own IP address and can communicate with one another without encryption or restriction.**EKS achieves this** using **Amazon VPC CNI plugin**.

In traditional Docker networking, containers sit behind a private bridge network on a host and require port mapping and NAT to talk to containers on other hosts. Kubernetes eliminates that complexity with three core rules:

* **Every Pod gets its own IP:** Pods do not share the node's IP for pod-to-pod traffic; each Pod is treated like a first-class citizen on the network with a unique IP.
* **No NAT between Pods:** Any Pod on Node A can talk directly to any Pod on Node B using their exact Pod IPs—no port forwarding or address translation occurs.
* **Symmetric visibility:** The IP address a Pod sees itself as having is the exact same IP address that other Pods see it as having.

The VPC CNI attaches ENIs to your EC2 worker nodes and assigns those secondary VPC IP addresses directly to your Pods—making your Pods native citizens of your AWS VPC. _Because all Pods can talk to each other by default in a flat network, you want to restrict traffic between Pods._

To restrict & secure this traffic, Kubernetes utilizes **Network Policies**, which act as a firewall for pods, functioning similarly to Security Groups for EC2 instances.These policies manage ingress and egress traffic between pods and can also be used to regulate communication between pods and resources located outside the cluster.

**Additive "Allow-Only" Model:** Policies strictly support "**allow-only**" rules. There is no concept of an explicit "deny" rule; if a policy is applied to a pod, everything is denied by default unless an explicit rule is created to permit the traffic. **Default Deny Mechanism:** Once a network policy is applied to a specific set of pods within a namespace, any traffic not explicitly permitted by a rule is dropped.

**Namespace Scoped:** Much like Kubernetes Roles and RoleBindings, Network Policies are limited to the namespace in which they are created. **Granular Targeting:** Administrators can apply these policies to specific subsets of pods within a namespace by utilizing labels and selectors.

##### **VPC Security Groups and NACLs:**

When an EKS cluster is created, When you create an Amazon EKS cluster, AWS automatically creates a **Cluster Security Group** (often named something like `eks-cluster-sg-<cluster-name>-<id>`), which allows communication between Control plane and nodes from managed node group

It acts as a statefull virtual firewall that **automatically by-default allows** all unrestricted traffic between the **EKS Control Plane** (managed by AWS) and your **Managed Node Groups** (your EC2 worker nodes). Without it, the Kubernetes API server (control plane) **couldn't** communicate with the `kubelet` running on your worker nodes to schedule pods, pull logs, or run `kubectl exec`, and your nodes couldn't report their status back to the control plane.



**Node-Level Security Groups (and the Least-Privilege Problem):** You can attach additional Security Groups to worker node ENIs to allow traffic to/from external AWS resources (such as RDS databases or Load Balancers). However, because standard pods share the node's ENIs, **every pod on that node inherits the exact same Security Group rules**, violating the **principle of least privilege** when pods require different access levels.\
**Security Groups for Pods (Fine-Grained Control):.** Because of VPC\_CNI, Pods becomes first clas citizens , meaning each pods has it won IP address using **special network interface called Trunk network interface**, which allows each pods to have their own network interface.&#x20;

* **Trunk ENI:** Attached to the EC2 worker node to manage pod-level network multiplexing.
* **Branch ENI:** Dynamically provisioned per pod and linked to the Trunk ENI. Because a Security Group attaches to an ENI, assigning a Branch ENI to a pod lets you apply **dedicated AWS Security Groups directly to individual pods** for fine-grained traffic control.

VPC applies this and assign IP addreses from that same network CIDR range these interfaces. and because anything to which network interfaces can be attached, implies that Security Groups can also be applied on to tht ENI. This is much better for fine-grained traffic control for each Pods directly.<br>

<figure><img src=".gitbook/assets/image (63).png" alt="" width="563"><figcaption></figcaption></figure>

**For Implementation**: we create **Security Group Policy** to specify \
the pods in namespace and \
Security Group ID's to to describe which SG to apply to these pods.

NOTE: SGs for PODs ate only supported for specific NITRO instances only, and also there is a limit on the number of interfaces per instance type.

* **Max ENIs per Instance:** Depends on the **instance type** (e.g., `t3.micro` = 2, `m5.large` = 3, `c5.18xlarge` = 15+).
* **ENI Rules:**
  * Starts with 1 **primary ENI (`eth0`)** that cannot be detached; **secondary ENIs** can be moved between instances.
  * ENIs must be in the **same Availability Zone** as the instance.
  * Fewer allocated **ENA queues** can free up capacity for max ENIs on supported instances.
* **Multiple IPs per ENI:** One ENI is **not** limited to one IP. It holds **1 primary private IPv4** plus multiple **secondary private IPv4s**, **IPv6s**, and **1-to-1 mapped Elastic IPs**.
* **IP Limits per ENI:** Also scales by instance type (e.g., `t3.micro` = 2 IPs/ENI, `m5.large` = 10 IPs/ENI, `c5.18xlarge` = 50 IPs/ENI).
* **OS Note:** The guest OS must recognize newly added secondary IPs (modern Amazon Linux/Ubuntu AMIs do this automatically).
* **CLI Check:** `aws ec2 describe-instance-types --instance-types <type> --query 'InstanceTypes[].NetworkInfo'`&#x20;



**VPC NACLs (Network Access Control Lists):** Unlike stateful Security Groups that operate at the ENI/instance/pod level, **NACLs** act as **stateless** firewalls at the **VPC subnet level** (requiring explicit inbound and outbound rules) and affect all nodes and pods running inside that subnet.

##### Traffic Encryption:

For traffic encryption between Pods or between Pods and Services:

• SSL/TLS Cert at Load Balancer level.\
• Service Mesh: apply encryption between PODS.\
• Use **NITRO** instances: use encryption by default, but very limited availability, Check latest docs before.<br>

##### Securing access from Pod to AWS services:

Manage access between Application running in Pod to the AWS Services using IAM Roles. Pods by-default uses **IAM Roles/Instance-Profiles** of the instance in case of requiring access to the AWS services. This, again as before in case of Security groups with Node, creates a issue with **principle of least privilege** as in the pods which does not even require permission access to the services will get that due to Instance Profile.

AWS way for tackling this issue:

**IRSA (IAM Roles for Service Accounts):** An AWS-specific feature that utilizes **OIDC** IdP to **map** an **IAM role to a Kubernetes ServiceAccount**. This allows pods to receive temporary, scoped AWS credentials through environment variables without needing long-lived node-level permissions. Amazon EKS automatically creates the cluster's **OIDC issuer URL**, but it does NOT automatically create the corresponding IAM OIDC Identity Provider in your AWS account.

**Pod Identity:** A newer, simplified AWS method that automates the management of IAM credentials for pods using the **Amazon EKS Pod Identity Agent (a daemonset)**. This agent/daemonsets needs to **installed** first as **EKS managed add-on**.

It removes the need for OIDC configuration. Here, each Pod gets access to the required services by using IAM roles associated with the service account of pods. By default, each namespace have its own default service account named **`default` ,** relying on it for everything means any pod running in that namespace inherits the exact same IAM permissions.\
By creating **separate** ServiceAccounts (e.g., `s3-reader-sa`, `dynamodb-writer-sa`), you can map specific IAM roles only to the exact pods that need them via **EKS Pod Identity** (or IRSA).

{% code title="" %}
```yaml
#Create ServiceAccount in K8 cluster
kubectl create serviceaccount my-app-sa -n my-namespace

#Reference the ServiceAccount in your Pod or Deployment YAML so it stops using default:
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  namespace: my-namespace
spec:
  serviceAccountName: my-app-sa  # <-- Overrides the 'default' SA
  containers:
    - name: app
      image: my-app-image

```
{% endcode %}



**NOTE**: EC2 instance profiles are completely bypassed for pod-level AWS permissions. Your application pods **do not** use the EC2 instance profile to access AWS services.

**BEST PRACTISE:**\
Because **pods without a Pod Identity** association could theoretically fall back to querying the EC2 Instance Metadata Service (IMDSv2) and inherit the node's instance profile permissions, AWS recommends blocking pod access to IMDS (by setting the EC2 metadata hop limit to `1`) and keeping the EC2 instance profile strictly scoped to minimal node-management policies (`AmazonEKSWorkerNodePolicy`, `AmazonEC2ContainerRegistryReadOnly`, and `AmazonEKS_CNI_Policy`).











***

### EKS Networking

Kubernetes Networking Model: **IP-per-pod model**\
Each Pod gets its own **unique cluster-wide private IP Address**. And, \
Containers in that Pod share that same IP Address. uses **localhost** for internal communication with each other in case of multi container pod.\
Any Pod can talk to any other Pod across any node without Network Address Translation (NAT).

<div data-with-frame="true"><figure><img src=".gitbook/assets/image (42).png" alt=""><figcaption></figcaption></figure></div>

Although Kubernetes defines the networking model, it does not include the networking implementation by itself. Kubernetes does not ship with built-in code to create virtual cables, assign IPs, or route packets between servers. Without an external tool installed, Pods cannot communicate across nodes.\
It uses a **pluggable** model where the admin has the option to choose.   To bridge the gap, Kubernetes uses a standard interface called the **Container Network Interface (CNI)**. \
Because different organizations run Kubernetes in vastly different environments (bare-metal data centers, AWS, local laptops), a single networking setup wouldn't fit everyone. Cluster administrators can pick and plug in whichever CNI plugin best fits their infrastructure, like Cilium, Calico, or cloud-native options like AWS VPC CNI/AzureCNI



"**Pods are first-class citizens in a VPC network**": Traditionally, container platforms hid containers behind the host machine's IP address using port mapping and NAT—making containers invisible to the outside network.\
When a cloud provider's CNI plugin (like the AWS VPC CNI or Azure CNI) is used, **Pods receive real, native IP addresses directly from your cloud Virtual Private Cloud (VPC) subnet**.

* **No translation needed.** To the cloud network, a Pod looks just like a regular Virtual Machine (EC2 instance or VM).
* **Direct integration.** Cloud firewalls (Security Groups), VPC routing tables, and VPC Flow Logs can interact with and monitor individual Pods directly by their IP address,

**Being a "first-class citizen" means an object has its own direct identity and native privileges within a system**, rather than hiding behind a parent host.

**Why Do We Need This?**\
Making Pods first-class citizens solves four major infrastructure headaches:

* **Faster Network Speed:** Without NAT, the host server doesn't have to constantly rewrite packet headers or wrap traffic inside extra virtual tunnels (overlays). Packets travel directly across the cloud network at native hardware speeds.
* **Easy Troubleshooting:** When traffic leaves a Pod, your cloud network logs (like VPC Flow Logs) record the Pod's exact IP address.
* **Direct Security Rules:** You can attach cloud firewalls (like AWS Security Groups) directly to a specific Pod.

The <mark style="color:red;">**biggest catch is IP exhaustion**</mark>. Because every single Pod eats up a real IP address from your cloud subnet, spinning up thousands of Pods can quickly drain all available IPs in a small VPC.



A **CNI (Container Network Interface)** <mark style="color:red;">**plugin**</mark> is the networking equivalent of CSI—while CSI manages **storage** for pods, CNI manages **networking** (assigning IP addresses to pods and enabling pod-to-pod and pod-to-network communication).

**Amazon VPC CNI** (Default in EKS): \
Designed by AWS specifically for AWS EKS. Comes pre-installed with the EKS cluster. Runs as a DaemonSet (aws-node), AWS EKS ships with the VPC CNI plug-in by default.

* **How it works:** Assigns real **AWS VPC IP addresses** directly to Kubernetes pods using Elastic Network Interfaces (ENIs) attached to your EC2 worker nodes.
* **Pros:** Native AWS performance (no overlay network encapsulation overhead), direct integration with VPC Security Groups (Security Groups for Pods), VPC Flow Logs, and AWS load balancers.
* **Cons / Caveats:** Can exhaust VPC subnet IPv4 addresses quickly on large clusters (<mark style="color:red;">mitigated</mark> using **Prefix Delegation** or IPv6), and does **not natively enforce Kubernetes `NetworkPolicy`** unless enabled via its built-in eBPF network policy engine.

Popular Third-Party Alternatives CNI Plugins for EKS. You can run these either in **overlay mode** (completely replacing the AWS VPC CNI to **save VPC IPs**) or in **chaining mode** (keeping AWS VPC CNI for IP allocation while adding advanced policy/observability features): **Calico**/\
**Cilium**: Uses **eBPF** instead of `iptables` for high-performance routing, L3–L7 Network Policies.



```shellscript
#VPC CNI runs as DaemonSets in an EKS cluster
kubectl get ds -A                            # -A for all namespaces

kubectl get node
kubectl get pod

kubectl describe node
kubectl describe pod -o wide    

```



Ref:\
[https://github.com/aws/amazon-vpc-cni-k8s](https://github.com/aws/amazon-vpc-cni-k8s)\
[htConfigurations.amazon.com/eks/latest/userguide/pod-networking-use-cases.html](https://docs.aws.amazon.com/eks/latest/userguide/pod-networking-use-cases.html)\
[https://docs.aws.amazon.com/eks/latest/userguide/cni-iam-role.html](https://docs.aws.amazon.com/eks/latest/userguide/cni-iam-role.html)<br>

#### Service Discovery:

What is a Service in K8s: Network Abstraction as Configuration. **Network abstraction** hides complex underlying network hardware, protocols, and routing details behind a simplified interface.\
• Exposes Applications over the network by providing a stable endpoint to ephemeral Pods.\
• Selects Pods using a selector \
• Does the load balancing&#x20;

<mark style="color:red;">**IMPORTANT**</mark>: Service CIDR Block is different and unique from Pods CIDR Block.

<div data-with-frame="true"><figure><img src=".gitbook/assets/image (43).png" alt="" width="449"><figcaption></figcaption></figure></div>

#### **CoreDNS:**

Native K8s component that helps with service discovery.  Preinstalled in EKS.\
**CoreDNS is the built-in DNS server** that runs inside every modern K8s cluster. \
Assigns a DNS name to a service using A/AAAA records. i.e., an IP-to-DNS record entry.\
CoreDNS translates internal Kubernetes names into internal cluster IP addresses. \
It runs as a **Deployment with** **2 replica Pods** inside the `kube-system` namespace and watches the **Kubernetes API** for changes.

What is Service Discovery:&#x20;

> **Service Discovery** in K8s is the mechanism that allows a client Pod to dynamically locate a destination workload using a stable, human-readable DNS name instead of hardcoding volatile Pod IPs. \
> By default, **CoreDNS** translates the Service's DNS name into the Service's static virtual **`ClusterIP`**, and **`kube-proxy`** transparently routes that traffic to a healthy backing Pod's IP behind the scenes.

**(**_**Note**: The only exception is a **Headless Service**, where CoreDNS bypasses the `ClusterIP` and returns the direct Pod IPs)._



**How CoreDNS Helps in Service Discovery**\
Kubernetes pairs a resource called a **Service** (which gives a group of Pods a single, permanent IP address) with **CoreDNS** (which gives that permanent IP a human-readable name).<br>

How can applications running in the cluster communicate with each other?\
How does a client Pod find and access the Application?

Here is what happens step-by-step when a `frontend` Pod wants to talk to a `backend` Pod:

1. **Creation:** You create a Kubernetes Service named `backend`. Kubernetes assigns it a permanent virtual IP (e.g., `10.96.0.15`).
2. **Registration:** CoreDNS immediately detects this new Service and creates a DNS record linking the name `backend` to `10.96.0.15`.
3. **Lookup:** Your `frontend` app simply makes a web request to `http://backend`. Before sending the data, the `frontend` Pod asks CoreDNS, _"What is the IP address for `backend`?"_
4. **Resolution:** CoreDNS replies with `10.96.0.15`.
5. **Routing:** The `frontend` Pod sends traffic to `10.96.0.15`, and Kubernetes seamlessly forwards it to one of the healthy `backend` Pods—even if those Pods were destroyed and recreated five minutes ago with completely new IPs.



#### Traffic Management in Amazon EKS

1\. Internal cluster communication:

a. Through Service \
&#x20;   "type: **ClusterIP"**: Default Service type. \
&#x20;   Cluster-scoped, Static, Virtual IP address for the lifetime of the service



2\. Exposes Applications running inside their EKS clusters to **external client traffic**.\
\
a. Through Services: \
&#x20;   type: LoadBalancer: Creates an AWS Classic Load Balancer to serve external client traffic to the app.\
&#x20;   Uses AWS Cloud Controller Manager(old)

b. Through Services:\
&#x20;   type: LoadBalancer: Creates an AWS NLB. \
&#x20;   Uses the latest AWS Load Balancer Controller.

<div data-with-frame="true"><figure><img src=".gitbook/assets/image (44).png" alt="" width="563"><figcaption></figcaption></figure></div>

{% embed url="https://kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/" %}

{% embed url="https://docs.aws.amazon.com/eks/latest/userguide/network-load-balancing.html" %}

&#x20;\
3\. Through Ingress:\
&#x20;   type: Ingress. Creates an AWS ALB. \
&#x20;   Uses the latest AWS Load Balancer Controller.

```yaml
appVersion: v1
kind: Service
metadata: 
  name: my-lb-service
  namespace: lb           # should be in the same namespace as the workload pod 
spec:
  type: LoadBalancer
  selector:
    app: A
  ports:
  -  protocol: TCP
     port: 80
     TargetPort: 8080
   
```



#### AWS Load Balancer Controller

Before this, we had **AWS Cloud Controller Manager(CCM).**

Responsibilities for cloud-specific functions:\
• Watching for ServiceObjects\
• Creating a Classic Load Balancer automatically (when service type: LoadBalancer is invoked)

When we create a Service "type: LoadBalancer", CCM creates a CLB by default.\
Limited in functionality, and development work has stopped; no feature updates; only receives bug-fix and security updates.

**AWS Load Balancer Controller(LBC)**: Latest,Modern\
Comes with More Advanced feature Configuration (using **Annotations**)\
Enables the use of more advanced AWS Load Balancers (like NLB, ALB).

\
Enables automatic deployment of Network Load Balancers (NLB) for service resources and Application Load Balancers (ALB) for ingress resources.\
For the Service resource, it can provision a Network Load Balancer.\
For Ingress resources, it can provision an Application Load Balancer.

{% embed url="https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html" %}

{% embed url="https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/installation" %}

**Best Practices** for Controller Installation & Security:  \
**Use HELM** to deploy AWS Load Balancer Controller to an EKS Cluster using the official AWS EKS Helm chart. The AWS Load Balancer Controller must be installed separately — it's not included by default in EKS clusters.\
**Prefer IRSA** "IAM Role for Service Account" when installing the Controller.



#### External Traffic with Network Load Balancer

**Requires**: Installed AWS Load Balancer Controller.

<div data-with-frame="true"><figure><img src=".gitbook/assets/image (45).png" alt="" width="563"><figcaption></figcaption></figure></div>

Using Annotations (For advanced configuration)\
Attach metadata to Kubernetes resources.

{% code title="" %}
```yaml
apiVersion: app/v1
kind: Service
metadata:
  namespace:
  name:
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip 
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing

spec:
  ...
  type: LoadBalancer
  loadBalancerClass: service.k8s.aws/nlb  #AWS LCB provisions an internal NLB by default.
```
{% endcode %}

<mark style="color:red;">**IMPORTANT**</mark>: NLB Scheme (internal/internet-facing): AWS LCB provisions an internal NLB by default.<br>

**LB Target Type:**   \
**IP Target**            : Traffic from NLB to POD IP **directly. (RECOMMENDED)**\
**Instance Target** : Traffic from NLB to any cluster Node. The node forwards it to the POD. (more HOP, therefore more latency)

&#x20;                   NLB ---> AWS EC2 Target Group ---> Targets (Instance/IP)<br>

**Annotation Reference:**

{% embed url="https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/service/annotations/" %}

#### Ingress

Expose **web-based applications(HTTP/HTTPS)** to external clients using **Layer 7** routing through Application Load Balancers (ALB).

An Ingress resource using the AWS Load Balancer Controller will provision an Application Load Balancer.

<figure><img src=".gitbook/assets/image (46).png" alt="" width="563"><figcaption></figcaption></figure>

Ingress defines routing rules to route the traffic to backend-specific **services of type:ClusterIP.**&#x20;

<mark style="color:red;">**IMPORTANT**</mark>**:** The Ingress resources d**epend on backend-specific Service** resources, as backend services are responsible for grouping the pods with matching labels using label selectors.

<figure><img src=".gitbook/assets/image (47).png" alt="" width="563"><figcaption></figcaption></figure>



Unlike the Service resource, which supports a single application service to be exposed, Ingress can support multiple application services using multiple service routing paths.



Though both move traffic to backends,  \
**ALB / Ingress** performs content-aware <mark style="color:red;">**routing**</mark> at Layer 7 (HTTP/HTTPS), while \
**NLB / Services** perform connection- or flow-level <mark style="color:red;">**forwarding**</mark> at Layer 4 (TCP/UDP/TLS) or cluster service endpoints.



A Kubernetes `Ingress` resource only declares routing rules; an Ingress controller (such as the AWS Load Balancer Controller or NGINX) provisions and enforces the actual routing behavior.\
**NLBs** can also be paired with an **Ingress controller (like NGINX)** when you want Layer 4 forwarding at the edge plus Layer 7 routing inside the cluster.



{% code title="ingress-alb.yaml" %}
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb    
  # IMP: an Ingress resource does not have a type field.
  # It uses spec.ingressClassName to specify which Ingress controller should process its routing rules.
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx
            port:
              number: 80
 
```
{% endcode %}

**IMPORTANT**: An Ingress resource does not have a **type** field. It uses **spec.ingressClassName** to specify **which** Ingress controller should process its routing rules.\
T**here are dozens of different Ingress controller options (**&#x4B;ubernetes doesn't ship with a built-in Ingress controlle&#x72;**),** and you can **even** run **multiple Ingress controllers simultaneously** inside the same Kubernetes cluster.

**NGINX**, **AWS Load Balancer Controller (ALB)**, **Traefik**, **HAProxy**, **Envoy / Contour**, **Istio**, **Kong**, or **GCE (Google Cloud)**

**Running multiple controllers in one cluster:** A single cluster often uses two different controllers for different workloads:

* **`ingressClassName: alb`** for public web apps that need AWS WAF.
* **`ingressClassName: nginx-internal`** for internal microservices or traffic arriving via an NLB with a static IP.

Without `ingressClassName` every installed controller would try to claim and process every `Ingress` object in the cluster, causing conflicts.



#### Advanced: Network Policy

Implement Traffic Control and Security measures using Kubernetes Network Policies.

NetworkPolicy allows you to specify how a **Pod** is allowed to communicate with:\
• **Other Pods**\
**• Namespaces**\
**• IP Blocks**\
\
Note: Network Policy is **disabled by default.** Please view the documentation for instructions\
to enable on EKS clusters v1.25 or later.

Defining network policy is part of core K8s; its implementation is left to the CNI. \
In AWS, VPC\_CNI is required.



**Kubernetes (without a policy)** is **Default Allow**.

**A NetworkPolicy object (once applied to a Pod)** is **Default Deny** (an allowlist).\
All traffic is allowed until a policy selector matches a POD.\
Once enabled on a Pod, all traffic that does not have specific rules defined gets denied.

Kubernetes NetworkPolicies do not have an `DENY` action—they only have `ALLOW` rules.

How it Works in Practice:\
Imagine you have a Pod with the label `app: database`.

1. **No NetworkPolicy exists:** Everyone can connect to `app: database`.
2. **You apply a "Default Deny" policy:** You create a policy selecting `app: database` with an empty `ingress: []` rule. The Pod is now isolated, and **100% of incoming traffic is blocked**.
3. **You add an "Allow" rule:** You add a policy allowing traffic from `app: backend`. Because policies are additive, `app: backend` can now connect, while **everything else remains denied**.



Network Policy is defined separately for:\
**Ingress:** Traffic inward to Pod\
**Egress:** traffic outward from Pod

Direction Matters (Ingress vs. Egress)\
It applies separately to incoming and outgoing traffic depending on what is listed in the policy's `policyTypes`:

* If a policy only specifies `Ingress` incoming traffic becomes **default deny**, while outgoing (`Egress`) traffic remains **default allow**.
* Traffic is only locked down in the specific direction(s) that a policy targets.

\
Here, in this case, NetworkPolicy is attached to POD A, which means it will govern traffic flow for this POD. By default, when a NetworkPolicy is attached to any POD, it is deny-by-default in nature. So, we explicitly need to ALLOW the traffic(incomg/outgoing both). \
So, here POD A is allowed to have only incoming traffic from POD B.\
Kind of Stateless in nature.

{% code title="" %}
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: 
  namespace:
  
spec:
  podSelector:
    matchLabel: 
      app: A
  ingress:              #other option is egress.
  - from:
    - podSelector:
        matchlabel:
          app: B
          
          
          
###################################
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  ingress: []
  podSelector:
    matchLabels:
      run: nginx
      
      
######################################
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress
spec:
  ingress:
  - {}
  podSelector:
    matchLabels:
      run: nginx
```
{% endcode %}

{% embed url="https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html" %}

{% embed url="https://editor.networkpolicy.io/" %}



#### Advanced: IPv6

Why Use:\
• No issue of IPs exhaustion like in IPv4(when too many PODS). IPv6 address space is too big.\
• Security Compliance Requirements<br>

Why Not Use:\
• Complicated\
• Still, some devices do not support IPV6

PODS and Services will only have IPv6 (IPv6 is **single-stack,** i.e only/all public)\
Node will have IPv4 and IPv6 both.(IPv4 is **duslStack** i.e Private and Public both)

This needs to be decided when creating the EKS cluster: enable or not. Once created, it cannot be altered.\
\
**Traffic Flow**

**•** All POD-to-POD communication happens via using IPv6\
**• PODS** in private subnets use **egress-only-internet-gateway** to communicate with the internet.

<div data-with-frame="true"><figure><img src=".gitbook/assets/image (48).png" alt="" width="324"><figcaption></figcaption></figure></div>

In IPv6, there is no requirement to NAT(private->public). IPv6 addresses are globally unique and natively routable, so pods do not use NAT or public/private IPv4 translation.\
Unlike in IPv4, where we require translating a private IPv4 address to public IPv4 address space using DNAT, in order to be able to communicate on to the internet, each IPv6 address is capable of communicating directly to the internet with its own IP address. There is no such concept of private and public space in IPv6.

But it also creates a security concern: in a workload you do not want to be accessible from the internet (like in the case of private subnet space), having IPv6 addresses allows the same IP to be routable to the **internet IPv6 endpoints.** The same IP can be used to access the workload from the internet, which we do not want.&#x20;

Although IPv6 has no private address space and everything is internet-routable, AWS allows us to create a private subnet space using the egress-only-internet-gateway concept.

\
In that case, AWS have **egress-only-internet-gateway**, which allows these IP address space to go to internet, but ingress i.e someone trying to initiate the connection directly to that POD using the IPv6 will be denied.\
**Outbound IPv6 from Private Subnets:** Adding `::/0` pointing to an <a href="https://www.google.com/goto?url=CAESigEBxCJF16S0X1ofgr97cyX6srqwuvzwNgDJ8FwZ_Ar-gK_LJqAXarJqsXF-eTclFSWCvjf9Q8vm1zYJt2MLvSxAqybTcdn8cfZWdi2YkVwP1ja7H2rhUi2tbDST5R8GfA3o4g9Q8DfVz21ikfRHRLeUujyaW95RsCgbR5TP3vUFDLJ32Jh6x5Z14Zo" target="_blank">egress-only internet gateway</a> in the private subnet route table lets pods initiate outbound IPv6 connections to the internet while blocking unsolicited inbound IPv6 connections.\
EIGW is stateful (return traffic for pod-initiated sessions is allowed). You cannot attach a security group directly to an EIGW. Use SG and NACL at Node/Pod lvl.

**IPv4 External Endpoints:** An **EIGW only handles IPv6**. If pods in IPv6 clusters need to reach IPv4-only endpoints outside the VPC, EKS uses an egress-only IPv4 mechanism (such as NAT64/DNS64 or EKS egress-only IPv4 support). Pods will use the worker node IPv4 to communicate with IPv4 external endpoints.

\
&#x20;                                                                               **IPv4 Internet addresses**

<figure><img src=".gitbook/assets/image (49).png" alt="" width="321"><figcaption></figcaption></figure>

{% embed url="https://aws.amazon.com/blogs/containers/amazon-eks-launches-ipv6-support/" %}

Resources:\
**AWS EKS Networking Best Practice**: [https://docs.aws.amazon.com/eks/latest/best-practices/networking.html](https://docs.aws.amazon.com/eks/latest/best-practices/networking.html)

AWS Blogs: \
[De-mystifying cluster networking for Amazon EKS worker nodes](https://aws.amazon.com/blogs/containers/de-mystifying-cluster-networking-for-amazon-eks-worker-nodes/)

[Exposing Kubernetes Applications, Part 1: Service and Ingress Resources](https://aws.amazon.com/blogs/containers/exposing-kubernetes-applications-part-1-service-and-ingress-resources/)

[Exposing Kubernetes Applications, Part 2: AWS Load Balancer Controller](https://aws.amazon.com/blogs/containers/exposing-kubernetes-applications-part-2-aws-load-balancer-controller/)

<br>

***

### AutoScaling & Cost Optimisation

**AutoScaling:** \
**Resilience:** Right capacity size for the workload \
**Cost-efficiency:** Elastically adjusting the right capacity size for the workload, so we don't pay unnecessarily for extra capacity.

**Types**:\
**Vertical Scaling**:      Replacing the current capacity size with a larger single capacity.\
**Horizontal Scaling**:  Adding the same capacity size in greater numbers.

**Two Dimensions of AutoScaling in K8s:**\
• **Kubernetes Workload Pod Layer (HPA/VPA/KEDA)**: Pods auto-scale based on the load requirements. Adjusts **either** pod **size** or **the number of pod replicas**.\
\
• **Data Plane Node Layer (ClusterAutoScaler/Karpenter)**: Host worker nodes auto-scale in order to host the growing pod demand. Watches for Pods stuck in `Pending` (because existing nodes are full) and adds or removes underlying EC2 virtual machines.

**Pod Scaler + Node Scaler:** Pair one Pod-level scaler with one Node-level scaler—for example, **HPA/KEDA + Karpenter**.

**The Chain Reaction:**

1. Traffic spikes (or queue depth rises), so **HPA/KEDA** requests 10 new Pods (or **VPA** makes existing Pods bigger).
2. kube-scheduler tries to find the space on existing EC2 node capacity and schedule pods.
3. Eventually, existing EC2 nodes **run out of CPU/RAM,** leaving new **Pods stuck in `Pending`**.
4. **Karpenter** (or **Cluster Autoscaler**) sees the `Pending` Pods and provisions new EC2 instances to run them.

VPA vs. HPA vs. KEDA vs. Cluster Autoscaler vs. Karpenter

<table><thead><tr><th width="151">Tool</th><th>Layer</th><th>Scaling Type</th><th>Trigger / Mechanism</th><th>Best For</th></tr></thead><tbody><tr><td><strong>VPA</strong></td><td>Pod</td><td><strong>Vertical</strong> (bigger/smaller Pods)</td><td>Historical CPU &#x26; memory usage</td><td>Stateful apps, databases, or jobs that can't easily run multiple replicas</td></tr><tr><td><strong>HPA</strong></td><td>Pod</td><td><strong>Horizontal</strong> (more/fewer Pods)</td><td>Real-time CPU, memory, or basic custom metrics</td><td>Stateless web APIs and microservices with steady traffic patterns</td></tr><tr><td><strong>KEDA</strong></td><td>Pod</td><td><strong>Horizontal</strong> (event-driven + scale-to-zero)</td><td>External event queues (SQS, Kafka, RabbitMQ, Prometheus, cron)</td><td>Queue workers, batch processors, and spiky workloads that should drop to 0 Pods when idle</td></tr><tr><td><strong>Cluster Autoscaler</strong></td><td>Node</td><td><strong>Infrastructure</strong> (EC2 Auto Scaling Groups)</td><td>Unschedulable (<code>Pending</code>) Pods / underutilized nodes</td><td>Traditional AWS EKS setups using pre-configured EC2 Auto Scaling Groups</td></tr><tr><td><strong>Karpenter</strong></td><td>Node</td><td><strong>Infrastructure</strong> (direct EC2 Fleet API)</td><td>Unschedulable (<code>Pending</code>) Pods (provisioned in seconds)</td><td>Modern AWS EKS clusters needing fast provisioning, Spot optimization, and automatic instance right-sizing</td></tr></tbody></table>

#### Pod AutoScaler

HPA: A controller that runs in the control plane, responsible for horizontally scaling the workload pods on worker nodes.\
Continuously checks the MetricsStore for various metrics, and when a set threshold is breached, it triggers Pod scaling by adjusting the deployment replica count to meet the metric target.

{% code title="HPA with Metricse" %}
```yaml
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name:
  namespace:
spec:
  minReplicas: 
  maxReplicas:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: abc
  metrics:
  -  type: Resource
     resource:
       name; cpu
       target:
         type: Utilization
         averageUtilization: 70

```
{% endcode %}



Metric Store:\
• **HPA with Metrics Server:** for only basic CPU- and memory-based scaling. Runs as a separate Pod on the cluster worker node in the kube-system namespace, very lightweight in terms of resource usage.\
Metric Server queries the worker node's kubelet in order to fetch the CPU/mem metric data for each Pod running on their nodes.\
It then presents that data as an **aggregate average** for an **entire deployment** via its Metrics API, which HPA queries regularly.

<figure><img src=".gitbook/assets/image (51).png" alt="" width="563"><figcaption></figcaption></figure>

\
• **Prometheus:** for advanced metric-based scaling.

<figure><img src=".gitbook/assets/image (52).png" alt="" width="563"><figcaption></figcaption></figure>

\
• **Kubernetes Event-Driven Autoscaling (KEDA):** for event-driven scaling with various AWS services.\
On AWS, it supports autoscaling from events and metrics in Amazon DynamoDB, Amazon Kinesis, Amazon Simple Queue Service (SQS), and Amazon CloudWatch, with support for many more, including MongoDB, RabbitMQ, and Apache Kafka. KEDA has its **own controller,** which you run in your cluster, and its own custom resource definition (CRD), which defines the scaling policy.

<figure><img src=".gitbook/assets/image (53).png" alt="" width="362"><figcaption></figcaption></figure>

KEDA behaves slightly differently from the previous metric store integrations, as **it actually creates the HPA resource on your behalf** and **configures itself as the metric store for HPA** to then query. It then starts polling SQS to check the message queue length and exposes this to HPA. HPA, like before, then manages the replica count in the deployment.

{% code title="" %}
```yaml
apiVersion: keda.sh/vlalphal 
kind: ScaledObject
metadata:
  name: aws-sqs-queue-scaledobject 
  namespace: prod
spec:
  scaleTargetRef:
    name: sqs-k8s-msg-workers 
    minReplicaCount: 1
    maxReplicaCount: 10
  triggers:
  - type: aws-sqs-queue
    authenticationRef:
      name: keda-aws-irsa 
      metadata:
        queueURL: https://sqs.eu-west-1.amazonaws.com/012345678910/my-sqs-queue-name
        queueLength: 2
        awsRegion: eu-west-1 
        identityOwner: operator
```
{% endcode %}



{% embed url="https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/" %}

[https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)

{% embed url="https://docs.aws.amazon.com/eks/latest/userguide/horizontal-pod-autoscaler.html" %}



#### Cluster Autoscaler

Cluster Autoscaler is the de facto approach in Kubernetes for scaling.

**Controller** that runs in our cluster for **managing the worker node capacity.** This controller needs to be provisioned externally first, in order for Cluster Autoscaler to be able to manage node scaling.&#x20;

An **EKS Managed Node Group** is a Kubernetes-aware wrapper that automatically creates and manages an **EC2 Auto Scaling Group (ASG)** under the hood. Cluster Autoscaler **only talks to the EC2 Auto Scaling Group API**.

In AWS, it uses **AWS EC2 Auto Scaling Groups** (using Tags) capabilities to manage the EKS Node Group. &#x20;



1. Pods marked as unschedulable (due to resource constraints)
2. **Trigger**: When using the cluster autoscaler, it keeps track of these **unschedulable** pods and reacts when it discovers the unscheduled pod. It then starts looking for **an eligible Node Group (Auto Scaling Group) that can fit the unschedulable pods**.
3. **Discovery**: CA has a list of Node Groups, i.e., EC2 Auto Scaling Groups, that it can work with. It uses specific tags to discover groups. _Any Group which has these tags attached to them means that **it is managed by and available for the Cluster Autoscaler for that specific EKS cluster**."_
   1. _**k8s.io/cluster-autoscaler/enabled: "true".**_ Tells the Cluster Autoscaler that it is allowed to scale this Auto Scaling Group (ASG).
   2. _**k8s.io/cluster-autoscaler/\<cluster-name>:  "owned".**_  Ensures the autoscaler only touches ASGs belonging to its own cluster.
4. Check the type and size of the first instance type in the launch template.
5. Runs a **simulation** to decide which Auto Scaling Group to use **based on your configured expander strategy (e.g., `random`, `most-pods`, `least-waste`, `price`, or `priority`)**.
6. Once decided, it will launch a node in a group.
7. Then, once the node is available, kube-scheduler will start scheduling the unscheduled pods to the nodes.&#x20;

<figure><img src=".gitbook/assets/image (54).png" alt="" width="563"><figcaption></figcaption></figure>

<mark style="color:red;">**IMPORTANT**</mark>:&#x20;

* During its scale-up simulation, CA builds a virtual "t**emplate node**" using **only the first instance type** listed in the ASG's Launch Template/Mixed Instances Policy.\
  Cluster Autoscaler creates a virtual "template node" in memory using the instance type/size from the ASG's Launch Template. It simulates placing the pending pods onto those template nodes to verify they will actually fit (accounting for taints, labels, and node selectors).

If in case, there are many instance types listed in a single Node group, CA only looks at the first to build iuts virtual tempkate node . Instance types within a single node group should have the same vCPU and memory specifications, as Cluster Autoscaler will only look at the first in the list to determine the specification of all instance types.

\
<mark style="color:red;">**BEST PRACTICE:**</mark>  \
Either use a **single instance type** per node group, or only group instance types with **identical vCPU and memory** (e.g., `m5.large`, `m5a.large`, `m5d.large` — all 2 vCPU / 8 GiB) so Spot/On-Demand fallback works safely without breaking CA's simulation

***



Scaling-in is even more fascinating: (Default Behaviour)

1. **Trigger:** HPA (or manual scaling) reduces pod replicas, due to he reduced load and therefore freeing up node resources&#x20;
2. **Utilization Check (`--scale-down-utilization-threshold`):** Every 10 seconds, CA checks if the sum of **requested** CPU and memory (not actual real-time usage!) is below **50%** (default `0.5`) of the node's allocatable capacity.
3. **Observation Window (`--scale-down-unneeded-time`):** If underutilized _and_ all pods on that node can fit onto other existing nodes, CA marks the node as "unneeded" and starts a **10-minute timer** (default `10m`).
4. **Cordon & Drain:** If the node remains unneeded for the full 10 minutes:
   * CA **cordons** the node (`NoSchedule` taint) so `kube-scheduler` doesn't place new pods on it.
   * CA **drains** (evicts) the pods; `kube-scheduler` reschedules them onto other nodes with spare capacity.
5. **Termination:** Once pods are safely evicted, CA calls the AWS ASG API to terminate the EC2 instance and decrement `DesiredCapacity`.
   * _Note on concurrency:_ By default, CA deletes **1 empty node at a time** (and up to 10 empty nodes concurrently if they already have zero non-system pods, controlled by `--max-empty-bulk-delete`).

**Caveat:**

Cluster Autoscaler **will refuse to scale down** a node (even if utilization is < 50%) if it has pods with:

* Restrictive **PodDisruptionBudgets (PDBs)** that prevent eviction.
* **Local storage** (`emptyDir` or `hostPath` volumes), unless annotated with `cluster-autoscaler.kubernetes.io/safe-to-evict: "true"`.



#### Over-Provisioning

Over-provisioning ensures there's always spare capacity available in your cluster for sudden workload increases.

Cluster Autoscaler is good enough to scale our Data Plane, so that it is the right size for our Pod Demand with very little wastage of resources.

But there could be scenarios where **demand spikes are sharp and require immediate scaling,** but the time taken to launch a new node and have a pod ready to receive the traffic could be high/long.\
\
This is where **Over-provisioning** comes in. \
This uses the concept of **pause pods,** which occupy the resource initially and then give the resource to higher-priority scheduled pods immediately.&#x20;

Over-provisioning works by **running dummy, low-priority "pause pods"** that reserve extra buffer capacity on your nodes, and **immediately evicting** (preempting) those dummy pods the moment real application pods need the spac&#x65;**.**&#x42;ecause the **compute capacity is already running as warm EC2 instances,** your real pods start in **seconds** instead of waiting 2–5 minutes for a new EC2 node to boot up.

<figure><img src=".gitbook/assets/image (55).png" alt=""><figcaption></figcaption></figure>

Step-by-Step: How Over-Provisioning Works

1. **Create a Low-Priority `PriorityClass`:**
   * You create a Kubernetes `PriorityClass` with a negative value (e.g., `value: -1` or `-10`), which is lower than the default priority (`0`) assigned to normal application pods.
2. **Deploy "Pause Pods" (The Buffer):**
   * You create a Deployment running lightweight container images (like `registry.k8s.io/pause`) using that low `PriorityClass`.
   * These pods do zero actual work (using near-zero real CPU/RAM), **but** you configure them with large resource `requests` (e.g., `2 vCPU, 4 GiB RAM`).
   * **Result:** Cluster Autoscaler sees those resource requests as "used capacity" and scales out extra nodes so these pause pods can be scheduled. You now have warm, ready-to-use buffer capacity sitting in your cluster.
3. **Traffic Spikes & Real Pods Arrive:**
   * HPA scales up your real application pods (which have the default priority of `0`).
   * If existing nodes have no free space left, `kube-scheduler` sees that the **pause pods** have a lower priority (`-1 < 0`).
4. **Preemption (Instant Handover):**
   * `kube-scheduler` immediately **evicts (preempts)** the pause pods to free up the space.
   * Your real application pods instantly schedule onto that freed-up node capacity and start serving traffic right away.
5. **Cluster Autoscaler Replenishes the Buffer:**
   * Now the evicted pause pods are in a `Pending` (`Unschedulable`) state.
   * Cluster Autoscaler detects the unschedulable pause pods and spins up a new EC2 node in the background so your safety buffer is restored for the _next_ traffic spike.

{% code title="
#Low-Priority PriorityClass" %}
```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: overprovisioning
value: -1
globalDefault: false
description: "Low priority class used by pause pods to reserve buffer capacity for over-provisioning."


#Pause Pod Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: overprovisioning-pause-pods
  namespace: default
spec:
  # Number of buffer slots/nodes you want kept warm
  replicas: 2
  selector:
    matchLabels:
      run: overprovisioning
  template:
    metadata:
      labels:
        run: overprovisioning
    spec:
      # Links to the PriorityClass created above
      priorityClassName: overprovisioning
      # Ensures immediate termination (0s) upon eviction without graceful wait
      terminationGracePeriodSeconds: 0
      containers:
        - name: reserve-resources
          image: registry.k8s.io/pause:3.9
          resources:
            requests:
              # Set this slightly smaller than a single node's allocatable capacity
              # (leaving room for kube-system DaemonSets like aws-node & kube-proxy)
              cpu: "1500m"
              memory: "3Gi"
            limits:
              cpu: "1500m"
              memory: "3Gi"


```
{% endcode %}

Important Sizing Tip

* **Leave room for DaemonSets:** If your EC2 instance is `m5.large` (`2 vCPU / 8 GiB`), AWS and Kubernetes reserve **\~10–15%** for the OS, kubelet, `aws-node` (VPC CNI), and `kube-proxy`.
* Always set the pause pod's `requests` slightly below the node's **Allocatable** capacity (e.g., `1500m` CPU instead of `2000m`).



Some commmon Pitfalls:

1. ASG MaxSize Reached
2. Missing or Wrong ASG Tags
3. Pod Larger Than Node Template: The pod requests more CPU/RAM (after DaemonSet overhead) than the **first instance type** in the ASG's Launch Template.
4. Taint / Label / AZ Mismatch: The pod has a `nodeSelector`, `affinity`, or PersistentVolume (`ebs` in `us-east-1a`), and no ASG matches both the taint/label _and_ that specific Availability Zone. Ensure your ASG spans the same AZ as your EBS volume,
5. AWS IAM or Quota Limits: `AccessDenied:`CA's IAM role (IRSA / Pod Identity) lacks `autoscaling:SetDesiredCapacity`, or your AWS account hit its EC2 vCPU limit.

Even when a node's utilization drops below 50% for over 10 minutes, CA **refuses to drain and terminate** the node if any of the following exist:

1. Restrictive PodDisruptionBudget or Non-DaemonSet `kube-system` Pods (PDB)???
2. ASG `MinSize` Reached
3. Nowhere Else for Pods to Go:  Other nodes don't have enough spare CPU/RAM or matching labels/taints to accept the evicted pods.
4. Pods with Local Storage:  Pods using **emptyDir** or **hostPath** volumes would lose local data if evicted.

{% code title="" %}
```bash
#CA continuously writes its exact health, node group state, and scale-up/down decisions 
#into a ConfigMap:
kubectl -n kube-system get configmap cluster-autoscaler-status -o yaml

#Check Events on the Stuck Pending Pod
kubectl describe pod <pending-pod-name> -n <namespace>

#Check Cluster Autoscaler Controller Logs
kubectl -n kube-system logs -l app=cluster-autoscaler --tail=100

```
{% endcode %}



#### Karpenter

Karpenter eliminates the need for EC2 Auto Scaling Groups (ASGs) and usually removes the need for pause-pod over-provisioning altogether by provisioning right-sized EC2 instances directly via the EC2 Fleet API in under a minute.

Karpenter **bypasses** EC2 Auto Scaling Groups (ASGs) by t**alking directly to the AWS EC2 Fleet API** (`ec2:CreateFleet`) to launch standalone EC2 instances on the fly, using **Kubernetes Custom Resource Definitions** (`NodePool` and `EC2NodeClass`) instead of pre-built AWS node groups.

<figure><img src=".gitbook/assets/image (56).png" alt=""><figcaption></figcaption></figure>

Controller which run in cluster, responsible for launching the data-plane/worker-node capacity. Rather than working with auto scaling groups, it **directly chooses and provisions** EC2 instances based on the individual pod requirements.

When kube-scheduler fails to schedule the pods due to resource contraint on existing nodes the Pod request is marked as "**unschedulable".**&#x20;

CA will get triggered and will launch EC2 instance based on the Pods requirement in the list, but it does it through pre-defined ASGs and Templates for Node selection.

Now, it could be very complex, as there could be so many combination and permutations for picking the right EC2 instance type depending on the requirement. Take in, for eg:\
In addition to memory and CPU,  unschedulable PODS requires:\
• node to be in some specific AZ( like only AZ-2). like for High Availabilty.\
• node to not be in some specific AZ(except AZ3).\
• node to be on-demand or spot **(Reduces cost significantly**: Spot instances can provide up to 90% cost savings compared to On-Demand instances)\
• EBS volume which is in AZ-3, as EBS is zonal, pod lauching with that EBS needs to be in the same zone only.\
• node with a GPU\
• node with ARM architecture of CPU as to be launched pod requires that.\
• and so many more possibilities  ....<br>

<figure><img src=".gitbook/assets/image (57).png" alt="" width="563"><figcaption><p>Auto Scaling Group Sprawl</p></figcaption></figure>

So there could be so many types of Node Selection depending on the Pod requirement , which means we need to manage a pre-configure ASG and Templates for each type of requirement. \
When we multiply **AZs × CPU Architectures × Spot/On-Demand × GPU/Instance sizes**, managing pre-built ASGs becomes a rigid, manual nightmare.\
\
• This is not dynamic, requires a lot of pre-planning and needs to be created upfront.\
• Also, CA ends up querying  **DescribeAutoScalingGroup API** a lot of times, so as to get/discover about each of these. And if on large scale, the can add a lot of latency and API calls.\
• **No `DesiredCapacity` counter lag:** ASGs work asynchronously—you increment a number, wait for the ASG control loop to notice, and wait for it to launch an instance.\
• **True Spot Diversification:** ASGs struggle when Spot capacity dries up for one instance size. Karpenter can seamlessly fall back across dozens of instance types and sizes in a single `CreateFleet` request.

Here comes Karpenter:

**Cluster Autoscaler** forces you to _pre-gues&#x73;_&#x79;our infrastructure shapes via static ASGs; **Karpenter** lets your _pods dictate_ the exact EC2 infrastructure dynamically in real time.

It does not rely on a **pre-fixed set of Auto Scaling Groups** (ASGs); instead, it dynamically chooses and provisions individual EC2 instances based on actual Pod requirements (bounded only by the rules in your `NodePool` and `EC2NodeClass` CRDs).

Scale-Out Workflow

1. **Trigger:** Karpenter gets triggered as soon as `kube-scheduler` marks pods as `Unschedulable`.
2. **Instance Discovery:** It queries the AWS **`ec2:DescribeInstanceTypes`** (and `DescribeInstanceTypeOfferings` / pricing) APIs to discover all available instance types in the region along with their specs, features, and current Spot/On-Demand pricing.
3. **Dynamic Filtering & Bin-Packing:** It evaluates the pending pod specifications—looking at resource `requests` (CPU, memory, GPU), Availability Zone constraints (including EBS volume zones), CPU architecture (`amd64`/`arm64`), taints/tolerations, and purchase options (`spot` vs. `on-demand`)—to compute a list of valid, cost-optimized instance types.
4. **Batching & Provisioning (`CreateFleet`):**
   * Karpenter batches multiple unschedulable pods together rather than reacting one pod at a time.
   * It sends the computed list of eligible instance types to the AWS **`ec2:CreateFleet`** API using a **`lowest-price`** allocation strategy.
   * `CreateFleet` launches the optimal EC2 node(s) in parallel, and Karpenter immediately binds the pending pods to them.

***

&#x20;

<figure><img src=".gitbook/assets/image (58).png" alt="" width="563"><figcaption></figcaption></figure>



#### Karpenter Scale-In: Consolidation

Once HPA (or manual scaling) reduces pod replicas due to lower load, requested resources on the nodes are freed up. Karpenter periodically evaluates the cluster's current node utilization and pricing to find a cheaper configuration using **two consolidation strategies**:

1. **Deletion (Empty or Drain-and-Move):**
   * _Question:_ Can I remove a node completely by moving its remaining pods onto other existing nodes that already have spare capacity?
   * _Action:_ Karpenter cordons and drains the underutilized node, lets `kube-scheduler` move the pods to existing nodes, and terminates the freed-up EC2 instance.
2.  **Replacement (Right-Sizing):**

    * _Question:_ Can I replace an expensive/oversized node (or multiple partially empty nodes) with a **smaller, cheaper instance type** that still fits the current pod requirements?
    * _Action:_ Karpenter launches the smaller, right-sized node first, safely drains the pods from the larger node onto the new node, and then terminates the expensive node.



<mark style="color:red;">**IMPORTANT**</mark>**: Zero-Downtime Replacement:** When replacing a big node with a smaller one, Karpenter always provisions the new replacement node **first** before draining the old node, ensuring pods always have somewhere to land. <a href="amazon-eks-knowledge-badge.md#how-karpenter-consolidation-whenemptyorunderutilized-safely-replaces-big-nodes-with-smaller-ones-wit" target="_blank">MORE ON IT BELOW.</a><br>

<figure><img src=".gitbook/assets/image (59).png" alt="" width="563"><figcaption></figcaption></figure>

_(Note: During both actions, Karpenter **respects**_ _`PodDisruptionBudgets` (PDBs), `do-not-disrupt` annotations, and consolidation timers like `consolidateAfter` to prevent downtime.)_

#### &#x20;Kubernetes CRD

\
A Kubernetes Custom Resource Definition (CRD) lets you **extend Kubernetes** with your own **custom** **object types (`kind:`**), so you can manage external tools or AWS infrastructure using standard `kubectl apply` YAML files.

Out of the box, Kubernetes only knows built-in objects like **`Pod`**, **`Deployment`**, and **`Service`**. When you install **Karpenter** into your cluster, it registers two new CRDs (**`NodePool`** and **`EC2NodeClass`**) so you can define your EC2 node rules directly inside Kubernetes YAML instead of clicking around in the AWS EC2 console.

{% code title="" %}
```yaml
#EC2NodeClass: This replaces your AWS Launch Template. It defines how the EC2 instances should be built (OS, IAM role, subnets, security groups, and disk size).
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  # 1. Operating System / AMI Family (AL2023 or Bottlerocket)
  amiFamily: AL2023
  amiSelectorTerms:
    - alias: al2023@latest

  # 2. IAM Role attached to the worker nodes so they can join EKS
  role: "KarpenterNodeRole-my-eks-cluster"

  # 3. Auto-discover Subnets & Security Groups via AWS Tags
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: "my-eks-cluster"

  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: "my-eks-cluster"

  # 4. Root EBS Volume Configuration
  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs:
        volumeSize: 50Gi
        volumeType: gp3
        encrypted: true
        
#Karpenter relies strictly on tag-based discovery (subnetSelectorTerms and securityGroupSelectorTerms) 
#in the EC2NodeClass to discover AWS networking primitives.

```
{% endcode %}

{% code title="" %}
```yaml
#NodePool: This replaces your EC2 Auto Scaling Group rules. It defines what instances Karpenter is allowed to launch, total cluster limits, and when to consolidate/terminate nodes.

apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general-purpose
spec:
  template:
    spec:
      # Links this NodePool to the EC2NodeClass defined above
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default

      # Flexible instance rules (Karpenter picks the cheapest fit!)
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"] # Prefers Spot, falls back to On-Demand
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"] # Compute, General, or Memory optimized
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["5"] # Only newer generations (e.g., m6i, c6i, m7i)

      # Automatically expire & replace nodes after 7 days for fresh security patches
      expireAfter: 168h

  # Hard safety cap so Karpenter never overspends
  limits:
    cpu: "100"
    memory: 400Gi

  # Automatic Cost Optimization (Consolidation)
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m # Wait 1 minute after a node becomes underutilized before replacing/deleting

```
{% endcode %}

The 4 Mechanisms Karpenter Uses Instead of ASGs

| Role Normally Handled by an ASG                                                                                            | How Karpenter Replaces It                                                                                                                                                                                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Blueprint / Launch Template** (AMI, subnets, security groups, IAM instance profile)                                   | **`EC2NodeClass` (CRD):** A Kubernetes YAML resource where you specify your AMI family (e.g., Bottlerocket, AL2023), subnet selectors, security group selectors, and IAM role.                                                                                                                                 |
| **2. Scaling Constraints & Instance Types** (Min/Max size, instance types, Spot vs. On-Demand)                             | **`NodePool` (CRD):** A Kubernetes YAML resource where you define flexible rules (e.g., _"Use any `c`, `m`, or `r` instance from generation 5+, Spot or On-Demand, up to 100 total vCPUs"_).                                                                                                                   |
| **3. Provisioning Instances** (Launching VMs)                                                                              | **Direct `ec2:CreateFleet` API Calls:** When pods go `Pending`, Karpenter calculates the exact CPU/RAM needed, picks the optimal instance type in real time, and calls `ec2:CreateFleet` with `type: instant` to spin up a standalone EC2 instance immediately.                                                |
| **4.&#x20;**<mark style="color:red;">**Node Lifecycle & Termination**</mark> (Health checks, scale-in, Spot interruptions) | **Kubernetes Finalizers & SQS:** Karpenter attaches a Kubernetes finalizer (`karpenter.sh/termination`) to every node it creates. When a node is empty, consolidated, or receives a Spot interruption warning via AWS SQS/EventBridge, Karpenter cordons, drains, and calls `ec2:TerminateInstances` directly. |

What Happens to Your Existing EKS Node Groups?\
When you adopt Karpenter on EKS, you still keep **one small static EKS Managed Node Group (or Fargate)** solely to run critical cluster add-ons—including **the Karpenter controller pods themselves**, CoreDNS, and EBS CSI controllers—so Karpenter never tries to terminate the node it is currently running on!



_Voluntary disruptions vs Involuntary disruptions(like 2 min spot interuption:_

Spot Instance Interruption Handling (EventBridge + SQS)\
When AWS needs Spot capacity back, it gives a **2-minute warning** before reclaiming the EC2 instance. Unlike Cluster Autoscaler (which requires a separate tool called _AWS Node Termination Handler_), **Karpenter handles Spot interruptions natively** without extra DaemonSets.

1. **AWS EventBridge Rules:** Capture real-time EC2 events for your account—specifically:
   * `EC2 Spot Instance Interruption Warning` (2-minute notice)
   * `EC2 Instance Rebalance Recommendation` (early signal that Spot interruption risk is high)
   * `EC2 Instance State-change Notification` (`stopping` / `terminated`)
   * `AWS Health Scheduled Change` (planned hardware maintenance)
2. **Amazon SQS Queue:** EventBridge forwards these JSON events into a dedicated SQS queue that Karpenter continuously polls.
3. Immediate Karpenter Reaction:
   * **Cordon & Drain:** Karpenter immediately taints/cordons the doomed Spot node so no new pods land on it, and starts gracefully evicting running pods.
   * **Proactive Replacement:** Simultaneously, Karpenter sees those pods need a new home and **immediately calls `CreateFleet` to launch a replacement node** (another Spot instance from a different pool, or an On-Demand fallback) _before_ the 2-minute timer expires.
   * **Clean Deletion:** Once the node terminates, Karpenter deletes the message from SQS and cleans up the Kubernetes `Node` object.



Karpenter Disruption Controls (Preventing Unwanted Downtime)Because Karpenter actively consolidates, replaces, and expires nodes to save money and keep AMIs fresh, it gives you **four safety guardrails** so critical workloads aren't disrupted at the wrong time:<br>

| Control Mechanism                     | Where It Lives                        | How It Protects Your Workloads                                                                                                                                                                                 |
| ------------------------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. `do-not-disrupt` Annotation**    | On a **Pod** (`metadata.annotations`) | Setting `karpenter.sh/do-not-disrupt: "true"` forbids Karpenter from voluntarily draining or consolidating the node hosting that pod (ideal for long-running batch jobs, ML training, or stateful singletons). |
| **2. `PodDisruptionBudgets` (PDBs)**  | Standard Kubernetes **PDB** object    | Karpenter strictly honors `minAvailable` and `maxUnavailable`. If draining a node would violate a PDB, Karpenter pauses consolidation/expiration until it is safe.                                             |
| **3. Disruption Budgets (`budgets`)** | Inside the **`NodePool`** spec        | Limits the blast radius by capping how many nodes Karpenter can disrupt at once (e.g., `nodes: "10%"` or `nodes: "2"`), and lets you block disruptions during peak business hours using cron schedules.        |
| **4. `expireAfter` (TTL)**            | Inside the **`NodePool`** spec        | Forces nodes to automatically expire and be replaced after a set duration (e.g., `expireAfter: 168h` = 7 days) so nodes never grow stale and always pick up the latest security-patched AMIs.                  |

<mark style="color:$danger;">**Note**</mark>: Voluntary disruptions like Consolidation and `expireAfter` respect all four controls above. Involuntary disruptions—like a 2-minute AWS Spot Interruption warning—ignore `do-not-disrupt` and `budgets` because AWS is reclaiming the hardware regardless.

{% code title="#NodePool Disruption Budget Example
" %}
```yaml
spec:
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
    budgets:
      # Never disrupt more than 10% of nodes in this pool at the same time
      - nodes: "10%"
      # Block all voluntary disruptions during peak weekday traffic (9 AM - 5 PM UTC)
      - nodes: "0"
        schedule: "0 9 * * mon-fri"
        duration: 8h

```
{% endcode %}



##### How Karpenter Consolidation (WhenEmptyOrUnderutilized) safely replaces big nodes with smaller ones without dropping traffic?

**Karpenter safely replaces big nodes with smaller ones using a "Provision-First, Drain-Second" sequence combined with Kubernetes PodDisruptionBudgets (PDBs) and graceful termination hooks.**&#x42;ecause it spins up the smaller replacement node _before_ touching any running pods, your application keeps serving traffic continuously throughout the switch.

Step-by-Step: How Node Replacement Works Without DowntimeSuppose you have an oversized **`m6i.2xlarge` (8 vCPU)** running only **2 pods** that together need **1.5 vCPU**.

1.  **Simulation & Cost Check (`WhenEmptyOrUnderutilized`):**

    * Karpenter runs a continuous background simulation against live AWS pricing.
    * It sees that the 2 pods on the `m6i.2xlarge` cannot fit onto existing nodes, _but_ they can fit onto a much cheaper **`m6i.large` (2 vCPU)**.
    * It **waits for your configured `consolidateAfter` cooldown timer** (e.g., `1m`) to make sure the low traffic isn't just a 5-second blip.\
      If `terminationGracePeriodSeconds` exceeds the 2-minute (120s) Spot window and pods do not gracefully exit on SIGTERM or via a `preStop` hook, the hypervisor/instance terminates the node while connections are still active.


2.  **Pre-Flight Safety Checks:**

    * Before taking action, Karpenter checks if any pod on the big node has `karpenter.sh/do-not-disrupt: "true"` or if evicting the pods would violate a **`PodDisruptionBudget` (PDB)** or a `NodePool` disruption budget. If blocked, it aborts safely.


3. **Launch Replacement Node First (Zero Capacity Gap):**
   * Karpenter **does not** drain the big node yet.
   * First, it calls `ec2:CreateFleet` to launch the new, smaller **`m6i.large`** node and waits until the new node is `Ready` in Kubernetes (with CNI networking and kube-proxy initialized).
4.  **Cordon the Big Node (`NoSchedule`):**

    * Once the smaller node is `Ready`, Karpenter marks the big `m6i.2xlarge` node as `SchedulingDisabled` (`NoSchedule` taint) so no _new_ pods get placed on it.


5.  **Graceful Pod Eviction & Traffic Shift:**

    * Karpenter triggers the Kubernetes **Eviction API** for the pods on the big node.
    * `kube-scheduler` immediately schedules replacement pods onto the newly ready **`m6i.large`** node.
    * Meanwhile, on the old node, Kubernetes removes the pods from Service endpoints (stopping new traffic from hitting them), runs any `preStop` hooks, and waits up to `terminationGracePeriodSeconds` (default 30s) for in-flight HTTP requests to finish before stopping the containers.


6.  **Terminate the Oversized Node:**

    * Only after every non-DaemonSet pod has cleanly exited and moved to the smaller node does Karpenter call `ec2:TerminateInstances` on the old `m6i.2xlarge`.



<mark style="color:red;">**IMPORTANT: What You Need Configured for True Zero-Downtime**</mark>

Karpenter handles the node lifecycle safely, provided your application manifests follow standard Kubernetes high-availability practices:

* **`replicas >= 2` + `PodDisruptionBudget` (PDB):** If you only run 1 replica of a pod, evicting it will cause a brief gap while the replacement pod starts. With 2+ replicas and `minAvailable: 1`, Karpenter evicts one pod at a time so at least one replica is always serving traffic.
* **`readinessProbe`:** Ensures traffic is only routed to the newly scheduled pod on the smaller node once the app inside is actually ready to accept requests.

Q: You configure Karpenter with `consolidationPolicy: WhenUnderutilized` on a `NodePool`. An engineer points out a worker node running at 12% CPU and 18% memory that has not been replaced or consolidated for hours, despite cheaper/better-packed alternatives existing. Which factor would legitimately prevent Karpenter from consolidating this node?\
A: One or more pods on the node have a PodDisruptionBudget (PDB) preventing voluntary eviction, or the node hosts pods without a replica/controller (like unmanaged pods) that Karpenter refuses to disrupt.Karpenter respects PDBs and refuses to disrupt nodes if moving or terminating pods would violate PDB rules or destroy un-replicated pods.



***

### GitOps for EKS

**Version control:** A system for tracking changes to your code and infra configurations over time, enabling collaboration and maintaining history. It helps us to rollback(go back) to the previous code in time. Everything as Code<br>

Git: de-facto tool for version control. OpenSource and Distributed in nature.

* **Distributed Architecture:** Unlike centralized version control systems (like SVN), every developer has a full copy of the project history on their local machine. This allows for offline work, faster performance, and enhanced redundancy.

Works as single source of truth.

**Continuous Operating Model:** This paradigm leverages automated workflows to maintain system consistency by treating infrastructure and application configurations as code.&#x20;

By integrating Git-based version control, Git becomes the single source of truth for system desired state, this model **ensures** that the **desired state defined in the repository is continuously reconciled with the actual environment,** thereby reducing manual intervention, eliminating configuration drift, and providing a reliable, auditable trail of all changes.

Git is the foundation of **Continuous Integration (CI)**, where developers push code changes—encompassing both application source code and infrastructure-as-code configurations—to a shared repository. This process acts as the automated gateway for software delivery, ensuring that every integration is verified through testing and validation before deployment. CI system automatically builds, test and checks quality of your code for every new push to Git.

* **Automated Triggers:** Commits or pull requests to specific branches trigger automated pipelines that build, test, and package the application.
* **Infrastructure Consistency:** By storing infrastructure definitions (such as Terraform, Helm charts, or Kubernetes manifests) in the same version control system, teams ensure that the environment setup evolves in lockstep with the application code.
* **Rapid Feedback Loops:** CI pipelines provide immediate feedback to developers, catching configuration drifts or syntax errors before they ever reach the production cluster.
* **Single Source of Truth:** By requiring all changes to originate from a Git commit, the repository serves as the authoritative record of what _should_ be running.

<a href="https://aws.amazon.com/codebuild/" target="_blank">AWS CodeBuild</a> **(Continuous Integration / CI).** Compiles source code, runs automated tests, and packages software artifacts (like Docker images or `.zip` files). It is similar to Jenkins or GitHub Actions runners.

**Continuous Deployment/Delivery (CD):** Once the code passes the automated verification stages in the CI pipeline, the CD process takes over to finalize the delivery. This phase ensures that the latest validated version of the application or infrastructure configuration is automatically deployed to the target environment, such as a Kubernetes cluster.  Ensures that the production environment consistently reflects the desired state defined in the repository.

* **Seamless Rollbacks:** Because every deployment is tied to a specific commit hash in Git, reverting to a known stable state is as simple as triggering a redeployment of a previous version.

<a href="https://aws.amazon.com/codepipeline/" target="_blank">AWS CodePipeline</a> **(Continuous Delivery / CD).** Orchestrates your release workflow step-by-step across stages—such as pulling code from Git, running CodeBuild, waiting for manual approval, and pushing the release to servers via CodeDeploy. ie.  The conveyor belt connecting: \
&#x20;   **CodePipeline = CodeCommit/Git + CodeBuild + CodeDeploy**

<a href="https://github.com/actions" target="_blank">GitHub Actions</a> is a **CI/CD** automation platform built directly into GitHub that runs **workflows** in **response** to r**epository events** (like a push, pull request, or schedule)—making it the direct GitHub equivalent of **AWS CodePipeline + CodeBuild**.

What GitHub Actions Does:

* **Event-driven automation:** When you push code, open a pull request, or merge a branch, GitHub Actions spins up a temporary runner (VM) and executes YAML-defined steps (`build`, `test`, `terraform apply`, `deploy`).
* **Push-based CI/CD:** Like AWS CodePipeline, it pushes changes out to AWS or Kubernetes when triggered, and then shuts down once the workflow finishes.



**Traditional CI/CD vs GitOps:**\
The biggest difference comes down to **push vs. pull** and **continuous reconciliation.**

Traditional CI/C&#x44;**: (Trigger based)**\
**• Push-based.** A commit triggers a pipeline that runs commands to push changes out to your environment. **Event-driven Push:** A Git commit triggers the pipeline to push updates outward into AWS.\
• **Drift Detection:** **No continuous reconciliation.** Once the pipeline finishes, it stops watching. If someone manually changes a setting in AWS, the pipeline won't fix it. Once the pipeline finishes, nothing watches the live servers. If someone logs into AWS and manually deletes a server or changes a config, **nothing fixes it** until the next commit.

<figure><img src=".gitbook/assets/image.png" alt=""><figcaption><p>Trigger based</p></figcaption></figure>

[**GitOps**](https://www.gitops.tech/)**:**

<figure><img src=".gitbook/assets/image (2).png" alt=""><figcaption><p>No Trigger; Continuous Recon</p></figcaption></figure>

\
**• Pull-based.** An agent inside your environment watches Git and pulls changes when the repo updates  —even when nobody commits to Git.\
• **Continuous.** The GitOps tool constantly compares the live system to Git and automatically reverts unauthorized manual changes. In case of manual change, The GitOps agent detects that live state ≠ Git state and **automatically reverts** the manual change.\
Pick **GitOps** specifically for Kubernetes/(EKS) environments where continuous self-healing and multi-cluster consistency matter.



_<mark style="color:red;">**Note**</mark>:_ In modern DevOps, **C**_**odeBuild +CodePipeline**/_**GitHub Actions** and **GitOps** are partner&#x73;**, not competitors**: _They often work together—_

1. **GitHub Actions handles CI:** When you push code, GitHub Actions runs tests, builds a Docker image, pushes it to ECR/DockerHub, and updates the image version tag in your Git config repo.
2. **GitOps (Argo CD / Flux) handles CD:** Sees that Git updated, pulls the new image into your EKS cluster, and guards against manual drift 24/7.

When teams adopt GitOps, they split the "CD" responsibility in half to avoid giving an external pipeline admin access to their live infrastructure:

1. **The CI / Artifact Pipeline (CodePipeline + CodeBuild):**
   * CodePipeline orchestrates the **CI workflow** (pull code -> run tests in CodeBuild -> push Docker image to ECR).
   * Instead of deploying to the live cluster, its final step is simply **committing the new image tag** (e.g., changing `app:v1` to `app:v2`) into a separate Git configuration repository.
2.  **The GitOps CD Sync (Argo CD / Flux):**

    * The GitOps controller running _inside_ the cluster notices that the Git config repo changed to `app:v2` and **pulls** that update into the live environment.



##### Industry Standard Practise:

1\. **Standard Terraform + CI/CD (No Auto-Revert)**\
Terraform itself is a one-shot CLI tool, not an always-on agent. If you run `terraform apply` via GitHub Actions, GitLab CI, or AWS CodePipeline whenever a PR merges:

* **What happens if someone edits your Security Group in the** AWS Consol&#x65;**:** Nothing happens immediately. Your manual rule stays active in AWS until the next time someone triggers a Terraform run (or you set up a scheduled cron job to run `terraform plan` and alert you).

2\. **True Infrastructure GitOps (Auto-Reverts Your Infra)**\
To get 24/7 self-healing where a rogue Security Group rule is automatically wiped out and restored to what Git says, you pair your infrastructure code with a **continuous reconciliation controller**:

* <a href="https://flux-iac.github.io/tofu-controller/getting_started/" target="_blank">Flux Tofu Controller</a>**:** Runs inside a Kubernetes cluster, watches your Terraform/OpenTofu Git repo on a schedule (e.g., every 5 minutes), and automatically runs `terraform apply` whenever it detects drift in AWS.
* <mark style="color:$danger;">**LATEST**</mark>: Crossplane **or** <a href="https://aws-controllers-k8s.github.io/docs/" target="_blank">AWS Controllers for Kubernetes</a> **(ACK):** Instead of Terraform HCL, you define AWS resources (like Security Groups, RDS, S3) as Kubernetes YAML manifests. The controller continuously polls the AWS API and immediately overwrites any manual console changes.
* **Managed IaC Platforms (**&#x53;pacelif&#x74;**, Env0, HCP Terraform):** Commercial platforms that wrap around your existing Terraform repo and offer built-in scheduled drift detection and automatic remediation workflows



#### Top 10 Git Commands

1. **git init**: Initializes a new local Git repository in the current directory.
2. **git clone**: Creates a local copy of an existing remote repository.
3. **git status**: Displays the state of the working directory and the staging area.
4. **git add**: Adds file changes to the staging area to prepare them for a commit.
5. **git commit**: Records the staged changes as a new snapshot in the project history. A commit in Git creates a snapshot of your changes in the local repository, providing a checkpoint in your version history.
6. **git push**: Uploads local repository commits to a remote repository.
7. **git pull**: Fetches changes from a remote repository and merges them into the current branch.
8. **git branch**: Lists, creates, or deletes branches in the local repository.
9. **git checkout -b** : Switches between different branches or restores working tree files.
10. **git checkout main:**
11. **git merge**: Joins two or more development histories together by combining branches.
12. **git revert**



##### GitOps:

GitOps is the practice of using **Git as the single source of truth** for managing infrastructure and application deployments through code along side application code in same Git Repo. By maintaining infrastructure configurations alongside application code within a Git repository, teams can manage provisioning through standardized merge request workflows.

By adopting this approach, infrastructure and deployment configurations are made declarative, versioned, and auditable, allowing teams to automate the reconciliation of the actual system state with the desired state defined in the repository.

What "<mark style="color:red;">**Declarative**</mark>" Means:\
In infrastructure and software, **declarative** means you describe **what end state you want**, not the step-by-step commands to get there. A tool or controller reads that desired state and figures out what actions to take to reach it.&#x20;

* **Imperative:** You write exact step-by-step instructions or commands to execute in order (like CLI commands or scripts)

GitOps tools (like **Argo CD** or Flux) watch the repo and continuously compare the live system against the declared state, automatically fixing drift or applying updates.

<figure><img src=".gitbook/assets/image (5).png" alt=""><figcaption><p>GitOps in Principal</p></figcaption></figure>

Four **CORE** principles of GitOps:

* **Declarative Configuration**: Infrastructure and application configuration file&#x73;**(code)** are defined in a declarative format, **ensuring the desired state is explicitly documented**. State refers to the configuration files (code) you write to define _what_ you want your system to look like.
* **Versioned and Immutable States**: All configurations are stored in version control, providing an immutable history and a reliable audit trail for every change. Immutability means that any changes to the code result in a new version rather than modifying the previous one. This approach makes rolling back to a previous, known-working state simple and efficient.
* **Pull-Based Approach:** The system **continuously pulls updates** from the repository, ensuring that the live environment remains synchronized with the desired state defined in Git.
* **Continuous Reconciliation:** Automated **controllers** monitor the environment to detect configuration drift and automatically apply the necessary remediations to restore the system to its declared state.

GitOps WorkFlow:

<figure><img src=".gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>



<mark style="color:$danger;">**CONTEXT BUIDLING**</mark>: **Helper Applications in Kubernetes:**

In the context of Kubernetes and GitOps workflows, helper applications often refer to specialized tools, operators, and sidecars that extend the native capabilities of the cluster.&#x20;

**Common Types of Helper Applications:**

* **GitOps Operators:** Tools like **Argo CD** and **Flux** act as specialized controllers that reconcile the desired state defined in a Git repository with the actual state running inside the Kubernetes cluster.
* **Sidecar Containers:** These are secondary containers that run in the same Pod as your main application. Common examples include logging agents (e.g., **Fluentd**), service mesh proxies (e.g., **Istio Envoy**), or configuration reloaders that watch for changes in ConfigMaps and trigger application restarts.
* **Admission Controllers:** Specialized webhook services that intercept requests to the Kubernetes API server to validate, mutate, or enforce security policies on resources before they are persisted in etcd.
* **Monitoring and Logging Agents:** Applications such as **Prometheus** (for metrics collection) and **Grafana Loki** (for log aggregation) function as infrastructure helpers, providing the observability necessary to maintain system health.
* **Autoscalers:** Components like the **Cluster Autoscaler** or **Karpenter** monitor resource usage and automatically adjust the number of nodes or Pods (via HPA/VPA) to optimize performance and cost based on current demand.

These helper applications are essential for maintaining a declarative infrastructure, as they abstract away the operational complexity of managing microservices at scale.

##### GitOps Tools:

1.  GitOps Operators/Controllers:&#x20;

    1. Flux: Specifically for GitOps for Kubernetes, Open-source. It runs as. DaemonSet in K8 cluster and monitors th Git repo for changes and then perform auto-deployments. Decentralised: Typically installed per cluster. Simpler to operate.
    2. ArgoCD: Runs as a controller container in K8 cluster. This controller continuously monitors the state of cluster with the desired state defined in Git. Offers a GUI Dashboard and REST APIs. More controls config. Centralized & Monolithic controller Architecture: Hub-and-spoke model (one central Argo CD can manage many remote clusters)


2.  **Kustomize: Configuration Manager**

    Kustomize is a configuration management tool **built directly into `kubectl`** (therefore no extra binaries to install), that allows you to customize raw, template-free Kubernetes YAML files. It uses a base-and-overlay approach to manage application configurations across different environments (e.g., development, staging, and production) without the need for complex t**emplating engines like Helm.**

    * **No Templating Required:** It operates on pure YAML, meaning you do not need to manage complicated variable injections or placeholder logic like in HELM.
    * **Base and Overlay Pattern:** You define a "base" configuration that contains the common elements, then create "overlays" that apply environment-specific patches (such as different replicas, image tags, or environment variables) to that base.

Kustomize allows you to reuse or customize a base .yaml manifest file across all your environments (development, production, staging, etc.) and then overlay specifications for each. By decoupling the base configuration(manifest file) from the specific environment adjustments, Kustomize promotes the "Don't Repeat Yourself" (DRY) principle, making it easier to maintain **clean**, **scalable**, and audit-friendly infrastructure code.

**Native Integration:** Because it works with standard Kubernetes manifests, it is highly compatible with GitOps workflows and tools like Argo CD and Flux, which natively support Kustomize as a build mechanism.

Kustomize settings are defined in a kustomization.yaml file.



**GitOps Extension**: AWS Controllers for Kubernetes (ACK)\
The AWS Controllers for Kubernetes (ACK) allow you to manage AWS services directly using declarative GitOps configuration code rather than traditional infrastructure-as-code tools like Terraform. By utilizing Custom Resource Definitions (CRDs) , ACK manages the state of external AWS services directly from within the cluster, enabling a unified GitOps workflow for both your Kubernetes applications and their underlying AWS infrastructure. \
Instead of managing infrastructure separately with tools like Terraform or CloudFormation, you declare AWS resources as YAML manifests and manage them, keepings app and dependency definitions in one declarative Kubernetes workflow,

<figure><img src=".gitbook/assets/image (4).png" alt="" width="563"><figcaption></figcaption></figure>

**Cons:** Service coverage is limited to supported controllers rather than every AWS service, status/error reporting can feel uneven compared to native Kubernetes objects, and default drift resync intervals can be slow (up to 10 hours).&#x20;

[https://aws.amazon.com/blogs/containers/aws-controllers-for-kubernetes-ack/](https://aws.amazon.com/blogs/containers/aws-controllers-for-kubernetes-ack/)

{% embed url="https://aws-controllers-k8s.github.io/docs/" %}

**Crossplane** is a graduated Cloud Native Computing Foundation (CNCF) open-source control plane framework that lets you provision and manage cloud infrastructure and external services using Kubernetes APIs and YAML manifests.

{% embed url="https://docs.crossplane.io/latest/whats-crossplane/" %}



