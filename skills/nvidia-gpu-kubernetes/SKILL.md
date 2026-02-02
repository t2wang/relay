---
name: nvidia-gpu-kubernetes
description: Expert guidance on nvidia-container-toolkit and Kubernetes GPU device plugin development. This skill should be used when users work on GPU device plugins for Kubernetes, configure nvidia-container-toolkit, troubleshoot GPU container issues, implement GPU sharing strategies (MIG, time-slicing, MPS), work with CDI specifications, or develop and extend the NVIDIA k8s-device-plugin.
---

# NVIDIA GPU Kubernetes

This skill provides expert-level domain knowledge for developers working on the nvidia-container-toolkit and Kubernetes GPU device plugins. It covers the full GPU container stack from low-level driver integration to Kubernetes-level GPU scheduling, sharing, and feature discovery.

## Core Architecture

The NVIDIA GPU container stack consists of layered components:

```
Kubernetes Scheduler
       |
  k8s-device-plugin (DaemonSet)
       |  (gRPC: ListAndWatch, Allocate)
    kubelet
       |
  Container Runtime (containerd / CRI-O / Docker)
       |
  nvidia-container-runtime (OCI runtime wrapper)
       |
  ┌─── CDI Mode ───────┐  ┌─── Legacy Mode ──────────────────┐
  │ CDI spec files      │  │ nvidia-container-runtime-hook     │
  │ (/etc/cdi/*.yaml)   │  │ (OCI prestart hook)               │
  └─────────────────────┘  │          |                        │
                           │ libnvidia-container (C library)    │
                           └───────────────────────────────────┘
       |
  NVIDIA Kernel Driver + GPU Hardware
```

For full component details, consult `references/nvidia_container_toolkit.md` (search: `## Architecture and Components`).

## Device Plugin Development

### gRPC API

The device plugin implements four key gRPC methods against the kubelet:

1. **ListAndWatch** - Stream device inventory and health to the kubelet. Report each GPU with its UUID and health status (`Healthy`/`Unhealthy`). Include NUMA topology info for topology-aware scheduling.

2. **Allocate** - Called when a pod is assigned GPUs. Return the container runtime configuration: environment variables (`NVIDIA_VISIBLE_DEVICES`), device nodes, volume mounts, or CDI device references depending on the device-list-strategy.

3. **GetPreferredAllocation** - Influence device selection to optimize for NVLink/NVSwitch topology when multiple GPUs are requested.

4. **PreStartContainer** - Perform per-container setup before the container process starts (opt-in via GetDevicePluginOptions).

For the full protobuf definitions and lifecycle details, consult `references/k8s_device_plugin.md` (search: `## Kubernetes Device Plugin API`).

### Plugin Lifecycle

```
Start -> Create Unix Socket -> Register with kubelet -> Serve ListAndWatch
  |                                                          |
  |         <- kubelet calls Allocate when pod scheduled <-  |
  |                                                          |
Monitor for kubelet restart (socket deletion) -> Re-register
```

Key behaviors to implement:
- Watch for deletion of the Unix socket at `/var/lib/kubelet/device-plugins/` to detect kubelet restarts and re-register
- Report GPU health changes immediately via the ListAndWatch stream so the kubelet adjusts allocatable counts
- Handle concurrent Allocate calls safely; the kubelet may allocate GPUs for multiple pods simultaneously

### Device List Strategies

Control how allocated GPU identifiers are communicated to the container runtime:

| Strategy | Mechanism | When to use |
|----------|-----------|-------------|
| `envvar` | `NVIDIA_VISIBLE_DEVICES` env var | Legacy setups with nvidia-container-runtime-hook |
| `volume-mounts` | Volume mount paths | Alternative to envvar |
| `cdi-annotations` | CDI annotations on container | CDI-enabled runtimes, backward compatible |
| `cdi-cri` | CRI CDIDevices field | Modern CRI implementations with native CDI |

Combine strategies with comma separation: `--device-list-strategy=envvar,cdi-annotations`

For CDI details, consult `references/cdi_spec.md`.

## GPU Sharing Configuration

### Time-Slicing

Share GPUs across workloads via CUDA time-multiplexing. No hardware isolation; works on all GPU models.

```yaml
version: v1
sharing:
  timeSlicing:
    renameByDefault: true
    resources:
      - name: nvidia.com/gpu
        replicas: 10
```

When `renameByDefault: true`, the resource advertised becomes `nvidia.com/gpu.shared`. Pods request it as:

```yaml
resources:
  limits:
    nvidia.com/gpu.shared: 1
```

Limitations: no memory isolation, potential OOM if aggregate usage exceeds GPU memory, DCGM-Exporter cannot associate per-container metrics.

### Multi-Instance GPU (MIG)

Hardware-level GPU partitioning on Ampere+ GPUs (A100, A30, H100, L40). Provides memory and compute isolation.

