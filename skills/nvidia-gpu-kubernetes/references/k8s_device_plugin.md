# Kubernetes GPU Device Plugin Reference

## Overview

The NVIDIA Kubernetes device plugin (`k8s-device-plugin`) is a DaemonSet that implements the Kubernetes device plugin API to manage NVIDIA GPU resources on cluster nodes. It performs three primary functions:

1. Exposes the count of GPUs on each node to the Kubernetes scheduler
2. Monitors GPU health and reports unhealthy devices
3. Enables containers to run with GPU access through the device plugin Allocate flow

As of v0.15.0, GPU Feature Discovery (GFD) is also integrated into the same repository.

## Kubernetes Device Plugin API

The device plugin framework uses gRPC to communicate between the kubelet and device plugins.

### Registration

A device plugin registers itself with the kubelet via a Registration gRPC service:

```protobuf
service Registration {
  rpc Register(RegisterRequest) returns (Empty) {}
}

message RegisterRequest {
  string version = 1;          // Device plugin API version (e.g., "v1beta1")
  string endpoint = 2;         // Unix socket name (e.g., "nvidia.sock")
  string resource_name = 3;    // Resource name (e.g., "nvidia.com/gpu")
  DevicePluginOptions options = 4;
}
```

The plugin creates a Unix socket at `/var/lib/kubelet/device-plugins/<socket-name>` and calls the kubelet's Registration service at `/var/lib/kubelet/device-plugins/kubelet.sock`.

### DevicePlugin Service

After registration, the kubelet communicates with the plugin through these gRPC methods:

```protobuf
service DevicePlugin {
  rpc GetDevicePluginOptions(Empty) returns (DevicePluginOptions) {}
  rpc ListAndWatch(Empty) returns (stream ListAndWatchResponse) {}
  rpc Allocate(AllocateRequest) returns (AllocateResponse) {}
  rpc GetPreferredAllocation(PreferredAllocationRequest) returns (PreferredAllocationResponse) {}
  rpc PreStartContainer(PreStartContainerRequest) returns (PreStartContainerResponse) {}
}
```

#### ListAndWatch

Streams the list of available devices and their health status to the kubelet:

```protobuf
message ListAndWatchResponse {
  repeated Device devices = 1;
}

message Device {
  string ID = 1;             // Unique device identifier (UUID)
  string health = 2;         // "Healthy" or "Unhealthy"
  TopologyInfo topology = 3; // NUMA node affinity
}
```

The kubelet uses this information to:
- Advertise GPU resources to the API server via node status updates
- Track which devices are healthy and allocatable
- Make topology-aware scheduling decisions

#### Allocate

Called by the kubelet when a container requests GPU resources:

```protobuf
message AllocateRequest {
  repeated ContainerAllocateRequest container_requests = 1;
}

message ContainerAllocateRequest {
  repeated string devicesIDs = 1;  // Device UUIDs to allocate
}

message AllocateResponse {
  repeated ContainerAllocateResponse container_responses = 1;
}

message ContainerAllocateResponse {
  map<string, string> envs = 1;           // Environment variables
  repeated Mount mounts = 2;               // Volume mounts
  repeated DeviceSpec devices = 3;         // Device nodes
  repeated CDIDevice cdi_devices = 4;      // CDI device references
}
```

The NVIDIA device plugin's Allocate response typically includes:
- `NVIDIA_VISIBLE_DEVICES` environment variable set to allocated GPU UUIDs
- Device nodes for `/dev/nvidia*` (when using passDeviceSpecs)
- CDI device annotations (when using CDI-based device list strategy)

#### GetPreferredAllocation

Allows the plugin to influence which specific devices are allocated when multiple are available. For NVIDIA GPUs, this optimizes for NVLink topology by preferring GPUs with direct high-bandwidth interconnects.

#### PreStartContainer

Called before each container starts (if opted in via GetDevicePluginOptions). Enables last-minute device preparation.

### Plugin Lifecycle

1. Plugin starts and creates a Unix socket under `/var/lib/kubelet/device-plugins/`
2. Plugin registers with kubelet via Registration service
3. Plugin serves ListAndWatch, streaming device list and health updates
4. Kubelet advertises resources to API server in node status
5. Scheduler assigns pods requesting `nvidia.com/gpu` to appropriate nodes
6. Kubelet calls Allocate when creating containers that need GPUs
7. Plugin returns environment variables, mounts, and device specs
8. Container runtime configures the container with GPU access

### Failure and Restart Handling

- If a GPU becomes unhealthy, the plugin reports it via ListAndWatch stream
- Kubelet decreases the allocatable count for that resource
- On kubelet restart, existing Unix sockets under `/var/lib/kubelet/device-plugins/` are cleaned up
- The plugin detects socket deletion and re-registers with the new kubelet instance
- Pods already running continue to have GPU access; only new scheduling is affected

