---
description: https://kubernetes.io/blog/2015/06/the-distributed-system-toolkit-patterns/
---

# Page 14: Multi-Container Design Pattern: init Container

A sidecar container is a container that starts before the main application container and _continues to run_. A init container is a container that run to completion during Pod initialization.

A Pod can have multiple application containers running within it, but it can also have one or more init containers, which are run before the app containers are started.

### init Container: startup-only helper containers

Specialized containers that run before app containers in a Pod. Init containers can contain utilities or setup scripts not present in an app image. A Pod cannot be **`Ready`** until all init containers have succeeded

Init containers are exactly like regular containers, except:

* Init containers always run to completion.
* Each init container must complete successfully before the next one starts. ![](<../.gitbook/assets/image (70).png>)



* init containers run and complete their tasks before the main application container starts. Unlike sidecar containers, init containers are not continuously running alongside the main containers.
* If you specify multiple init containers for a Pod, kubelet runs each init container sequentially. Each init container must succeed before the next can run. When all of the init containers have run to completion, kubelet initializes the application containers for the Pod and runs them as usual.
* The main container does not start until all the init containers have successfully completed. A Pod cannot be `Ready` until all init containers have succeeded.
* If a Pod's init container fails, the kubelet repeatedly restarts that init container until it succeeds.
* init containers do not support `lifecycle`, `livenessProbe`, `readinessProbe`, or `startupProbe` .
* Init containers share the same resources (CPU, memory, network) with the main application containers but do not interact directly with them. They can, however, use shared volumes for data exchange.

Using init Container:

Init containers support all the fields and features of app containers, including resource limits, volumes, and security settings. However, the resource requests and limits for an init container are handled differently.

You can specify init containers in the Pod specification alongside the `containers` array.                    To specify an init container for a Pod, add the **`initContainers`** field into the [Pod specification](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#PodSpec), as an array of `container` items (similar to the app `containers` field and its contents).



{% code title="" overflow="wrap" %}
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app.kubernetes.io/name: MyApp
spec:

  containers:
  - name: myapp-container
    image: busybox:1.28
    command: ['sh', '-c', 'echo The app is running! && sleep 3600']
    
  initContainers:
  - name: init-myservice
    image: busybox:1.28
    command: ['sh', '-c', "until nslookup myservice.$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace).svc.cluster.local; do echo waiting for myservice; sleep 2; done"]
  - name: init-mydb
    image: busybox:1.28
    command: ['sh', '-c', "until nslookup mydb.$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace).svc.cluster.local; do echo waiting for mydb; sleep 2; done"]
    
    
---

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







PIMCORE with init container:

{% code title="" overflow="wrap" %}
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pimcore-efs-shared
  namespace: production
spec:
  accessModes:
    - ReadWriteMany  # Allows multiple Pods across nodes to share files simultaneously
  storageClassName: efs-sc  # Requires AWS EFS CSI Driver installed in EKS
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
      maxSurge: 1        # Spin up 1 extra Pod first
      maxUnavailable: 0  # Keep all old Pods live until the new Pod is 100% Ready

  selector:
    matchLabels:
      app: pimcore-web

  template:
    metadata:
      labels:
        app: pimcore-web
    spec:
      terminationGracePeriodSeconds: 45

      # Mount your shared AWS EFS volume
      volumes:
        - name: efs-storage
          persistentVolumeClaim:
            claimName: pimcore-efs-shared

      # 1. INIT CONTAINER: Runs schema/class updates using the baked-in code
      initContainers:
        - name: pimcore-classes-rebuild
          image: amazonaws.com
          envFrom:
            - secretRef:
                name: pimcore-app-secrets  # Contains DATABASE_URL, REDIS_URL, S3_BUCKET
          volumeMounts:
            # Mount shared EFS subdirectories so generated classes/assets persist across Pods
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

      # 2. MAIN APPLICATION CONTAINER: Code is already inside the image (no EBS needed)
      containers:
        - name: pimcore-apache
          image: amazonaws.com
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
{% endcode %}









Sidecar: secondary containers that run along with the main application container within the same Pod. \
These containers are used to enhance or to extend the functionality of the primary _app container_ by providing additional services, or functionality such as logging, monitoring, security, or data synchronization, without directly altering the primary application code.









##### References:

Multi-container Pattern: [https://kubernetes.io/blog/2025/04/22/multi-container-pods-overview/](https://kubernetes.io/blog/2025/04/22/multi-container-pods-overview/)

init containers: \
[https://kubernetes.io/docs/concepts/workloads/pods/init-containers/](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)

[https://kubernetes.io/docs/tasks/debug/debug-application/debug-init-containers/](https://kubernetes.io/docs/tasks/debug/debug-application/debug-init-containers/)

[https://kodekloud.com/blog/kubernetes-init-containers/](https://kodekloud.com/blog/kubernetes-init-containers/)

Sidecar containers: \
[https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)

[https://kubernetes.io/docs/tutorials/configuration/pod-sidecar-containers/](https://kubernetes.io/docs/tutorials/configuration/pod-sidecar-containers/)



Sidecar with Istio(with Envoy Proxy): [https://istio.io/latest/blog/2023/native-sidecars/](https://istio.io/latest/blog/2023/native-sidecars/)

Sidecar with OpenTelemetry: [https://opentelemetry.io/docs/platforms/kubernetes/collector/](https://opentelemetry.io/docs/platforms/kubernetes/collector/)







