---
layout: blog
title: "Kubernetes v1.38: Dynamic Pods (Alpha)"
draft: true
slug: kubernetes-v1-38-dynamic-pods-alpha
author: >
  Natasha Sarkar (Google),
  Tim Allclair (Google)
---

For most of Kubernetes's history, most of a Pod's specification—including its container list and volume list—has been frozen the moment the Pod was created. Recent releases have begun relaxing that rigidity, with [In-Place Pod Resize](/blog/2025/12/19/kubernetes-v1-35-in-place-pod-resize-ga/) graduating to stable in v1.35 and [In-Place Pod Restart](/blog/2026/01/02/kubernetes-v1-35-restart-all-containers/) arriving in alpha.

**Dynamic Pods** is an ongoing Kubernetes effort centered on making more fields in `PodSpec` mutable after Pod creation, turning Pods into flexible, reusable execution environments. This post introduces the first two complementary **alpha** features in Kubernetes v1.38 built around a new **`pods/dynamic`** subresource:

* **Dynamic Containers** ([KEP-5972](https://kep.k8s.io/5972), behind the `DynamicContainers` feature gate): Add, remove, and reorder main containers (`.spec.containers`) in a running Pod without recreating the Pod.
* **Dynamic Node-Local Ephemeral Volumes** ([KEP-6395](https://kep.k8s.io/6395), behind the `DynamicNodeLocalEphemeralVolumes` feature gate): Add, remove, and reorder node-local ephemeral volumes (`emptyDir`, `configMap`, `secret`, `projected`, and OCI `image`) in `.spec.volumes` on a running Pod.

Both feature gates are disabled by default in v1.38 and can be enabled independently or together. When paired, a single atomic update to `pods/dynamic` can spin up a new workload container alongside the task-specific configuration, credentials, OCI artifacts, or scratch storage it needs—and tear both down cleanly when the task finishes—without disrupting other containers in the Pod.

## Why dynamic containers and volumes?

Modern AI, batch, and agentic workloads increasingly run short-lived or heterogeneous tasks that demand sub-second startup times. When `.spec.containers` and `.spec.volumes` are strictly immutable, every task transition or container swap forces platforms into one of two bad trade-offs:

* **Recreate the entire Pod:** Paying the full latency penalty of scheduling, sandbox and CNI network initialization, device setup, and init containers for every task—often turning sub-second tasks into multi-second or multi-minute waits.
* **Work around Kubernetes primitives:** Pre-provisioning oversized lists of speculative volumes, multiplexing unrelated workloads inside a single container, or managing raw `hostPath` subdirectories out-of-band in ways that bypass Kubernetes authorization, quotas, and lifecycle tracking.

Dynamic Containers and Dynamic Node-Local Ephemeral Volumes provide Kubernetes-native building blocks for several key patterns:

* **Pre-warmed pools for agentic and interactive sandboxes:** Pre-schedule warm Pods with initialized sandboxes, networking, devices, and init-container setup already complete. When an agent or user requests a tool execution environment, launch a dynamic container with its own `emptyDir` workspace, `projected` credentials, `configMap` inputs, or OCI `image` volume inside the warm Pod—and clean them up once the task completes.
* **Hierarchical (two-tier) scheduling:** Frameworks such as Ray, Slurm, and custom batch runners can let Kubernetes act as the macro-scheduler that places Pods and enforces a resource envelope, while the framework controller adds and removes task containers and ephemeral task volumes inside that Pod without re-invoking kube-scheduler for every task.
* **Non-disruptive in-place container upgrades:** Swap out a running main container (such as a proxy or telemetry container running in `.spec.containers`) using a blue-green rollout inside the Pod—starting the updated container with a fresh `configMap` or `secret` volume before removing the old one.
* **On-demand volumes for debugging:** Even if you enable only `DynamicNodeLocalEphemeralVolumes` without `DynamicContainers`, you can add a node-local volume to a running Pod via `pods/dynamic` and mount it into a newly created ephemeral container via `pods/ephemeralcontainers`.

> **Why not expand ephemeral containers instead?**
> [Ephemeral containers](/docs/concepts/workloads/pods/ephemeral-containers/) are designed specifically for interactive troubleshooting (`kubectl debug`): they cannot be restarted or removed, cannot declare resource requests/limits, ports, or probes, are excluded from Pod phase and readiness calculations, and live behind the `pods/ephemeralcontainers` RBAC boundary. Dynamic containers are full-fledged main workload containers governed by Pod readiness, QoS, resource quotas, and lifecycle management, isolated behind a dedicated `pods/dynamic` authorization boundary.

## Introducing the `pods/dynamic` subresource

To protect existing controllers and cluster invariants, standard updates to the main `pods` endpoint (as well as `pods/resize`) continue to keep `.spec.containers` and `.spec.volumes` structurally immutable.

Enabling either `DynamicContainers` or `DynamicNodeLocalEphemeralVolumes` exposes the **`pods/dynamic`** subresource. Updates and patches sent to `pods/dynamic` permit everything allowed on `/pods` and `pods/resize` (such as container image updates, CPU/memory resizes, and `terminationGracePeriodSeconds`), plus:

* **With `DynamicContainers` enabled:** Adding, removing, and reordering main containers in `.spec.containers`. Multiple containers can be added and removed in a single request.
* **With `DynamicNodeLocalEphemeralVolumes` enabled:** Adding, removing, and reordering supported node-local ephemeral volumes in `.spec.volumes`:
  * `emptyDir` (both disk-backed and memory-backed `tmpfs`)
  * `configMap`
  * `secret`
  * `projected` (including `configMap`, `secret`, `downwardAPI`, `serviceAccountToken`, `clusterTrustBundle`, and `podCertificate` projections)
  * OCI `image` volumes

In Kubernetes v1.38 alpha, `volumeMounts` on already-existing containers remain immutable. Dynamically added volumes can be mounted by newly added main containers (in the same or a subsequent `pods/dynamic` request) or by newly created ephemeral containers (via `pods/ephemeralcontainers`). A volume can be removed from `.spec.volumes` once no remaining container in the Pod spec references it—including in the same atomic `pods/dynamic` request that removes the container mounting it.

### Access control and safety switches

Because mutating a running Pod's containers or volumes changes the code and data executing inside it, `pods/dynamic` is locked down by default:

* **Explicit RBAC required:** The default `admin`, `edit`, and `view` ClusterRoles do **not** grant access to `pods/dynamic`. Cluster administrators must explicitly grant `update` or `patch` permissions on `pods/dynamic` to authorized users or controllers.
* **Static API server kill switch:** Kubernetes v1.38 also introduces the `--disable-pod-subresources` flag on `kube-apiserver`, allowing operators to statically disable optional Pod subresources (such as `--disable-pod-subresources=dynamic`) if they want to prevent their use cluster-wide.

## Walkthrough: running a dynamic container with dynamic volumes

The following walkthrough demonstrates adding a task container together with a `configMap` volume and an `emptyDir` scratch volume to a running Pod, observing their status, and removing them cleanly—all while the Pod's original container keeps running untouched.

### 1. Create a ConfigMap and a warm Pod

First, create a `ConfigMap` for the upcoming task and a running Pod. Note that the Pod's initial container specifies CPU and memory requests (giving the Pod `Burstable` QoS) so that dynamically added containers can also declare requests without changing the Pod's [QoS class](/docs/concepts/workloads/pods/pod-qos/).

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

Check the Pod's status with `kubectl get pod warm-worker -o yaml`. You will see:

* **`status.volumeStatuses`:** Each active node-local ephemeral volume reports its host preparation phase via `hostPhase` (`Pending`, `HostMounted`, or `Unmounting`). Once prepared on the node, both `task-config` and `task-scratch` report `hostPhase: HostMounted`.
* **`status.containerStatuses`:** `runner` continues running with `restartCount: 0`, while `task-1` is `Running` with its active `volumeMounts` populated.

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

Once the kubelet allocates the update:

1. `task-1` is gracefully terminated, its `volumeMounts` status is cleared, and its status transitions to `Terminated`.
2. `task-config` and `task-scratch` report `hostPhase: Unmounting` while the kubelet waits for `task-1` to exit and tears down the host mount directories, then are pruned from `status.volumeStatuses` once host cleanup finishes.
3. `runner` remains uninterrupted throughout.

Even after `task-1` has been removed from `.spec.containers`, its `Terminated` status and logs remain available until pruned or garbage-collected:

```shell
kubectl logs warm-worker -c task-1
```

```console
Summarize quarterly metrics
```

## How it works under the hood

Dynamic Containers and Dynamic Node-Local Ephemeral Volumes extend the kubelet's allocation, runtime, and volume management pipelines while preserving core Kubernetes stability guarantees.

### Atomic two-stage allocation and actuation

Building on the two-stage model introduced by In-Place Pod Resize, the kubelet separates **allocation** (node-local admission and checkpointing) from **actuation** (creating/stopping containers and mounting/unmounting volumes).

Every mutation in a `pods/dynamic` update—adding or removing containers, adding or removing volumes, resizing CPU/memory, and (when `DynamicContainers` is enabled) updating container images—is allocated **atomically**:

* **All-or-nothing admission:** If you combine adding a container, removing another container, updating an image, and resizing CPU beyond the node's currently available capacity, *none* of those changes are actuated until the entire update fits.
* **Pending feedback:** Newly added containers that have not yet been allocated report `Waiting` with reason `Unallocated` in `status.containerStatuses`, and the kubelet surfaces the block through the `PodResizePending` condition (`Deferred` for temporary resource shortages or `Infeasible` for unsupported node constraints).
* **Readiness isolation while unallocated:** Containers in the `Waiting/Unallocated` state are excluded from `ContainersReady` and `Ready` calculations so an unallocated addition does not pull a healthy Pod out of Service endpoints. Once the container is allocated and begins starting, standard startup and readiness rules apply.
* **Crash resilience:** Both allocated and actuated container and volume states are checkpointed on disk, allowing kubelet restarts to recover running dynamic containers and volumes without spurious container restarts.

Note one subtle behavioral change when `DynamicContainers` is enabled: container image updates are gated on atomic allocation just like resource changes. If a Pod has a deferred resize pending alongside an image update, the kubelet waits to restart the container with the new image until the whole allocation succeeds.

### Per-container volume readiness and safe teardown

During initial Pod startup, the kubelet waits for all initial volumes to be prepared on the host before starting containers. For dynamically added volumes on an already-running Pod, blocking the entire Pod would let a single missing `ConfigMap` or slow OCI `image` pull stall unrelated containers.

Instead, when `DynamicNodeLocalEphemeralVolumes` is enabled:

* **Asynchronous host preparation:** After the kubelet admits a dynamic update into its allocated Pod state, the Volume Manager prepares newly referenced node-local volumes asynchronously on the host (`Pending` → `HostMounted`). Volumes added to `.spec.volumes` without any container referencing them are not mounted on the host and do not emit `Pending` entries in `status.volumeStatuses` until mounted.
* **Per-container start deferral:** The container runtime checks whether a container's required volumes are ready on the host before starting that specific container. If a referenced `ConfigMap` does not exist yet or an OCI `image` volume fails to pull, only the container mounting that volume waits—existing containers keep running untouched, and once the `ConfigMap` is created or the pull succeeds, the waiting container starts automatically.
* **Ordered teardown and cleanup:** When a volume is removed from `.spec.volumes` (together with its referencing container), the kubelet stops the removed container first, cleans up any container `subPath` bind mounts, and only then removes the volume from the Volume Manager's desired state to tear down the host mount (`Unmounting` → removed from `status.volumeStatuses`). Volume stats calculation also tracks added and removed volumes so ephemeral storage accounting stays accurate, and dynamically added or removed `projected` `podCertificate` volumes are reconciled automatically.

### Container termination, logs, and resource accounting

When a container is removed from `.spec.containers` and the update is allocated:

* **Probes and termination:** The kubelet immediately stops the removed container's liveness, readiness, and startup probes and terminates it gracefully (honoring `terminationGracePeriodSeconds`). Removed containers are never restarted.
* **Resource and phase accounting:** While a removed container is still terminating, it continues to count toward the Pod's resource usage (for scheduling and `ResourceQuota`) and prevents the Pod from entering a terminal phase prematurely.
* **Bounded history and logs:** After termination, the kubelet retains the runtime containers and `status.containerStatuses` entries for up to the **10** most recently removed containers per Pod (pruning the oldest beyond 10, or earlier via container garbage collection). While a removed container's status is retained, `pods/log` (`kubectl logs`) continues to serve its logs, whereas `exec`, `attach`, and `port-forward` remain restricted to containers currently in `.spec.containers`.
* **Name reuse protection:** Because the kubelet tracks containers and volumes by name, API validation prevents reusing a removed container's name while its status still appears in `status.containerStatuses`, and prevents reusing a removed volume's name while it still appears in `status.volumeStatuses` or any non-terminated container's `status.containerStatuses[*].volumeMounts`.

### Admission, authorization, and version skew

* **Built-in admission plugins:** First-party admission controllers—including `PodSecurity`, `LimitRanger`, `ResourceQuota`, `PodResizeValidator`, `ServiceAccount` (which mounts the Pod's existing token volume into newly added containers and enforces `kubernetes.io/enforce-mountable-secrets` on dynamically added `Secret` volumes), `AlwaysPullImages` (enforcing `PullAlways` on newly added containers and OCI `image` volumes), and `ImagePolicyWebhook`—all evaluate `pods/dynamic` updates.
* **Dynamic Node Authorizer updates:** The [Node Authorizer](/docs/reference/access-authn-authz/node/) updates its authorization graph whenever main containers or volumes are added or removed, granting the kubelet access to newly referenced `Secret` and `ConfigMap` objects (via volumes, `env`, or `envFrom`) and revoking access once they are removed.
* **Version skew safety:** Both features integrate with [Node Declared Features](/docs/concepts/scheduling-eviction/node-declared-features/). Nodes with the gates enabled advertise `DynamicContainers` and/or `DynamicNodeLocalEphemeralVolumes` in `.status.declaredFeatures`, and the API server rejects dynamic mutations targeting Pods running on nodes that do not declare the required feature.
* **Custom webhooks and admission policies in Alpha:** Automatic fail-closed enforcement for third-party admission webhooks and `ValidatingAdmissionPolicy` / `MutatingAdmissionPolicy` resources is not yet implemented in v1.38. Before granting access to `pods/dynamic` on a cluster that enforces Pod policies through custom webhooks or admission policies, make sure those rules also match `UPDATE` requests on `pods/dynamic`.

## Prerequisites and getting started

To experiment with these alpha features in Kubernetes v1.38:

1. **Enable the feature gates** on both `kube-apiserver` and `kubelet`:
   * `DynamicContainers=true` (requires `InPlacePodLevelResourcesVerticalScaling` and `NodeDeclaredFeatures`, both enabled by default in v1.38)
   * `DynamicNodeLocalEphemeralVolumes=true` (requires `NodeDeclaredFeatures`; can be enabled with or without `DynamicContainers`)
2. **Grant explicit RBAC permissions** to users or controllers that should mutate running Pods via `pods/dynamic`:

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

If you want to inspect the kubelet's locally allocated Pod specification directly on a node (for example, while debugging a deferred dynamic update), the kubelet also offers an alpha `/allocatedPods` HTTP endpoint behind the `KubeletAllocatedPodsEndpoint` feature gate.

## Current limitations (Alpha)

Both features are intentionally scoped for their initial alpha release in v1.38. Keep the following constraints in mind:

* **Pod lifecycle and platform:** Dynamic container and volume updates are only allowed while the Pod is in the `Running` phase, has `PodInitialized=True` (all init containers have completed), and is not terminating (`deletionTimestamp` is unset). Static (mirror) Pods and Windows Pods are not supported.
* **Main containers only:** Only `.spec.containers` can be added, removed, or reordered—`initContainers` (including restartable sidecar containers) cannot be modified. A Pod must retain at least one main container.
* **Container security and resource constraints:**
  * Dynamically added containers cannot set `securityContext.privileged: true`, `securityContext.cgroupOptions`, or `ports[*].hostPort`.
  * Added and removed containers can only declare `cpu` and `memory` resources (matching the resources supported by in-place resize), and adding or removing containers cannot change the Pod's QoS class.
  * Adding or removing containers is rejected as `Infeasible` by the kubelet if swap is enabled for the container, or on `Guaranteed` Pods with exclusive CPU/memory allocation policies (including Pod-level exclusive resource managers).
* **Volume scope and mount mutability:**
  * Only `emptyDir`, `configMap`, `secret`, `projected`, and OCI `image` volumes are supported. `PersistentVolumeClaim`, CSI, and `hostPath` volumes are not supported in alpha.
  * `volumeMounts` on existing containers remain immutable in v1.38 alpha; dynamically added volumes can only be mounted by newly added dynamic containers or ephemeral containers. Live hot-plugging volumes into already-running containers without a container restart is out of scope for alpha.
* **Removal ordering:** A container cannot be removed until its status has been reported in `status.containerStatuses`, and a mounted volume cannot be removed until its status has been reported.
* **Ecosystem assumptions:** Third-party controllers, service meshes, logging agents, and custom admission webhooks may assume `.spec.containers` and `.spec.volumes` never change after Pod creation. Audit and test cluster add-ons before enabling these feature gates.

## What's next?

Dynamic Containers and Dynamic Node-Local Ephemeral Volumes are foundational building blocks, and substantial follow-up work is already planned across SIG Node and SIG Storage:

* **Hardening `pods/dynamic` for Beta:** Adding fail-closed admission enforcement so custom webhooks and policies matching `pods` cannot be silently bypassed via `pods/dynamic`, exposing a read-only `pods/allocated` API server subresource backed by the kubelet's allocated state, revisiting the removed-container retention limit (`10`) and pending condition reporting for non-resize updates, and exploring status update coalescing for high-churn workloads.
* **Expanding dynamic volume capabilities:** Supporting `volumeMounts` updates on existing containers (via container restart and exploring live hot-plug without restart), evaluating support for `initContainers` / sidecars and `hostPath` volumes, adding richer volume mount error reporting and metrics, and following up with separate KEPs for dynamic non-attachable PersistentVolumes (such as local PVs and FUSE/NFS CSI drivers) and cloud-attached PersistentVolumes.
* **Ecosystem integration:** Collaborating with framework authors (such as Ray, Slurm, and agent sandbox projects) and Kubernetes controller maintainers to gather real-world feedback on dynamic Pod workflows.

## Get involved and share feedback

Because both features are entering alpha in Kubernetes v1.38, early experimentation and feedback from cluster operators, platform builders, and controller authors are especially valuable!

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