## NVIDIA k8s-device-plugin Configuration

### Configuration Methods (priority order)

1. **Command-line flags** (highest priority)
2. **Environment variables**
3. **Configuration file** (lowest priority)

### Core Configuration Options

| Flag | Environment Variable | Default | Description |
|------|---------------------|---------|-------------|
| `--mig-strategy` | `MIG_STRATEGY` | `none` | MIG device strategy: `none`, `single`, `mixed` |
| `--fail-on-init-error` | `FAIL_ON_INIT_ERROR` | `true` | Fail if initialization errors occur |
| `--nvidia-driver-root` | `NVIDIA_DRIVER_ROOT` | `/` | Path to root of NVIDIA driver installation |
| `--pass-device-specs` | `PASS_DEVICE_SPECS` | `false` | Pass device specs to container runtime |
| `--device-list-strategy` | `DEVICE_LIST_STRATEGY` | `envvar` | How to pass device list to runtime |
| `--device-id-strategy` | `DEVICE_ID_STRATEGY` | `uuid` | Device identifier format |
| `--gds-enabled` | `GDS_ENABLED` | `false` | Enable GPUDirect Storage support |
| `--mofed-enabled` | `MOFED_ENABLED` | `false` | Enable GPUDirect RDMA (Mellanox) support |

### Configuration File Format

```yaml
version: v1
flags:
  migStrategy: "none"
  failOnInitError: true
  nvidiaDriverRoot: "/"
  plugin:
    passDeviceSpecs: false
    deviceListStrategy: "envvar"
    deviceIDStrategy: "uuid"
  gds:
    enabled: false
  mofed:
    enabled: false
```

### Device List Strategies

| Strategy | Description |
|----------|-------------|
| `envvar` | Sets `NVIDIA_VISIBLE_DEVICES` env var (default, relies on nvidia-container-runtime-hook) |
| `volume-mounts` | Passes device list via volume mounts |
| `cdi-annotations` | Uses CDI annotations in container spec |
| `cdi-cri` | Uses CRI CDIDevices field for device injection |

Multiple strategies can be combined: `--device-list-strategy=envvar,cdi-annotations`

## GPU Sharing Modes

### Time-Slicing

Enables multiple workloads to share a GPU through CUDA time-slicing (round-robin scheduling):

```yaml
version: v1
sharing:
  timeSlicing:
    renameByDefault: true
    failRequestsGreaterThanOne: false
    resources:
      - name: nvidia.com/gpu
        replicas: 10
```

**Characteristics:**
- No memory isolation between workloads
- No fault isolation between workloads
- Works on all NVIDIA GPUs
- CUDA processes are time-multiplexed on GPU cores
- Risk of OOM if combined memory usage exceeds GPU memory
- When `renameByDefault: true`, resource becomes `nvidia.com/gpu.shared`

**Node labels applied:** `nvidia.com/<resource-name>.replicas = <count>`

### Multi-Instance GPU (MIG)

Hardware-level GPU partitioning available on Ampere+ GPUs (A100, A30, H100, L40):

```yaml
version: v1
flags:
  migStrategy: "mixed"    # or "single"
```

**MIG Strategies:**

| Strategy | Behavior | Resource names |
|----------|----------|----------------|
| `none` | MIG devices ignored | `nvidia.com/gpu` only |
| `single` | All MIG devices same profile | `nvidia.com/gpu` (each MIG = 1 gpu) |
| `mixed` | Multiple MIG profiles | `nvidia.com/mig-<slices>g.<memory>gb` |

**MIG resource name examples:**
- `nvidia.com/mig-1g.5gb` - 1 GPU slice, 5GB memory
- `nvidia.com/mig-2g.10gb` - 2 GPU slices, 10GB memory
- `nvidia.com/mig-3g.20gb` - 3 GPU slices, 20GB memory
- `nvidia.com/mig-7g.40gb` - 7 GPU slices, 40GB memory (full A100-40GB)

**Characteristics:**
- Hardware-level memory and compute isolation
- Up to 7 instances per GPU (profile-dependent)
- Requires GPU reset to change MIG configuration
- Only supported on specific GPU models

### CUDA Multi-Process Service (MPS)

Space-partitioned GPU sharing with resource enforcement (experimental as of v0.15.0):

```yaml
version: v1
sharing:
  mps:
    renameByDefault: true
    failRequestsGreaterThanOne: false
    resources:
      - name: nvidia.com/gpu
        replicas: 10
```

**Characteristics:**
- Memory and compute capacity distributed equally among partitions
- Better concurrent execution than time-slicing for compatible workloads
- Not compatible with MIG-enabled devices
- Experimental; not recommended for production

### Combining MIG and Time-Slicing

MIG instances can be further shared using time-slicing:

