# Multi-Container Pods & Zero-Downtime Pimcore on Kubernetes

**Quick Navigation**

* [1. Multi-Container Pod Design Patterns](multi-container-pods-and-zero-downtime-pimcore-on-kubernetes.md#sec1)
* [2. Legacy vs. Native Sidecars](multi-container-pods-and-zero-downtime-pimcore-on-kubernetes.md#sec2)
* [4. Zero-Downtime & EC2-to-EKS Storage](multi-container-pods-and-zero-downtime-pimcore-on-kubernetes.md#sec4)
* [5. Production Deployment Architectures](multi-container-pods-and-zero-downtime-pimcore-on-kubernetes.md#sec5)
* [6. Complete GitHub Actions CI/CD Workflow](multi-container-pods-and-zero-downtime-pimcore-on-kubernetes.md#sec6)
* [7. Lead DevOps Interview Cheat Sheet](multi-container-pods-and-zero-downtime-pimcore-on-kubernetes.md#sec7)

## 1. Multi-Container Pod Design Patterns <a href="#sec1" id="sec1"></a>

A Kubernetes Pod is the atomic unit of scheduling. Multiple containers inside a single Pod share the exact same **network namespace (`localhost`)**, **shared storage volumes (`emptyDir`, `PVC`)**, and a **unified node placement and lifecycle**.

| Pattern            | Lifecycle Type                                                               | Primary Mechanism                         | Core Role & Use Cases                                                                          |
| ------------------ | ---------------------------------------------------------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **Init Container** | Runs sequentially to completion (`exit 0`) _before_ runtime containers start | Shared volumes & network readiness checks | Pre-startup dependency gating, database schema migrations, initial secret fetching             |
| **Sidecar**        | Runs continuously alongside the main container                               | Shared volume (`emptyDir`) or `localhost` | Extends/enhances main app without code changes (log shipping, mTLS proxy, config sync)         |
| **Ambassador**     | Runs continuously alongside the main container                               | `localhost` outbound TCP/HTTP proxy       | Simplifies/secures outbound connections to external services (Cloud SQL Proxy, Redis sharding) |
| **Adapter**        | Runs continuously alongside the main container                               | Shared volume or `localhost` scraper      | Transforms proprietary app logs/metrics into standardized formats (Prometheus exporters)       |

**Industry Reality Check:** In modern production environments, **Sidecar Containers** and **Init Containers** cover nearly all real-world multi-container usage. \
Ambassador proxies (Envoy, Cloud SQL Auth Proxy) and Adapters (database exporters) are deployed using the **Sidecar** mechanism, while application-level Adapters have declined because modern apps emit native `/metrics` and structured JSON logs directly via OpenTelemetry or Prometheus SDKs.

## 2. Evolution of Sidecars: Legacy vs. Native Sidecars <a href="#sec2" id="sec2"></a>

Understanding the architectural shift from legacy multi-container Pods to **Native Sidecars** (Alpha in v1.28, Beta in v1.29, **GA/Stable in v1.33+**) is a core Lead DevOps system design topic.

### How It Used to Work (Legacy `spec.containers`)

Previously, engineers listed both the main application and helper containers inside `spec.containers`. Kubernetes treated them as equal peers, causing three critical production failure modes:

* **Startup Race Conditions:** All containers in `spec.containers` started simultaneously. If the main app booted in 1 second while Envoy or Cloud SQL Proxy took 3 seconds, initial outbound connections failed with `Connection Refused`, forcing fragile `sleep 5` workarounds.
* **Premature Shutdowns:** On Pod termination, `SIGTERM` was sent simultaneously. If the log shipper or network proxy exited faster than the main app, trailing logs and in-flight requests were dropped.
* **Hanging Batch Jobs:** A Kubernetes `Job` only completes when _all_ `spec.containers` exit. Forever-running sidecars caused batch Jobs to hang indefinitely unless teams built custom `/quitquitquit` HTTP endpoints or shared-volume kill switches.

### How It Works Now (Native Sidecars: `spec.initContainers` + `restartPolicy: Always`)

Defining a container inside `spec.initContainers` with `restartPolicy: Always` turns it into a **Native Sidecar**:

* **Guaranteed Startup Order:** Standard init containers run sequentially to completion first. Next, the native sidecar starts and must pass its `startupProbe` _before_ the main application container starts.
* **Independent Restarts:** If a native sidecar crashes at runtime, kubelet restarts only the sidecar without restarting the main application container.
* **Reverse-Order Shutdown:** On Pod deletion, Kubernetes terminates the main container first. Native sidecars terminate _after_ the main app exits (in reverse startup order), preventing dropped traffic or lost logs.
* **Clean Job Completion:** In a Kubernetes `Job`, once the main worker container exits, Kubernetes automatically terminates the native sidecar so the Job finishes cleanly.

## 4. Zero-Downtime Deployment Mechanics & EC2-to-EKS Storage Mapping <a href="#sec4" id="sec4"></a>

### Four Pillar Rules for Strict Zero-Downtime Rollouts

1. **`maxUnavailable: 0` & `maxSurge: 1`:** Forces Kubernetes to spin up the new Pod _first_ without terminating any existing live Pods.
2. **Init Container Gatekeeping:** While `initContainers` execute, the Pod status remains `Init:0/1` (`NotReady`), so the Kubernetes `Service` routes zero traffic to it.
3. **`readinessProbe`:** Even after the main container starts, Kubernetes withholds traffic until `/health` returns HTTP `200`. Only then are old Pods terminated.
4. **`lifecycle.preStop` (`sleep 10`) + `terminationGracePeriodSeconds: 45`:** Removing an old Pod's IP from `kube-proxy` and AWS ALB/NLB target groups happens _asynchronously_ in parallel with `SIGTERM`. Sleeping 10s inside `preStop` keeps the old Pod alive to drain late-arriving requests before Apache shuts down.

### Migrating Monolithic AWS EC2 Storage to Kubernetes (Pimcore Case Study)

Running `composer install`, `pimcore:deployment:classes-rebuild`, and `assets:install` inside a container's startup script previously caused 5-minute outages because default `maxUnavailable: 25%` killed the live Pod first while the new container spent 5 minutes building files without a readiness gate.

| Workload / Data                                                   | Legacy EC2 Setup                       | Kubernetes Equivalent                                 | Architectural Rationale                                                                                                                 |
| ----------------------------------------------------------------- | -------------------------------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Application Source Code** (`src/`, `vendor/`, `public/bundles`) | Attached **AWS EBS** (`ReadWriteOnce`) | **Baked into Immutable Docker Image**                 | EBS cannot attach to multiple nodes simultaneously, blocking horizontal scaling. Baked images boot in \~2s and allow instant rollbacks. |
| **PHP Sessions & Cache**                                          | Shared **AWS EFS**                     | **Amazon ElastiCache (Redis)**                        | EFS has high network IOPS latency for small session file locks. Redis makes Pods 100% stateless and fast.                               |
| **Shared Runtime Config** (`var/config/`, `var/classes/`)         | Shared **AWS EFS**                     | **AWS EFS PVC (`ReadWriteMany`)** via EFS CSI Driver  | Allows multiple Pods across Availability Zones to read/write shared config files concurrently using `subPath`.                          |
| **Media Assets** (Images, Videos, Docs)                           | **AWS EFS** or **S3**                  | **AWS S3 (via Flysystem + IRSA)** _(Best)_ or EFS PVC | S3 avoids EFS storage bottlenecks/costs, scales infinitely, and pairs directly with CloudFront CDN.                                     |

**Why Using the Same Image in Init & Main Containers Has Zero Duplication:** \
Kubelet pulls `pimcore-app:<git-sha>` **once** onto the worker node's local disk. Both the `initContainer` and `main` container mount the exact same read-only image layers via OverlayFS in milliseconds. Init containers must exit (`0`) rather than "resuming" because an init container runs a short-lived CLI process (PID 1), whereas the main container runs a long-lived web server (`apache2-foreground`, PID 1).

## 5. Production Deployment Architectures (Two Approaches) <a href="#sec5" id="sec5"></a>

### Step 0: Immutable CI `Dockerfile` (Used by Both Approaches)

Bakes GitHub source code, `composer install`, `assets:install`, and permissions once during CI build:

```docker
FROM php:8.3-apache

RUN apt-get update && apt-get install -y git unzip libicu-dev libzip-dev     && docker-php-ext-install intl pdo_mysql zip opcache

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
WORKDIR /var/www/html

# Cache Composer dependencies separately from source code changes
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts --no-interaction --optimize-autoloader

# Bake GitHub source code and compile static assets at build time
COPY . .
RUN php bin/console assets:install public     && rm -rf var/cache/*     && chown -R www-data:www-data /var/www/html     && chmod -R 755 /var/www/html
```

### Approach A: Non-Helm Plain Kubernetes Deployment (Using Init Container)

**Best when:** You deploy directly with `kubectl apply` without Helm hooks or external job orchestration, and want each Pod rollout to self-verify database schema state before serving traffic.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pimcore-efs-shared
  namespace: production
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: efs-sc
  resources:
    requests:
      storage: 50Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pimcore-web
  namespace: production
  labels:
    app: pimcore-web
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Launch new Pod while old Pods handle 100% traffic
      maxUnavailable: 0  # Zero-downtime guarantee
  selector:
    matchLabels:
      app: pimcore-web
  template:
    metadata:
      labels:
        app: pimcore-web
    spec:
      terminationGracePeriodSeconds: 45
      volumes:
        - name: efs-storage
          persistentVolumeClaim:
            claimName: pimcore-efs-shared

      # INIT CONTAINER: Runs schema rebuild using baked-in code while Pod stays NotReady
      initContainers:
        - name: pimcore-classes-rebuild
          image: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/pimcore-app:IMAGE_TAG
          envFrom:
            - secretRef:
                name: pimcore-app-secrets # Contains DATABASE_URL, REDIS_URL, S3_BUCKET
          volumeMounts:
            - name: efs-storage
              mountPath: /var/www/html/var/config
              subPath: config
            - name: efs-storage
              mountPath: /var/www/html/public/var/assets
              subPath: assets
          command:
            - sh
            - -c
            - |
              yes | php bin/console pimcore:deployment:classes-rebuild -c -d -v
              php bin/console cache:clear --no-warmup
              chown -R www-data:www-data /var/www/html/var/config /var/www/html/public/var/assets

      # MAIN CONTAINER: Boots immediately from cached image layers once init exits 0
      containers:
        - name: pimcore-apache
          image: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/pimcore-app:IMAGE_TAG
          ports:
            - name: http
              containerPort: 80
          envFrom:
            - secretRef:
                name: pimcore-app-secrets
          volumeMounts:
            - name: efs-storage
              mountPath: /var/www/html/var/config
              subPath: config
            - name: efs-storage
              mountPath: /var/www/html/public/var/assets
              subPath: assets
          readinessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 5
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 15
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 10"]
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "1000m"
              memory: "1Gi"
```

### Approach B: Large-Scale Enterprise Pattern (Decoupled Migration Job + Slim Deployment)

**Best when:** You run multiple replicas or Horizontal Pod Autoscaling (HPA). Running `pimcore:deployment:classes-rebuild` once via a Kubernetes `Job` (either via Helm `pre-upgrade` hook or CI/CD `kubectl wait`) prevents redundant database rebuilds across replicas and lets new Pods boot straight into Apache in **\~2 seconds**.

#### 1. Standalone Migration Job (`migration-job.yaml`)

```
apiVersion: batch/v1
kind: Job
metadata:
  name: pimcore-classes-rebuild-IMAGE_TAG
  namespace: production
  annotations:
    # Optional: Automatically enforced if deployed via Helm
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "1"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  backoffLimit: 1             # Fail fast on schema error and block rollout
  activeDeadlineSeconds: 600  # 10-minute safety timeout
  ttlSecondsAfterFinished: 86400
  template:
    spec:
      restartPolicy: Never
      volumes:
        - name: efs-storage
          persistentVolumeClaim:
            claimName: pimcore-efs-shared
      containers:
        - name: classes-rebuild
          image: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/pimcore-app:IMAGE_TAG
          envFrom:
            - secretRef:
                name: pimcore-app-secrets
          volumeMounts:
            - name: efs-storage
              mountPath: /var/www/html/var/config
              subPath: config
            - name: efs-storage
              mountPath: /var/www/html/public/var/assets
              subPath: assets
          command:
            - sh
            - -c
            - |
              echo "Starting Pimcore classes rebuild..."
              yes | php bin/console pimcore:deployment:classes-rebuild -c -d -v
              chown -R www-data:www-data /var/www/html/var/config
              echo "Classes rebuild completed successfully!"
```

#### 2. Slim Zero-Init Deployment (`deployment-slim.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pimcore-web
  namespace: production
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: pimcore-web
  template:
    metadata:
      labels:
        app: pimcore-web
    spec:
      terminationGracePeriodSeconds: 45
      volumes:
        - name: efs-storage
          persistentVolumeClaim:
            claimName: pimcore-efs-shared

      # NO initContainers! Boots directly into Apache in ~2 seconds
      containers:
        - name: pimcore-apache
          image: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/pimcore-app:IMAGE_TAG
          ports:
            - name: http
              containerPort: 80
          envFrom:
            - secretRef:
                name: pimcore-app-secrets
          volumeMounts:
            - name: efs-storage
              mountPath: /var/www/html/var/config
              subPath: config
            - name: efs-storage
              mountPath: /var/www/html/public/var/assets
              subPath: assets
          readinessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 2
            periodSeconds: 3
          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 10
            periodSeconds: 10
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 10"]
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "1000m"
              memory: "1Gi"
```

| Comparison Factor                | Approach A: Init Container in Deployment    | Approach B: Migration Job + Slim Deployment                  |
| -------------------------------- | ------------------------------------------- | ------------------------------------------------------------ |
| **`classes-rebuild` Executions** | Once per Pod (3 replicas = 3 runs)          | **Once per release** (regardless of replica count)           |
| **Pod Boot & HPA Auto-Scale**    | Waits for init container on every scale-out | **\~2 seconds** (boots directly into Apache)                 |
| **Failure Handling**             | New Pods stall in `Init:CrashLoopBackOff`   | `Job` fails fast and **blocks rollout** before touching Pods |

## 6. Complete GitHub Actions CI/CD Workflow (GitHub → ECR → Migration Job → EKS) <a href="#sec6" id="sec6"></a>

This production pipeline authenticates to AWS securely via **OIDC (no static AWS keys)**, builds the baked Pimcore image tagged with the Git commit SHA, pushes to AWS ECR, executes the one-time Migration Job on EKS, waits for completion, and triggers a zero-downtime rolling update.

Approach A (`initContainer` Deployment):&#x20;

{% code title="" overflow="wrap" expandable="true" %}
```yaml
name: Build & Deploy Pimcore to AWS EKS (Init-Container Deployment)

on:
  push:
    branches:
      - main

permissions:
  id-token: write # Required for AWS OIDC authentication
  contents: read

env:
  AWS_REGION: ap-south-1
  ECR_REPOSITORY: pimcore-app
  EKS_CLUSTER_NAME: prod-eks-cluster
  K8S_NAMESPACE: production

jobs:
  build-and-deploy:
    name: Build Image & Rollout EKS Deployment (with Init Container)
    runs-on: ubuntu-latest

    steps:
      - name: 1. Checkout GitHub Repository
        uses: actions/checkout@v4

      - name: 2. Configure AWS Credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-eks-deploy-role
          aws-region: ${{ env.AWS_REGION }}

      - name: 3. Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: 4. Build, Tag & Push Immutable Docker Image to ECR
        id: build-image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build \
            --cache-from $ECR_REGISTRY/$ECR_REPOSITORY:latest \
            -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
            -t $ECR_REGISTRY/$ECR_REPOSITORY:latest .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest
          echo "image=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG" >> $GITHUB_OUTPUT

      - name: 5. Update kubeconfig for Amazon EKS
        run: |
          aws eks update-kubeconfig --region ${{ env.AWS_REGION }} --name ${{ env.EKS_CLUSTER_NAME }}

      - name: 6. Apply Init-Container Deployment & Monitor Zero-Downtime Rollout
        env:
          FULL_IMAGE: ${{ steps.build-image.outputs.image }}
        run: |
          # Inject the immutable commit SHA image into BOTH initContainers and containers
          sed "s|amazonaws.com|$FULL_IMAGE|g" \
              k8s/deployment-init.yaml | kubectl apply -f -

          # Increase timeout (e.g., 600s) because kubectl rollout status waits for:
          #   1) Each new Pod's initContainer (classes-rebuild) to finish
          #   2) Each new Pod's main container to pass its readinessProbe
          #   3) Old Pods to drain and terminate
          if ! kubectl rollout status deployment/pimcore-web \
            -n ${{ env.K8S_NAMESPACE }} --timeout=600s; then
            echo "ERROR: Rollout failed (initContainer or readinessProbe error)! Rolling back..."
            kubectl rollout undo deployment/pimcore-web -n ${{ env.K8S_NAMESPACE }}
            exit 1
          fi

          echo "Zero-downtime deployment of $FULL_IMAGE completed successfully!"

```
{% endcode %}



Approach B:

```yaml
name: Build & Deploy Pimcore to AWS EKS (Zero-Downtime)

on:
  push:
    branches:
      - main

permissions:
  id-token: write # Required for AWS OIDC authentication
  contents: read

env:
  AWS_REGION: ap-south-1
  ECR_REPOSITORY: pimcore-app
  EKS_CLUSTER_NAME: prod-eks-cluster
  K8S_NAMESPACE: production

jobs:
  build-and-deploy:
    name: Build Image, Run Migration Job & Rollout EKS
    runs-on: ubuntu-latest

    steps:
      - name: 1. Checkout GitHub Repository
        uses: actions/checkout@v4

      - name: 2. Configure AWS Credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-eks-deploy-role
          aws-region: ${{ env.AWS_REGION }}

      - name: 3. Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: 4. Build, Tag & Push Immutable Docker Image to ECR
        id: build-image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build             --cache-from $ECR_REGISTRY/$ECR_REPOSITORY:latest             -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG             -t $ECR_REGISTRY/$ECR_REPOSITORY:latest .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest
          echo "image=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG" >> $GITHUB_OUTPUT
          echo "short_sha=${GITHUB_SHA::7}" >> $GITHUB_OUTPUT

      - name: 5. Update kubeconfig for Amazon EKS
        run: |
          aws eks update-kubeconfig --region ${{ env.AWS_REGION }} --name ${{ env.EKS_CLUSTER_NAME }}

      - name: 6. Run One-Time Pimcore Classes Rebuild Job
        env:
          FULL_IMAGE: ${{ steps.build-image.outputs.image }}
          SHORT_SHA: ${{ steps.build-image.outputs.short_sha }}
        run: |
          # Substitute immutable image tag and unique Job name
          sed -e "s|123456789012.dkr.ecr.ap-south-1.amazonaws.com/pimcore-app:IMAGE_TAG|$FULL_IMAGE|g"               -e "s|pimcore-classes-rebuild-IMAGE_TAG|pimcore-classes-rebuild-$SHORT_SHA|g"               k8s/migration-job.yaml | kubectl apply -f -

          echo "Waiting for Pimcore classes-rebuild Job to complete..."
          if ! kubectl wait --for=condition=complete job/pimcore-classes-rebuild-$SHORT_SHA             -n ${{ env.K8S_NAMESPACE }} --timeout=600s; then
            echo "ERROR: Migration Job failed! Inspecting logs and aborting deployment..."
            kubectl logs -l job-name=pimcore-classes-rebuild-$SHORT_SHA -n ${{ env.K8S_NAMESPACE }} --tail=100
            exit 1
          fi

      - name: 7. Execute Zero-Downtime Rolling Update on EKS
        env:
          FULL_IMAGE: ${{ steps.build-image.outputs.image }}
        run: |
          sed "s|123456789012.dkr.ecr.ap-south-1.amazonaws.com/pimcore-app:IMAGE_TAG|$FULL_IMAGE|g"               k8s/deployment-slim.yaml | kubectl apply -f -

          # Watch rollout and automatically rollback if new Pods fail readinessProbes
          if ! kubectl rollout status deployment/pimcore-web             -n ${{ env.K8S_NAMESPACE }} --timeout=300s; then
            echo "ERROR: Deployment rollout failed! Triggering automatic rollback..."
            kubectl rollout undo deployment/pimcore-web -n ${{ env.K8S_NAMESPACE }}
            exit 1
          fi
          echo "Zero-downtime deployment of $FULL_IMAGE succeeded!"
```

## 7. Lead DevOps Interview Cheat Sheet <a href="#sec7" id="sec7"></a>

**1. Expand & Contract Database Migrations:** During a rolling update, old Pods (`v1`) and new Pods (`v2`) run simultaneously against the same RDS database. Schema/class rebuilds must be backward-compatible—never drop or rename columns still queried by `v1` until `v2` is 100% rolled out.

* **2. PodDisruptionBudgets (PDB) for Node Upgrades:** Always pair zero-downtime Deployments with a `PodDisruptionBudget` (e.g., `minAvailable: 2` on 3 replicas) so EKS managed node group upgrades or Karpenter consolidation cannot drain all Pods simultaneously.
* **3. AWS Load Balancer Controller Pod Readiness Gates:** When using an AWS ALB with `target-type: ip`, enable EKS Pod Readiness Gates (`elbv2.k8s.aws/pod-readiness-gate-inject: enabled` on the namespace) so Kubernetes waits until the ALB target group health check registers the new Pod IP as `healthy` before terminating old Pods.
* **4. Essential Multi-Container Troubleshooting Commands:**
  * Inspect init & native sidecar states: `kubectl describe pod <pod-name>` (native sidecars appear under `Init Containers` with `State: Running`).
  * Tail logs from a specific container or crashed attempt: `kubectl logs <pod-name> -c <container-name> --previous`.
  * Ephemeral debug container (for distroless/slim images): `kubectl debug -it <pod-name> --image=busybox:1.36 --target=<main-container>`.
* **5. When NOT to Use Sidecars:** Avoid per-Pod sidecars when a single shared node-level daemon suffices—such as node log collection via a `DaemonSet` or eBPF service mesh networking via Cilium—to eliminate duplicated CPU and memory overhead across hundreds of Pods.



&#x20;\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Here are **8 high-signal Lead DevOps system design interview questions and model answers** anchored directly in your AWS EKS + Pimcore + Multi-Container architecture. Each answer highlights the architectural trade-offs, failure modes, and production guardrails interviewers look for at the Lead level.

***

1\. Zero-Downtime Traffic Draining & AWS ALB Race Conditions\
**Question:** _"Even with `maxUnavailable: 0` and a working `readinessProbe`, our monitoring still shows brief bursts of HTTP `502 Bad Gateway` errors during a deployment rollout behind an AWS Application Load Balancer (ALB). Walk me through why this happens and how to fix it completely."_

**Lead-Level Answer:**

* **Root Cause (Asynchronous Control Plane Updates):** When Kubernetes terminates an old Pod, two independent processes happen in parallel:
  1. Kubelet sends `SIGTERM` to the container to shut down Apache/PHP.
  2. The Endpoints controller removes the Pod's IP from the Kubernetes `Service`, and the AWS Load Balancer Controller calls the AWS API to deregister that IP from the ALB Target Group.
  * Because AWS ALB deregistration takes several seconds, the ALB continues routing live traffic to an IP whose Apache process has already exited—causing `502` errors.
* **Three-Part Fix:**
  1. **Add a `preStop` sleep hook (`sleep 15`):** Delays `SIGTERM` inside the container so Apache keeps accepting and draining late-arriving ALB requests while the AWS API finishes deregistering the target IP.
  2. **Enable AWS Pod Readiness Gates:** Label the namespace with `elbv2.k8s.aws/pod-readiness-gate-inject: enabled`. This forces the Deployment controller to wait until the ALB Target Group marks the new Pod's IP as `healthy` (not just the local kubelet `readinessProbe`) before terminating old Pods.
  3. **Match `terminationGracePeriodSeconds`:** Ensure `terminationGracePeriodSeconds` (e.g., `45s`) is longer than `preStop` (`15s`) + the longest PHP request execution time (`max_execution_time`).

***

2\. Decoupled Migration Jobs vs. Init Containers at Scale\
**Question:** _"Why did you move `pimcore:deployment:classes-rebuild` out of an `initContainer` and into a standalone pre-deployment Kubernetes `Job`? What happens if the `Job` succeeds, the Deployment starts rolling out, and then you have to trigger a rollback?"_

**Lead-Level Answer:**

* **Why Move to a `Job`:**
  1. **Eliminates Redundant Locking:** Running `classes-rebuild` inside an `initContainer` executes the exact same `ALTER TABLE` / metadata writes concurrently across every replica (or every Horizontal Pod Autoscaler scale-out event), risking database lock contention and adding minutes to auto-scaling latency.
  2. **Fail-Fast Gatekeeping:** A `Job` runs once per release (`backoffLimit: 1`). If a schema migration fails, the pipeline halts before a single live Pod is touched.
* **Handling Rollbacks Safely (Expand & Contract Pattern):**
  * You cannot easily "undo" a destructive database migration during an emergency rollback. Therefore, all schema and Pimcore DataObject changes must follow the **Expand & Contract** pattern:
    * _Release 1 (Expand):_ Add new columns/classes alongside old ones without dropping or renaming fields queried by `v1`. Because `v1` and `v2` are both compatible with the expanded schema, rolling back the Deployment image (`kubectl rollout undo`) works instantaneously without rolling back the database.
    * _Release 2 (Contract):_ Drop unused legacy columns only after `v2` has been running stably in production.

***

3\. Storage Architecture & EFS Performance Bottlenecks\
**Question:** _"In your EC2 setup, PHP sessions, shared config, and media assets all lived on AWS EFS. Why didn't you just mount one big EFS volume for everything in EKS?"_

**Lead-Level Answer:**

* **IOPS & File-Locking Latency:** AWS EFS is a distributed NFSv4 filesystem optimized for throughput, not high-frequency small-file locking. PHP file-based sessions create thousands of tiny read/write locks per second under load; moving sessions to **Amazon ElastiCache (Redis)** eliminates EFS burst-credit exhaustion and makes the application tier 100% stateless.
* **Immutable Code vs. Mutable State:** Keeping application source code (`src/`, `vendor/`) on EFS mixes deployments with runtime state, making atomic rollbacks impossible. Baking code into an **immutable Docker image** guarantees every Pod runs identical, tested artifacts.
* **S3 + CloudFront for Media Assets:** Offloading `public/var/assets` to **AWS S3 via Flysystem** (authenticated via EKS **IRSA / Pod Identity** with zero static IAM keys) cuts storage costs by \~70–80% compared to EFS and lets Amazon CloudFront cache static images/videos at the edge instead of hitting PHP containers.

***

4\. Native Sidecars vs. DaemonSets vs. eBPF\
**Question:** _"Suppose security and observability teams ask you to add log shipping (Fluent Bit), distributed tracing (OpenTelemetry), and mutual TLS (mTLS) to this EKS cluster. Which components would you deploy as Native Sidecars, and which would you move outside the Pod?"_

**Lead-Level Answer:**

* **Move to Node-Level `DaemonSets` (Log Shipping & Host Metrics):** Running Fluent Bit as a sidecar inside every Pod duplicates memory/CPU overhead across every replica. On standard EC2 worker nodes, a single **Fluent Bit `DaemonSet`** tails `/var/log/containers/*.log` directly from the node's filesystem for all Pods on that host. _(Exception: Only use a Fluent Bit sidecar on AWS Fargate, where `DaemonSets` are unsupported, or when an app writes logs exclusively to a non-stdout file.)_
* **Use eBPF (Cilium) or Native Sidecars (Envoy) for mTLS:**
  * If using a traditional service mesh (Istio/Linkerd), deploy Envoy as a **Native Sidecar** (`spec.initContainers` with `restartPolicy: Always`) so it starts before Apache (`startupProbe` gated) and terminates _after_ Apache drains connections.
  * For maximum density and lower tail latency, evaluate **Cilium Service Mesh (eBPF)**, which handles L3/L4 encryption (WireGuard/IPsec) and observability in the Linux kernel without injecting proxy sidecars into every Pod.

***

5\. Protecting Availability During EKS Node Upgrades & Spot Interruptions\
**Question:** _"Your Deployment has `replicas: 3` and `maxUnavailable: 0`. Next week, AWS triggers a managed EKS node group upgrade (or Karpenter consolidates underutilized EC2 nodes). How do you ensure this infrastructure maintenance doesn't take down Pimcore?"_

**Lead-Level Answer:**

* **`maxUnavailable: 0` only governs Deployment rollouts—not voluntary node drains.** Without cluster-level disruption controls, a node drain could evict all 3 Pods simultaneously if they happened to land on the same EC2 instance.
* **Three Required Controls:**
  1. **`PodDisruptionBudget` (PDB):** Create a PDB with `minAvailable: 2` (or `maxUnavailable: 1`). The EKS drain controller respects the PDB and will only evict one Pod at a time, waiting for a replacement Pod on a new node to pass its `readinessProbe` before draining the next node.
  2. **Pod Topology Spread Constraints (`topologySpreadConstraints`):** Configure `maxSkew: 1` across `topology.kubernetes.io/zone` and `kubernetes.io/hostname` so the 3 replicas are spread across different EC2 nodes and Availability Zones.
  3. **AWS Node Termination Handler / Karpenter Interruption Queue:** Ensures Spot interruption warnings or scheduled EC2 maintenance events trigger a graceful `cordon` and `drain` (honoring `preStop` hooks) 2 minutes before instance termination.

***

6\. Debugging a Stuck Native Sidecar or Init Container in Production\
**Question:** _"During a deployment, a Pod is stuck in `Init:1/2` or `PodInitializing` for 10 minutes. How do you diagnose whether it's a standard init container, a native sidecar failing its startup probe, or an EFS mount hang?"_

**Lead-Level Answer:**

1. **Check Events & Container Breakdown:** Run `kubectl describe pod <pod-name> -n production`.
   * Look at the `Events` table at the bottom first: `FailedMount` or `AttachVolume.Attach` points immediately to EFS security group port `2049` (NFS) or IAM CSI driver issues.
   * Inspect the `Init Containers` section: Standard init containers show `State: Terminated (Reason: Completed)` when done, whereas a **Native Sidecar** (`restartPolicy: Always`) will show `State: Running` with `Ready: False` if its `startupProbe` is failing.
2. **Pull Container-Specific Logs:** Run `kubectl logs <pod-name> -c <init-or-sidecar-name> --previous` to inspect exit codes and PHP/proxy error output.
3. **Live Container Inspection:** If a container is running but misbehaving (or uses a minimal image without a shell), attach an ephemeral debug container sharing its process namespace:\
   `kubectl debug -it <pod-name> --image=busybox:1.36 --target=<container-name>` to test DNS resolution (`nslookup`), RDS TCP connectivity (`nc -zv`), and EFS file permissions (`ls -la /var/www/html/var/config`).

***

7\. CI/CD Supply Chain Security (GitHub Actions to EKS)\
**Question:** _"In your GitHub Actions workflow, how do you secure the bridge between GitHub, AWS ECR, and EKS without storing long-lived AWS credentials or exposing Kubernetes API access to the public internet?"_

**Lead-Level Answer:**

* **Keyless OIDC Authentication:** Configure an IAM OIDC Identity Provider in AWS trusting `githubusercontent.com`, scoped strictly to `repo:your-org/pimcore-app:ref:refs/heads/main`. GitHub requests a short-lived STS token per workflow run—zero static `AWS_ACCESS_KEY_ID` secrets exist to leak.
* **Least-Privilege IAM & RBAC Separation:**
  * The GitHub Actions IAM role only has `ecr:PutImage` on the specific repository and `eks:DescribeCluster`.
  * Inside EKS, map that IAM role via `aws-auth` / EKS Access Entries to a dedicated Kubernetes `Role` restricted strictly to the `production` namespace (able to create `Jobs` and patch `Deployments`, but unable to read `Secrets` or touch `kube-system`).
* **Private EKS Endpoint Access:** If the EKS API server endpoint is private-only, run self-hosted GitHub Actions runners (via **Actions Runner Controller — ARC**) inside the VPC so `kubectl` traffic never traverses the public internet.

***

8\. Resource Sizing & QoS Classes for Multi-Container Pods\
**Question:** _"Suppose you run a main Apache/PHP container alongside a native sidecar proxy inside the same Pod. How does Kubernetes calculate total Pod resource requests/limits, and how do you prevent Linux's OOMKiller from killing your main application under memory spikes?"_

**Lead-Level Answer:**

* **Effective Pod Resource Formula (for Native Sidecars):**
  * Kubernetes computes the effective request/limit as:\
    `max(sum of all app containers + native sidecars, max single standard init container)`.
  * Because native sidecars stay alive alongside the app, their CPU and memory are **added** to the main container's requests/limits—whereas standard init containers run sequentially before the app and only count if a single init container exceeds the runtime sum.
* **Preventing OOMKills & Guaranteed QoS:**
  1. **Set `requests == limits` for Memory:** Assigning identical memory requests and limits gives the Pod the **`Guaranteed` Quality of Service (QoS)** class, making it the last Pod evicted by kubelet during node memory pressure.
  2. **OOM Score Advantage of Native Sidecars:** In Kubernetes v1.29+, kubelet automatically assigns native sidecars a lower `oom_score_adj` than main application containers, ensuring the kernel does not kill your network proxy or log shipper first while the main app is still serving traffic.
  3. **PHP-FPM / Apache `MaxRequestWorkers` Tuning:** Size `MaxRequestWorkers` strictly below `(Container Memory Limit - Sidecar Memory) / Average PHP Worker Memory` so Apache queues excess HTTP requests rather than spawning workers past the cgroup memory limit.