Three strategies via `--mig-strategy`:

| Strategy | Resource names | Use case |
|----------|---------------|----------|
| `none` | `nvidia.com/gpu` | Ignore MIG, expose whole GPUs |
| `single` | `nvidia.com/gpu` | All MIG instances same profile, each counts as 1 gpu |
| `mixed` | `nvidia.com/mig-<slices>g.<mem>gb` | Multiple profiles, fine-grained allocation |

Example pod requesting a MIG slice:

```yaml
resources:
  limits:
    nvidia.com/mig-1g.5gb: 1
```

MIG and time-slicing can be combined to further subdivide MIG instances.

### MPS (Multi-Process Service)

Experimental (v0.15.0+). Space-partitioned sharing with memory and compute enforcement. Not compatible with MIG.

```yaml
version: v1
sharing:
  mps:
    renameByDefault: true
    resources:
      - name: nvidia.com/gpu
        replicas: 10
```

For the full configuration schema and deployment instructions, consult `references/k8s_device_plugin.md` (search: `## GPU Sharing Modes`).

## Container Runtime Configuration

### Setting Up for Kubernetes

For Kubernetes clusters using containerd:

```bash
sudo nvidia-ctk runtime configure --runtime=containerd
sudo systemctl restart containerd
```

For Docker-based setups:

```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### CDI Mode vs Legacy Mode

| Aspect | Legacy | CDI |
|--------|--------|-----|
| Mechanism | OCI prestart hook | CDI spec files |
| Standard | NVIDIA-specific | CNCF cross-vendor |
| Direction | Maintained | Recommended |

Generate CDI specs:

```bash
nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
nvidia-ctk cdi list
```

Configure runtime mode in `/etc/nvidia-container-runtime/config.toml`:

```toml
[nvidia-container-runtime]
mode = "cdi"   # Options: auto, legacy, cdi
```

For full runtime configuration and integration details, consult `references/nvidia_container_toolkit.md` (search: `## Container Runtime Integration`).

## Helm Deployment

Deploy the device plugin via Helm for production:

```bash
helm repo add nvdp https://nvidia.github.io/k8s-device-plugin
helm repo update

helm upgrade -i nvdp nvdp/nvidia-device-plugin \
  --namespace nvidia-device-plugin \
  --create-namespace \
  --version 0.17.1
```

Apply per-node configurations dynamically via labels:

```bash
kubectl label node <node> nvidia.com/device-plugin.config=time-sliced
```

The plugin watches label changes and reconfigures without restart.

## GPU Feature Discovery

Integrated since v0.15.0. Automatically labels nodes with GPU properties for scheduling affinity:

Key labels: `nvidia.com/gpu.product`, `nvidia.com/gpu.memory`, `nvidia.com/gpu.count`, `nvidia.com/gpu.family`, `nvidia.com/cuda.driver.major`, `nvidia.com/mig.capable`

Use in pod affinity rules:

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: nvidia.com/gpu.product
              operator: In
              values: ["Tesla-A100-SXM4-40GB"]
```

For the full label reference, consult `references/k8s_device_plugin.md` (search: `## GPU Feature Discovery`).

## Troubleshooting

### GPU Not Visible to Containers

1. Verify drivers: `nvidia-smi` on the host
2. Verify toolkit: `nvidia-ctk --version`
3. Check runtime config: inspect containerd `config.toml` or Docker `daemon.json`
4. If using CDI: `nvidia-ctk cdi list` to verify specs exist
5. Check device plugin logs: `kubectl logs -n nvidia-device-plugin -l app=nvidia-device-plugin`

### Device Plugin Not Advertising GPUs

1. Verify the DaemonSet pods are running on GPU nodes
2. Check node resources: `kubectl describe node <node> | grep nvidia`
3. Inspect plugin logs for ListAndWatch errors
4. Verify nvidia-container-runtime is the default runtime in containerd config

### MIG Configuration Issues

1. Verify MIG mode enabled: `nvidia-smi -i 0 --query-gpu=mig.mode.current --format=csv`
2. List MIG profiles: `nvidia-smi mig -lgip`
3. List active MIG instances: `nvidia-smi mig -lgi`
4. Ensure `--mig-strategy` matches the MIG configuration on the node
5. GPU reset may be required after MIG config changes

For component-specific troubleshooting, consult `references/nvidia_container_toolkit.md` (search: `## Troubleshooting`).

## Resources

This skill includes the following reference documentation:

### references/

- `nvidia_container_toolkit.md` - Architecture, components, runtime integration, CDI support, installation, and configuration for the NVIDIA Container Toolkit
- `k8s_device_plugin.md` - Device plugin API, GPU sharing modes, Helm deployment, GPU Feature Discovery, configuration options, and repository structure
- `cdi_spec.md` - Container Device Interface specification, device naming, spec format, container edits, and CDI vs legacy mode comparison
