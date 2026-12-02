---
layout: blog
title: "Kubernetes v1.38: Dynamic Pods (Alpha)"
draft: true
slug: kubernetes-v1-38-dynamic-pods-alpha
author: >
  Natasha Sarkar (Google),
  Tim Allclair (Google)
---

Historically, most of a Pod's specification could not change after the Pod was created, including its containers and volumes. Recent releases have started to change this. [In-Place Pod Resize](/blog/2025/12/19/kubernetes-v1-35-in-place-pod-resize-ga/) graduated to Stable in v1.35, and [In-Place Pod Restart](/blog/2026/01/02/kubernetes-v1-35-restart-all-containers/) arrived in Alpha.

**Dynamic Pods** is an ongoing Kubernetes effort to make more PodSpec fields mutable after Pod creation, turning Pods into reusable execution environments. Kubernetes v1.38 introduces the first two Alpha features under this effort, both using a new `pods/dynamic` subresource:

* **Dynamic Containers** ([KEP-5972](https://kep.k8s.io/5972), `DynamicContainers` feature gate): Add, remove, and reorder main containers (`.spec.containers`) in a running Pod without recreating it.
* **Dynamic Node-Local Ephemeral Volumes** ([KEP-6395](https://kep.k8s.io/6395), `DynamicNodeLocalEphemeralVolumes` feature gate): Add, remove, and reorder node-local ephemeral volumes (`emptyDir`, `configMap`, `secret`, `projected`, and OCI `image`) in `.spec.volumes` on a running Pod.

Both feature gates are disabled by default in v1.38, and you can enable them separately or together. When you enable both, a single atomic update to `pods/dynamic` can start a new container along with the task-specific configuration, credentials, OCI artifacts, or scratch storage it needs. When the task finishes, you can remove both the container and its volumes without disrupting other containers in the Pod.

## Why dynamic containers and volumes?

AI, batch, and agent workloads often run short-lived or varied tasks that need sub-second startup times. When `.spec.containers` and `.spec.volumes` cannot change after creation, platforms have two poor options when switching tasks or containers:

* **Recreate the entire Pod:** Every task pays the startup cost of scheduling, sandbox and CNI network setup, device setup, and init containers. Short tasks can end up waiting seconds or minutes to start.
* **Work around Kubernetes:** Platforms pre-create large lists of volumes in case tasks need them, run unrelated workloads in a single container, or manage `hostPath` directories manually. These workarounds bypass Kubernetes authorization, quotas, and lifecycle tracking.

Dynamic Containers and Dynamic Node-Local Ephemeral Volumes give you Kubernetes-native support for these workflows:

* **Pre-warmed pools for agent and interactive sandboxes:** Pre-schedule warm Pods with sandboxes, networking, devices, and init containers already initialized. When an agent or user requests a tool environment, start a dynamic container with its own `emptyDir` workspace, `projected` credentials, `configMap` inputs, or OCI `image` volume inside the warm Pod. Remove them when the task finishes.
* **Hierarchical (two-tier) scheduling:** Frameworks such as Ray, Slurm, and custom batch runners can let Kubernetes place Pods and enforce a resource envelope. The framework controller then adds and removes task containers and ephemeral volumes inside each Pod without calling `kube-scheduler` for every task.
* **Non-disruptive in-place container upgrades:** Replace a running main container (such as a proxy or telemetry container in `.spec.containers`) using a blue-green rollout inside the Pod. Start the updated container with a fresh `configMap` or `secret` volume, then remove the old container.
* **On-demand volumes for debugging:** Even if you enable only `DynamicNodeLocalEphemeralVolumes` without `DynamicContainers`, you can add a node-local volume to a running Pod through `pods/dynamic` and mount it in a new ephemeral container through `pods/ephemeralcontainers`.

> **Why not expand ephemeral containers instead?**
> [Ephemeral containers](/docs/concepts/workloads/pods/ephemeral-containers/) are designed for interactive troubleshooting (`kubectl debug`). They cannot be restarted or removed, and they cannot declare resource requests, limits, ports, or probes. They are also excluded from Pod phase and readiness checks, and they use the `pods/ephemeralcontainers` RBAC boundary. Dynamic containers are standard main containers that participate in Pod readiness, QoS, resource quotas, and lifecycle management, under a separate `pods/dynamic` authorization boundary.

## Introducing the `pods/dynamic` subresource

To protect existing controllers and cluster assumptions, standard updates to `pods` and `pods/resize` still keep `.spec.containers` and `.spec.volumes` immutable.

Enabling either `DynamicContainers` or `DynamicNodeLocalEphemeralVolumes` exposes the `pods/dynamic` subresource. Updates and patches sent to `pods/dynamic` allow everything permitted on `/pods` and `pods/resize` (such as container image updates, CPU and memory resizes, and `terminationGracePeriodSeconds`), plus:

* **With `DynamicContainers` enabled:** Add, remove, and reorder main containers in `.spec.containers`. You can add and remove multiple containers in one request.
* **With `DynamicNodeLocalEphemeralVolumes` enabled:** Add, remove, and reorder supported node-local ephemeral volumes in `.spec.volumes`:
  * `emptyDir` (both disk-backed and memory-backed `tmpfs`)
  * `configMap`
  * `secret`
  * `projected` (including `configMap`, `secret`, `downwardAPI`, `serviceAccountToken`, `clusterTrustBundle`, and `podCertificate` projections)
  * OCI `image` volumes

In Kubernetes v1.38 Alpha, `volumeMounts` on existing containers remain immutable. Only newly added main containers (in the same or a later `pods/dynamic` request) or newly created ephemeral containers (through `pods/ephemeralcontainers`) can mount dynamically added volumes. You can remove a volume from `.spec.volumes` once no remaining container in the Pod spec references it. This includes removing the container and its volume together in one atomic `pods/dynamic` request.

### Access control and safety switches

Changing a running Pod's containers or volumes changes the code and data running inside it, so `pods/dynamic` is restricted by default:

* **Explicit RBAC required:** The default `admin`, `edit`, and `view` ClusterRoles do **not** grant access to `pods/dynamic`. Cluster administrators must explicitly grant `update` or `patch` permissions on `pods/dynamic` to authorized users or controllers.
* **Static API server kill switch:** Kubernetes v1.38 also adds the `--disable-pod-subresources` flag on `kube-apiserver`. Operators can use it to statically disable optional Pod subresources cluster-wide (for example, `--disable-pod-subresources=dynamic`).

## Walkthrough: running a dynamic container with dynamic volumes

In this walkthrough, you add a task container, a `configMap` volume, and an `emptyDir` scratch volume to a running Pod, inspect their status, and remove them while the Pod's original container keeps running.

### 1. Create a ConfigMap and a warm Pod

First, create a ConfigMap for the task and a running Pod. The Pod's initial container sets CPU and memory requests, which gives the Pod `Burstable` QoS. This lets dynamically added containers also declare requests without changing the Pod's [QoS class](/docs/concepts/workloads/pods/pod-qos/).

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: task-1-config
data:
  prompt.txt: "Summarize quarterly metrics"
---
apiVersion: v1
kind: Pod
metadata:
  name: warm-worker
spec:
  terminationGracePeriodSeconds: 5
  containers:
  - name: runner
    image: busybox:1.36
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "100m"
        memory: "64Mi"
```

Apply the manifest and wait until the Pod is running and ready:

```shell
kubectl apply -f warm-worker.yaml
kubectl wait --for=condition=Ready pod/warm-worker
```

### 2. Atomically add a container and ephemeral volumes via `pods/dynamic`

Using `kubectl` v1.32 or later, patch the `dynamic` subresource to add `task-config` (`configMap`), `task-scratch` (`emptyDir`), and a new main container `task-1` that mounts both:

```shell
kubectl patch pod warm-worker --subresource=dynamic --patch '{
  "spec": {
    "volumes": [
      {
        "name": "task-config",
        "configMap": {
          "name": "task-1-config"
        }
      },
      {
        "name": "task-scratch",
        "emptyDir": {}
      }
    ],
    "containers": [
      {
        "name": "task-1",
        "image": "busybox:1.36",
        "command": ["sh", "-c", "cat /mnt/config/prompt.txt && echo done > /mnt/scratch/out && sleep 3600"],
        "resources": {
          "requests": {
            "cpu": "100m",
            "memory": "64Mi"
          }
        },
        "volumeMounts": [
          {
            "name": "task-config",
            "mountPath": "/mnt/config"
          },
          {
            "name": "task-scratch",
            "mountPath": "/mnt/scratch"
          }
        ]
      }
    ]
  }
}'
```

### 3. Inspect container and volume status

Check the Pod's status with `kubectl get pod warm-worker -o yaml`:

* **`status.volumeStatuses`:** Each active node-local ephemeral volume reports its host preparation phase in `hostPhase` (`Pending`, `HostMounted`, or `Unmounting`). Once ready on the node, both `task-config` and `task-scratch` report `hostPhase: HostMounted`.
* **`status.containerStatuses`:** `runner` keeps running with `restartCount: 0`, and `task-1` is `Running` with its active `volumeMounts` populated.

```yaml
status:
  phase: Running
  volumeStatuses:
  - name: task-config
    hostPhase: HostMounted
  - name: task-scratch
    hostPhase: HostMounted
  containerStatuses:
  - name: runner
    ready: true
    restartCount: 0
    state:
      running:
        startedAt: "2026-12-01T10:00:05Z"
  - name: task-1
    ready: true
    restartCount: 0
    state:
      running:
        startedAt: "2026-12-01T10:02:11Z"
    volumeMounts:
    - name: task-config
      mountPath: /mnt/config
    - name: task-scratch
      mountPath: /mnt/scratch
```

### 4. Remove the container and its volumes together

When the task finishes, remove `task-1`, `task-config`, and `task-scratch` in one atomic Strategic Merge Patch against `pods/dynamic`:

```shell
kubectl patch pod warm-worker --subresource=dynamic --patch '{
  "spec": {
    "containers": [
      {"name": "task-1", "$patch": "delete"}
    ],
    "volumes": [
      {"name": "task-config", "$patch": "delete"},
      {"name": "task-scratch", "$patch": "delete"}
    ]
  }
}'
```

Once the `kubelet` allocates the update:

1. `task-1` stops gracefully, its `volumeMounts` status clears, and its status changes to `Terminated`.
2. `task-config` and `task-scratch` report `hostPhase: Unmounting` while the `kubelet` waits for `task-1` to exit and removes the host mount directories. Once cleanup finishes, they are removed from `status.volumeStatuses`.
3. `runner` keeps running without interruption.

Even after `task-1` is removed from `.spec.containers`, its `Terminated` status and logs remain available until pruned or garbage-collected:

```shell
kubectl logs warm-worker -c task-1
```

```console
Summarize quarterly metrics
```

## How it works

### Atomic two-stage allocation and actuation

Building on the two-stage model introduced by In-Place Pod Resize, the `kubelet` separates **allocation** (node-local admission and checkpointing) from **actuation** (creating or stopping containers and mounting or unmounting volumes).

Every change in a `pods/dynamic` update is allocated **atomically**. This includes adding or removing containers, adding or removing volumes, resizing CPU or memory, and (when `DynamicContainers` is enabled) updating container images:

* **All-or-nothing admission:** If an update combines adding a container, removing another container, updating an image, and resizing CPU beyond the node's available capacity, *none* of those changes take effect until the entire update fits.
* **Pending feedback:** Newly added containers that are not yet allocated report `Waiting` with reason `Unallocated` in `status.containerStatuses`. The `kubelet` reports the block in the `PodResizePending` condition (`Deferred` for temporary resource shortages, or `Infeasible` for unsupported node constraints).
* **Readiness isolation:** Containers in the `Waiting/Unallocated` state are excluded from `ContainersReady` and `Ready` checks, so an unallocated container does not remove a healthy Pod from Service endpoints. Once the container is allocated and starts, normal startup and readiness rules apply.
* **Crash resilience:** The `kubelet` checkpoints both allocated and actuated container and volume states on disk. If the `kubelet` restarts, it recovers running dynamic containers and volumes without unnecessary container restarts.

Note one behavioral change when `DynamicContainers` is enabled: container image updates go through atomic allocation in the same way as resource changes. If a Pod has a deferred resize pending alongside an image update, the `kubelet` waits to restart the container with the new image until the full allocation succeeds.

### Per-container volume readiness and safe teardown

During initial Pod startup, the `kubelet` waits for all initial volumes to be prepared on the host before starting containers. On a running Pod, blocking the whole Pod for a dynamically added volume would let one missing ConfigMap or slow OCI `image` pull stall unrelated containers.

Instead, when `DynamicNodeLocalEphemeralVolumes` is enabled, the `kubelet` prepares dynamic volumes asynchronously and checks readiness per container. After the `kubelet` admits a dynamic update into its allocated Pod state, the Volume Manager prepares newly referenced node-local volumes on the host (`Pending` → `HostMounted`). Volumes added to `.spec.volumes` without any container referencing them are not mounted on the host and do not appear as `Pending` in `status.volumeStatuses` until a container mounts them.

Before starting a container, the container runtime checks whether its required volumes are ready on the host. If a referenced ConfigMap does not exist yet or an OCI `image` volume fails to pull, only that container waits. Existing containers keep running, and the waiting container starts automatically once the ConfigMap exists or the pull succeeds.

When a volume is removed from `.spec.volumes` along with its referencing container, the `kubelet` stops the container first and cleans up any `subPath` bind mounts. Only then does it remove the volume from the Volume Manager's desired state to remove the host mount (`Unmounting` → removed from `status.volumeStatuses`). Volume stats calculation also tracks added and removed volumes so ephemeral storage accounting stays accurate, and dynamically added or removed `projected` `podCertificate` volumes are reconciled automatically.

### Container termination, logs, and resource accounting

When a container is removed from `.spec.containers` and the `kubelet` allocates the update, the `kubelet` immediately stops that container's liveness, readiness, and startup probes and terminates it gracefully (honoring `terminationGracePeriodSeconds`). Removed containers are never restarted. While a removed container is still terminating, it continues to count toward the Pod's resource usage (for scheduling and ResourceQuota) and prevents the Pod from entering a terminal phase early.

After termination, the `kubelet` retains the runtime containers and `status.containerStatuses` entries for up to 10 recently removed containers per Pod, pruning the oldest beyond 10 (or earlier during container garbage collection). While a removed container's status remains, `pods/log` (`kubectl logs`) continues to serve its logs. `exec`, `attach`, and `port-forward` remain restricted to containers currently in `.spec.containers`.

Because the `kubelet` tracks containers and volumes by name, API validation prevents reusing a removed container's name while its status still appears in `status.containerStatuses`. It also prevents reusing a removed volume's name while it still appears in `status.volumeStatuses` or in any non-terminated container's `status.containerStatuses[*].volumeMounts`.

### Admission, authorization, and version skew

* **Built-in admission plugins:** Built-in admission controllers evaluate `pods/dynamic` updates, including `PodSecurity`, `LimitRanger`, `ResourceQuota`, `PodResizeValidator`, `ServiceAccount`, `AlwaysPullImages`, and `ImagePolicyWebhook`. `ServiceAccount` mounts the Pod's existing token volume into new containers and enforces `kubernetes.io/enforce-mountable-secrets` on dynamically added Secret volumes. `AlwaysPullImages` enforces `PullAlways` on new containers and OCI `image` volumes.
* **Dynamic Node Authorizer updates:** The [Node Authorizer](/docs/reference/access-authn-authz/node/) updates its authorization graph whenever main containers or volumes are added or removed. It grants the `kubelet` access to newly referenced Secret and ConfigMap objects (via volumes, `env`, or `envFrom`) and revokes access once they are removed.
* **Version skew safety:** Both features use [Node Declared Features](/docs/concepts/scheduling-eviction/node-declared-features/). Nodes with the gates enabled advertise `DynamicContainers`, `DynamicNodeLocalEphemeralVolumes`, or both in `.status.declaredFeatures`. The API server rejects dynamic updates for Pods running on nodes that do not declare the required feature.
* **Custom webhooks and admission policies in Alpha:** Automatic fail-closed enforcement for third-party admission webhooks, ValidatingAdmissionPolicy, and MutatingAdmissionPolicy resources is not implemented in v1.38. Before granting access to `pods/dynamic` on a cluster that enforces Pod policies through custom webhooks or admission policies, update those rules to also match `UPDATE` requests on `pods/dynamic`.

## Prerequisites and getting started

To try these Alpha features in Kubernetes v1.38:

1. **Enable the feature gates** on both `kube-apiserver` and `kubelet`:
   * `DynamicContainers=true` (requires `InPlacePodLevelResourcesVerticalScaling` and `NodeDeclaredFeatures`, both enabled by default in v1.38)
   * `DynamicNodeLocalEphemeralVolumes=true` (requires `NodeDeclaredFeatures`; can be enabled with or without `DynamicContainers`)
2. **Grant explicit RBAC permissions** to users or controllers that need to modify running Pods through `pods/dynamic`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-dynamic-editor
rules:
- apiGroups: [""]
  resources: ["pods/dynamic"]
  verbs: ["get", "update", "patch"]
```

3. **Use `kubectl` v1.32 or later** to pass `--subresource=dynamic` to `kubectl patch`, `kubectl edit`, `kubectl replace`, or `kubectl apply --server-side`.
4. **Run on Linux nodes.**

To inspect the `kubelet`'s locally allocated Pod specification on a node (for example, while debugging a deferred dynamic update), you can also enable the Alpha `/allocatedPods` HTTP endpoint using the `KubeletAllocatedPodsEndpoint` feature gate.

## Current limitations (Alpha)

These features have the following limitations in v1.38 Alpha:

* **Pod lifecycle and platform:** Dynamic container and volume updates are only allowed while the Pod is in the `Running` phase, has `PodInitialized=True` (all init containers have completed), and is not terminating (`deletionTimestamp` is unset). Static (mirror) Pods and Windows Pods are not supported.
* **Main containers only:** You can add, remove, or reorder `.spec.containers`, but you cannot modify `initContainers` (including restartable sidecar containers). A Pod must keep at least one main container.
* **Container security and resource constraints:**
  * Dynamically added containers cannot set `securityContext.privileged: true`, `securityContext.cgroupOptions`, or `ports[*].hostPort`.
  * Added and removed containers can only declare `cpu` and `memory` resources (matching what in-place resize supports), and adding or removing containers cannot change the Pod's QoS class.
  * The `kubelet` rejects container additions or removals as `Infeasible` if swap is enabled for the container, or on `Guaranteed` Pods with exclusive CPU or memory allocation policies (including Pod-level exclusive resource managers).
* **Volume scope and mount mutability:**
  * Only `emptyDir`, `configMap`, `secret`, `projected`, and OCI `image` volumes are supported. PersistentVolumeClaim, CSI, and `hostPath` volumes are not supported in Alpha.
  * `volumeMounts` on existing containers remain immutable in v1.38 Alpha. Dynamically added volumes can only be mounted by newly added dynamic containers or ephemeral containers. Live hot-plugging of volumes into running containers without a container restart is out of scope for Alpha.
* **Removal ordering:** You cannot remove a container until its status appears in `status.containerStatuses`, and you cannot remove a mounted volume until its status has been reported.
* **Ecosystem assumptions:** Third-party controllers, service meshes, logging agents, and custom admission webhooks may assume `.spec.containers` and `.spec.volumes` never change after Pod creation. Audit and test cluster add-ons before enabling these feature gates.

## What's next?

SIG Node and SIG Storage are planning several follow-up improvements:

* **Hardening `pods/dynamic` for Beta:**
  * Add fail-closed admission enforcement so custom webhooks and policies matching `pods` cannot be silently bypassed through `pods/dynamic`.
  * Expose a read-only `pods/allocated` API server subresource backed by the `kubelet`'s allocated state.
  * Revisit the 10-container retention limit for removed containers and pending condition reporting for non-resize updates.
  * Explore status update coalescing for high-churn workloads.
* **Expanding dynamic volume capabilities:**
  * Support `volumeMounts` updates on existing containers (through container restart, and explore live hot-plug without restart).
  * Evaluate support for `initContainers`, sidecars, and `hostPath` volumes.
  * Add richer volume mount error reporting and metrics.
  * Follow up with separate KEPs for dynamic non-attachable PersistentVolumes (such as local PVs and FUSE/NFS CSI drivers) and cloud-attached PersistentVolumes.
* **Ecosystem integration:**
  * Work with framework authors (such as Ray, Slurm, and agent sandbox projects) and Kubernetes controller maintainers to gather feedback on dynamic Pod workflows.

## Get involved and share feedback

Both features are entering Alpha in Kubernetes v1.38, so early testing and feedback from cluster operators, platform builders, and controller authors are especially welcome!

* Read the full proposals:
  * [KEP-5972: Dynamic Containers](https://kep.k8s.io/5972)
  * [KEP-6395: Dynamic Node-Local Ephemeral Volumes](https://kep.k8s.io/6395)
* Explore related documentation:
  * [Pod Lifecycle](/docs/concepts/workloads/pods/pod-lifecycle/)
  * [Ephemeral Volumes](/docs/concepts/storage/ephemeral-volumes/)
  * [Node Declared Features](/docs/concepts/scheduling-eviction/node-declared-features/)
  * [Resize CPU and Memory Resources assigned to Containers](/docs/tasks/configure-pod-container/resize-container-resources/)
  * [Feature Gates](/docs/reference/command-line-tools-reference/feature-gates/)
* Join the discussion with the owning SIGs:
  * **SIG Node:** Slack [`#sig-node`](https://kubernetes.slack.com/messages/sig-node) · [Mailing list](https://groups.google.com/forum/#!forum/kubernetes-sig-node) · [SIG Node community](https://github.com/kubernetes/community/tree/master/sig-node)
  * **SIG Storage:** Slack [`#sig-storage`](https://kubernetes.slack.com/messages/sig-storage) · [Mailing list](https://groups.google.com/a/kubernetes.io/g/kubernetes-sig-storage) · [SIG Storage community](https://github.com/kubernetes/community/tree/master/sig-storage)