```yaml
version: v1
flags:
  migStrategy: "mixed"
sharing:
  timeSlicing:
    resources:
      - name: nvidia.com/mig-1g.5gb
        replicas: 4
```

## Deployment

### Prerequisites

- NVIDIA drivers >= 384.81
- nvidia-container-toolkit >= 1.7.0 (>= 1.11.0 for Tegra)
- nvidia-container-runtime configured as default container runtime
- Kubernetes >= 1.10

### Helm Deployment (Recommended for Production)

```bash
# Add NVIDIA Helm repository
helm repo add nvdp https://nvidia.github.io/k8s-device-plugin
helm repo update

# Install with default configuration
helm upgrade -i nvdp nvdp/nvidia-device-plugin \
  --namespace nvidia-device-plugin \
  --create-namespace \
  --version 0.17.1

# Install with time-slicing ConfigMap
helm upgrade -i nvdp nvdp/nvidia-device-plugin \
  --namespace nvidia-device-plugin \
  --create-namespace \
  --version 0.17.1 \
  --set config.default=any \
  --set-file config.map.any=time-slicing-config.yaml
```

### ConfigMap-Based Configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nvidia-device-plugin-configs
  namespace: nvidia-device-plugin
data:
  default: |
    version: v1
    flags:
      migStrategy: "none"
  time-sliced: |
    version: v1
    sharing:
      timeSlicing:
        resources:
          - name: nvidia.com/gpu
            replicas: 4
  mig-mixed: |
    version: v1
    flags:
      migStrategy: "mixed"
```

Apply configurations per-node using labels:

```bash
# Apply a specific config to a node
kubectl label node <node-name> nvidia.com/device-plugin.config=time-sliced

# The plugin watches for label changes and reconfigures dynamically
```

### Static Deployment (Demo Only)

```bash
kubectl create -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.17.1/deployments/static/nvidia-device-plugin.yml
```

### Pod GPU Request Pattern

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod
spec:
  restartPolicy: Never
  containers:
    - name: gpu-container
      image: nvidia/cuda:12.0-base
      command: ["nvidia-smi"]
      resources:
        limits:
          nvidia.com/gpu: 1
  tolerations:
    - key: nvidia.com/gpu
      operator: Exists
      effect: NoSchedule
```

For MIG devices:

```yaml
resources:
  limits:
    nvidia.com/mig-1g.5gb: 1
```

For time-sliced GPUs (when renameByDefault is true):

```yaml
resources:
  limits:
    nvidia.com/gpu.shared: 1
```

## GPU Feature Discovery (GFD)

Integrated into the device plugin repository since v0.15.0. Automatically labels nodes with GPU properties:

**Common labels generated:**

| Label | Example Value | Description |
|-------|---------------|-------------|
| `nvidia.com/gpu.product` | `Tesla-V100-SXM2-16GB` | GPU model name |
| `nvidia.com/gpu.memory` | `16384` | GPU memory in MB |
| `nvidia.com/gpu.count` | `8` | Number of GPUs |
| `nvidia.com/gpu.family` | `volta` | GPU architecture family |
| `nvidia.com/gpu.compute.major` | `7` | Compute capability major |
| `nvidia.com/gpu.compute.minor` | `0` | Compute capability minor |
| `nvidia.com/cuda.driver.major` | `535` | Driver major version |
| `nvidia.com/cuda.runtime.major` | `12` | CUDA runtime major version |
| `nvidia.com/mig.capable` | `true` | MIG support |
| `nvidia.com/gpu.replicas` | `4` | Time-slicing replica count |

Use these labels for node affinity rules:

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: nvidia.com/gpu.product
              operator: In
              values:
                - Tesla-V100-SXM2-16GB
                - Tesla-A100-SXM4-40GB
```

## Repository Structure

```
k8s-device-plugin/
├── cmd/                    # Binary entry points
│   └── nvidia-device-plugin/
├── internal/               # Core plugin logic
│   ├── plugin/             # Device plugin server implementation
│   ├── rm/                 # Resource manager
│   └── lm/                 # Label manager (GFD)
├── api/                    # API types and configuration
│   └── config/
├── deployments/            # Kubernetes manifests
│   ├── static/             # Static YAML manifests
│   └── helm/               # Helm chart
│       └── nvidia-device-plugin/
├── tests/                  # Integration and e2e tests
├── hack/                   # Build and development scripts
├── versions.mk             # Dependency version management
└── Makefile                # Build targets
```

## Building from Source

```bash
# Clone the repository
git clone https://github.com/NVIDIA/k8s-device-plugin.git
cd k8s-device-plugin

# Build the binary
make build

# Build container image
make docker-build

# Run tests
make test

# Build and push image
make docker-push IMAGE=<registry>/<image>:<tag>
```
