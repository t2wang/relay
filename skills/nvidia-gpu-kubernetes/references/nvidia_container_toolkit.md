# NVIDIA Container Toolkit Reference

## Overview

The NVIDIA Container Toolkit enables building and running GPU-accelerated containers. It provides utilities to automatically configure containers to leverage NVIDIA GPUs across multiple container runtimes.

## Architecture and Components

The toolkit consists of four main components that form a layered architecture:

### libnvidia-container

The foundational C library that provides the core functionality for GPU container support. It handles:

- Discovering and enumerating NVIDIA GPUs on the host
- Creating the necessary device nodes inside the container
- Mounting GPU driver libraries into the container filesystem
- Configuring cgroup device access permissions
- Managing CUDA compatibility libraries

This library is the lowest-level component and is called by higher-level components.

### nvidia-container-runtime-hook (nvidia-container-toolkit)

An OCI runtime hook (prestart hook) that is invoked by the container runtime before the container process starts. It:

- Reads the `NVIDIA_VISIBLE_DEVICES` environment variable from the container spec
- Calls libnvidia-container to configure GPU access
- Injects necessary device nodes, driver libraries, and configuration into the container
- Supports filtering GPUs by index, UUID, or `all`

Key environment variables consumed by the hook:

| Variable | Purpose | Example |
|----------|---------|---------|
| `NVIDIA_VISIBLE_DEVICES` | Which GPUs to expose | `all`, `0,1`, UUID |
| `NVIDIA_DRIVER_CAPABILITIES` | Driver features needed | `compute,utility,graphics` |
| `NVIDIA_REQUIRE_*` | Version constraints | `cuda>=11.0` |
| `NVIDIA_DISABLE_REQUIRE` | Skip requirement checks | `true` |
| `CUDA_VERSION` | Fallback CUDA version | `11.0` |

### nvidia-container-runtime

A thin wrapper around the native container runtime (runc). Two operational modes:

**Legacy mode (default before CDI):**
1. Intercepts the OCI runtime spec
2. Injects the nvidia-container-runtime-hook as a prestart hook
3. Delegates to the actual runtime (runc)

**CDI mode (recommended for new deployments):**
1. Reads CDI specifications for NVIDIA devices
2. Modifies the OCI spec according to CDI device definitions
3. Delegates to the actual runtime without needing the hook

### nvidia-ctk CLI

Command-line utility for configuring and managing the toolkit:

```bash
# Configure a container runtime to use NVIDIA
nvidia-ctk runtime configure --runtime=docker
nvidia-ctk runtime configure --runtime=containerd
nvidia-ctk runtime configure --runtime=cri-o

# Generate CDI specifications
nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml

# List available CDI devices
nvidia-ctk cdi list
```

## Container Runtime Integration

### Docker

Configure Docker to use the NVIDIA runtime:

```bash
nvidia-ctk runtime configure --runtime=docker
systemctl restart docker
```

This modifies `/etc/docker/daemon.json` to register the `nvidia` runtime:

```json
{
  "runtimes": {
    "nvidia": {
      "path": "nvidia-container-runtime",
      "runtimeArgs": []
    }
  }
}
```

Run containers with GPU access:

```bash
docker run --runtime=nvidia --gpus all nvidia/cuda:12.0-base nvidia-smi
```

### containerd

Configure containerd (used by Kubernetes):

```bash
nvidia-ctk runtime configure --runtime=containerd
systemctl restart containerd
```

This modifies `/etc/containerd/config.toml` to register the NVIDIA runtime handler:

```toml
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia]
  runtime_type = "io.containerd.runc.v2"
  [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia.options]
    BinaryName = "nvidia-container-runtime"
```

For Kubernetes, set the default runtime:

```toml
[plugins."io.containerd.grpc.v1.cri".containerd]
  default_runtime_name = "nvidia"
```

### CRI-O

Configure CRI-O:

```bash
nvidia-ctk runtime configure --runtime=cri-o
systemctl restart crio
```

## CDI (Container Device Interface) Integration

CDI is the recommended approach for new deployments. It provides a standardized mechanism for exposing devices to containers without runtime-specific hooks.

### Generating CDI Specs

```bash
# Generate CDI spec for all GPUs
nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml

# Verify generated specs
nvidia-ctk cdi list
```

### CDI Device Names

NVIDIA CDI devices follow the pattern:

```
nvidia.com/gpu=<index>     # By GPU index
nvidia.com/gpu=<uuid>      # By GPU UUID
nvidia.com/gpu=all         # All GPUs
```

### CDI Spec Locations

Standard CDI spec search paths:
- `/etc/cdi/` (system-wide)
- `/var/run/cdi/` (runtime-generated)

## Configuration File

The toolkit configuration file is located at `/etc/nvidia-container-runtime/config.toml`:

```toml
[nvidia-container-cli]
# Path to the NVIDIA driver root
root = "/"
# Path to nvidia-container-cli binary
path = "/usr/bin/nvidia-container-cli"
# Load kernel modules if needed
load-kmods = true
# Disable ldconfig
no-cgroups = false
# GPU devices (default: all visible)
# visible-devices-as-volume-mounts = false

[nvidia-container-runtime]
# Runtime mode: auto, legacy, cdi
mode = "auto"
# Log level: debug, info, warn, error
log-level = "info"

[nvidia-container-runtime.modes.cdi]
# Default CDI device kind
default-kind = "nvidia.com/gpu"
# Spec directories
spec-dirs = ["/etc/cdi", "/var/run/cdi"]
```

### Runtime Modes

| Mode | Behavior |
|------|----------|
| `auto` | Uses CDI if CDI devices are requested, falls back to legacy |
| `legacy` | Always uses nvidia-container-runtime-hook |
| `cdi` | Always uses CDI specs; fails if no CDI spec found |

## Installation

### Package Manager (Ubuntu/Debian)

```bash
# Add NVIDIA package repository
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
  sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
```

### Package Manager (RHEL/CentOS)

```bash
curl -s -L https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo | \
  sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo

sudo yum install -y nvidia-container-toolkit
```

### Post-Install Configuration

```bash
# For Docker
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

# For Kubernetes (containerd)
sudo nvidia-ctk runtime configure --runtime=containerd
sudo systemctl restart containerd
```

## Troubleshooting

### Common Issues

**Container cannot access GPU:**
- Verify NVIDIA drivers are loaded: `nvidia-smi`
- Check toolkit installation: `nvidia-ctk --version`
- Verify runtime configuration: inspect daemon.json or config.toml
- Check CDI specs if using CDI mode: `nvidia-ctk cdi list`

**Permission errors:**
- Ensure proper cgroup configuration
- Check device node permissions under `/dev/nvidia*`
- Verify the container runtime has permission to access GPU devices

**Driver version mismatch:**
- The toolkit requires NVIDIA drivers >= 384.81
- CUDA container images have minimum driver version requirements
- Use `NVIDIA_REQUIRE_CUDA` to enforce version constraints

### Debug Logging

Enable debug logging in `/etc/nvidia-container-runtime/config.toml`:

```toml
[nvidia-container-runtime]
log-level = "debug"
```

Check logs:
- Docker: `journalctl -u docker`
- containerd: `journalctl -u containerd`
- The hook logs to stderr, captured by the container runtime
