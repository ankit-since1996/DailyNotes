---
description: Architecture
---

# AWS Aurora RDS

AWS Aurora RDS with read replicas uses a shared storage volume for all instances within a DB cluster. This architecture is designed to minimize replication lag between the writer (primary) instance and the reader (replica) instances in the same region. Aurora's Shared Storage and Replication:

* **Shared Data Volume:** Unlike traditional RDS read replicas that use asynchronous replication and maintain separate data volumes, Aurora instances in a cluster share a single, distributed storage volume.
* **Log-Based Replication:** Changes made to the primary instance are written to this shared storage. Reader instances then access the same data volume and apply changes by processing the transaction logs. This process is highly efficient and significantly reduces the typical replication lag seen in other database systems.

Replication Frequency and Lag:

* **Near Real-time:**&#x44;ue to the shared storage and log-based replication, updates are propagated to read replicas in near real-time, resulting in minimal replication lag.
* **Monitoring Lag:**&#x57;hile the lag is typically very low, you can monitor it using Amazon CloudWatch metrics like `AuroraReplicaLag` (for same-region replication) and `AuroraBinlogReplicaLag` (for cross-region replication).
* **Factors Affecting Lag:**&#x49;n rare cases, factors like heavy write workloads on the primary, network issues, or resource constraints on the reader instances could introduce a slight increase in replication lag.

the cluster endpoint always points to the current primary instance, and the reader endpoint will go to the read replicas and balance calls across them, and If I'm pummeling my primary instance (through the cluster endpoint), it won't redirect calls to the replicas but will instead take the beating until it falls over, in which case a new primary will be designated from the replica pool.





[https://aws.amazon.com/rds/features/read-replicas/](https://aws.amazon.com/rds/features/read-replicas/)

[https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Replication.html](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Replication.html)

AWS Best Practice: [https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.BestPractices.html](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.BestPractices.html)<br>
