# Kubernetes\_Too\_Many\_Pods\_Troubleshooting\_Summary

**Kubernetes Troubleshooting Summary**

_Root Cause Analysis: FailedScheduling (Too Many Pods) on AWS EKS / EC2 t2.micro_

| **Executive Summary:** Incoming pods remained stuck in a Pending state due to a 'Too many pods' scheduling error, even though zero user workloads were deployed. Investigation revealed that the worker node was running on an AWS t2.micro instance, which enforces a strict network-interface limit of 4 pods maximum. Essential kube-system pods (aws-node, kube-proxy, and 2 coredns replicas) consumed 100% of those 4 slots, leaving 0 slots available for application pods. |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

**1. The Initial Problem & Error Signature**

* **Symptom:** Newly created pods remained stuck in a Pending state and failed to schedule onto the single worker node.
* **Scheduler Event:** Kubernetes reported that the sole node had reached its maximum pod limit and no lower-priority pods existed to evict.

| Warning FailedScheduling 39m default-scheduler 0/1 nodes are available: 1 Too many pods.preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod. |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

**2. Step-by-Step Diagnostic Journey**

**Step A: Uncovering Hidden System Pods**

* **Initial Observation:** Running standard 'kubectl get pods' showed zero running pods, making the 'Too many pods' error appear contradictory.
* **Discovery:** Standard 'kubectl get pods' only inspects the 'default' namespace. Checking all namespaces revealed that core system components in 'kube-system' were actively running and occupying pod slots.

**Step B: Ruling Out a CNI Network Plugin Failure**

* **Hypothesis Tested:** Whether a broken Container Network Interface (CNI) plugin was blocking pod scheduling or setting node pod capacity to zero.
* **How CNI Failure Behaves:** If CNI fails to initialize, 'kube-proxy' still runs (because it uses hostNetwork: true and bypasses CNI), whereas 'coredns' gets stuck in Pending or ContainerCreating because it requires a CNI-assigned pod IP.
* **Verification Result:** Checking 'kubectl get pods -n kube-system' confirmed that 'aws-node', 'kube-proxy', and both 'coredns' replicas were healthy and Running—proving the CNI plugin was working properly.

**3. Root Cause Identified: AWS t2.micro Instance Limits**

* **Hardware & Network Bottleneck:** On AWS EKS (and AWS-hosted clusters using the AWS VPC CNI), the maximum pods per node is capped by the EC2 instance type's Elastic Network Interfaces (ENIs) and secondary IPv4 addresses per interface.
* **The 4-Pod Ceiling:** A t2.micro instance supports only 2 ENIs with 2 IP addresses each, resulting in a hard limit of 4 pods total.
* **100% Slot Saturation:** The 4 mandatory kube-system pods (1 aws-node + 1 kube-proxy + 2 coredns) consumed all 4 available slots, leaving 0 slots for user applications.

| **Instance Type** | **vCPU / Memory** | **Max Pods (Default)** | **Cluster Usability**                     |
| ----------------- | ----------------- | ---------------------- | ----------------------------------------- |
| **t2.micro**      | 1 vCPU / 1 GB     | 4 pods                 | Unusable (100% taken by kube-system)      |
| **t3.small**      | 2 vCPU / 2 GB     | 11 pods                | Tight (\~7 user pods; light testing only) |
| **t3.medium**     | 2 vCPU / 4 GB     | 17 pods                | Recommended minimum (\~13 user pods)      |

**4. Resolution & Operational Playbook**

**A. Permanent Capacity Fixes**

* **Upgrade Worker Node Instance Type (Recommended):** Migrate the worker node group from t2.micro to at least a t3.small (11 pods) or t3.medium (17 pods, 4 GB RAM) so system pods and user workloads can coexist.
* **IPv4 Prefix Delegation (Caveat):** Setting ENABLE\_PREFIX\_DELEGATION=true on the aws-node DaemonSet assigns /28 IP blocks to boost pod capacity on small instances, but this feature requires AWS Nitro-based instances (such as t3.micro or t3.small) and is not supported on t2.micro.

**B. Essential Diagnostic & Pod Removal Commands**

**Check Node Capacity & Hidden Pods:**

| <p># 1. Inspect node allocatable pod capacity</p><p>kubectl describe node | grep -A 6 "Allocatable:"</p><p></p><p># 2. List all pods across all namespaces (including kube-system)</p><p>kubectl get pods -A -o wide</p> |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |

**Permanently Remove Pods from a Node:**

| <p># 1. Permanently delete an application by removing its parent Deployment</p><p>kubectl delete deployment -n </p><p></p><p># 2. Permanently empty a node (block new scheduling + evict existing pods)</p><p>kubectl cordon; kubectl drain --ignore-daemonsets --delete-emptydir-data</p><p></p><p># 3. Force-remove pods stuck in a Terminating state</p><p>kubectl delete pod -n --grace-period=0 --force</p> |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
