# Container Device Interface (CDI) Specification Reference

## Overview

The Container Device Interface (CDI) is a standardized mechanism that allows container runtimes to support third-party devices without runtime-specific modifications. It describes how to make devices available inside containers, following a vendor-driven model similar to the Container Network Interface (CNI).

CDI addresses the fact that third-party devices often require more than just device node exposure; they may need kernel modules, host library mounts, specific environment variables, or particular procfs paths. Rather than hardcoding device support into runtimes, CDI lets vendors describe these requirements in JSON/YAML specification files.

## CDI Device Naming Convention

CDI devices use a fully qualified name format:

```
<vendor>.<class>/<device-name>
```

**Components:**
- `vendor.class` - DNS subdomain prefix (up to 253 characters) identifying the vendor and device class
- `device-name` - Up to 63 characters, alphanumeric with dashes, underscores, and dots

**NVIDIA examples:**
- `nvidia.com/gpu=0` - GPU at index 0
- `nvidia.com/gpu=GPU-<uuid>` - GPU by UUID
- `nvidia.com/gpu=all` - All GPUs

## CDI Specification File Format

CDI specs are JSON or YAML files placed in well-known locations.

### Spec Search Paths

- `/etc/cdi/` - System-wide vendor specifications
- `/var/run/cdi/` - Runtime-generated specifications

### File Naming

Spec files follow the pattern: `<vendor>.<class>.yaml` or `<vendor>.<class>.json`

For NVIDIA: `nvidia.com.yaml` or `nvidia.com.json`

### Spec Structure

```yaml
cdiVersion: "0.6.0"
kind: "nvidia.com/gpu"
devices:
  - name: "0"
    containerEdits:
      deviceNodes:
        - path: /dev/nvidia0
          hostPath: /dev/nvidia0
      mounts:
        - hostPath: /usr/lib/x86_64-linux-gnu/libnvidia-ml.so.1
          containerPath: /usr/lib/x86_64-linux-gnu/libnvidia-ml.so.1
          options: ["ro", "nosuid", "nodev"]
      env:
        - NVIDIA_VISIBLE_DEVICES=0
  - name: "1"
    containerEdits:
      deviceNodes:
        - path: /dev/nvidia1
          hostPath: /dev/nvidia1
containerEdits:
  # Common edits applied whenever ANY device from this spec is requested
  deviceNodes:
    - path: /dev/nvidiactl
      hostPath: /dev/nvidiactl
    - path: /dev/nvidia-uvm
      hostPath: /dev/nvidia-uvm
    - path: /dev/nvidia-uvm-tools
      hostPath: /dev/nvidia-uvm-tools
  mounts:
    - hostPath: /usr/lib/x86_64-linux-gnu/libcuda.so.1
      containerPath: /usr/lib/x86_64-linux-gnu/libcuda.so.1
      options: ["ro", "nosuid", "nodev"]
  hooks:
    - hookName: createContainer
      path: /usr/bin/nvidia-ctk
      args: ["nvidia-ctk", "hook", "update-ldcache"]
```

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `cdiVersion` | string | Semantic version of the CDI spec |
| `kind` | string | Vendor identifier (`vendor.class/type`) |
| `devices` | array | List of available devices |

### Container Edits

The `containerEdits` field describes modifications to the OCI container specification:

| Edit Type | Description |
|-----------|-------------|
| `env` | Environment variables to inject into the container |
| `deviceNodes` | Device files to create inside the container (path, permissions, ownership) |
| `mounts` | Host paths to bind-mount into the container |
| `hooks` | Executable scripts for container lifecycle stages (createRuntime, createContainer, startContainer, poststart, poststop) |
| `intelRdt` | Linux resctrl resource allocation settings |
| `additionalGIDs` | Supplementary group IDs for the container process |

### Two Levels of Container Edits

1. **Device-level edits** (`devices[].containerEdits`): Applied only when that specific device is requested
2. **Spec-level edits** (`containerEdits` at top level): Applied when ANY device from this spec is requested - used for common dependencies like control devices and shared libraries

## CDI Workflow in Container Runtimes

When a user requests a CDI device:

1. The container runtime receives a device request (e.g., `--device nvidia.com/gpu=0`)
2. The runtime searches CDI spec files in the standard search paths
3. It locates the matching spec file by `kind`
4. It finds the requested device by name within the `devices` array
5. It applies the device-specific `containerEdits` to the OCI spec
6. It applies the spec-level `containerEdits` (common edits)
7. The container is created with all specified devices, mounts, and environment variables

## CDI in the NVIDIA Ecosystem

### Generating NVIDIA CDI Specs

```bash
# Generate CDI spec for all NVIDIA GPUs on the host
nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml

# List all CDI devices
nvidia-ctk cdi list

# Verify CDI spec
nvidia-ctk cdi validate
```

### CDI in the k8s-device-plugin

The device plugin supports CDI through the `device-list-strategy` flag:

| Strategy | How it uses CDI |
|----------|----------------|
| `cdi-annotations` | Adds CDI device annotations to the container spec |
| `cdi-cri` | Uses the CRI CDIDevices field (requires CRI support) |

When using CDI-based strategies, the Allocate response includes CDI device references instead of (or in addition to) environment variables and device specs:

```protobuf
message ContainerAllocateResponse {
  repeated CDIDevice cdi_devices = 4;
}

message CDIDevice {
  string name = 1;  // e.g., "nvidia.com/gpu=0"
}
```

### CDI vs Legacy Mode

| Aspect | Legacy (Hook-based) | CDI |
|--------|---------------------|-----|
| Mechanism | OCI prestart hook | OCI spec modification via CDI specs |
| Runtime support | Any OCI runtime | Runtimes with CDI support |
| Configuration | `NVIDIA_VISIBLE_DEVICES` env var | CDI spec files |
| Device discovery | Hook queries nvidia-container-cli | Pre-generated CDI specs |
| Maintenance | Requires hook binary on each node | Requires CDI spec generation |
| Standard | NVIDIA-specific | CNCF cross-vendor standard |
| Direction | Legacy, still supported | Recommended for new deployments |

## Error Handling

Container runtimes must surface errors for:
- Missing CDI spec files (unknown kind)
- Nonexistent device names
- Unavailable host resources (device nodes, mount paths)
- Hook execution failures
- Conflicting container edits
