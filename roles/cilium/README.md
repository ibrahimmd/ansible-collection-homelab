# ibrahimmd.homelab.cilium

Installs and configures [Cilium](https://cilium.io/) as the CNI for a K3s cluster. The role installs the Cilium CLI, points `KUBECONFIG` at the K3s kubeconfig, and deploys Cilium via `cilium install` with the configured Helm values.

## Requirements

- K3s installed and running with Flannel disabled (`flannel-backend: "none"` in `k3s_config_overrides`)
- K3s kubeconfig readable by the Ansible user (`write-kubeconfig-mode: "0644"`)
- `ibrahimmd.homelab.k3s` role applied first, with `k3s_cni: cilium`

## Dependencies

- `ibrahimmd.homelab.k3s` — provides the K3s cluster and kubeconfig
- `ibrahimmd.homelab.facts` — ensures `/etc/ansible/facts.d` exists

## ⚠️ Raspberry Pi and Debian Compatibility

Cilium has **known, recurring problems** on Raspberry Pi OS and Debian-based systems running on Raspberry Pi hardware. These are not configuration mistakes — they stem from kernel and hardware limitations of the platform. Expect to hit one or more of the following:

### 1. BTF missing on Raspberry Pi OS kernels

Raspberry Pi OS kernels do not enable `CONFIG_DEBUG_INFO_BTF` by default. Cilium's eBPF programs use CO-RE relocations, which require BTF at `/sys/kernel/btf/vmlinux`. Without it, the agent logs:

```
failed loading eBPF collection into the kernel: ... no BTF found for kernel version ...
```

and the datapath never initializes. This causes a retry loop that can starve the endpoint API, so **new Pods fail to get network connectivity** even though existing Pods keep running. There is no clean workaround on stock Raspberry Pi OS — switch to Ubuntu for Raspberry Pi, compile a kernel with BTF enabled, or run Flannel on that node instead.

### 2. Envoy / tcmalloc crash (core dumps)

Envoy's tcmalloc allocator assumes a 48-bit ARM64 virtual address space, but Raspberry Pi OS kernels use 39-bit. Envoy crashes with `Fatal error: Out of memory` / `MmapAligned() failed` and generates core dumps, even when RAM is plentiful. Setting `envoy.enabled: false` (and `l7Proxy: false`) prevents Envoy from starting and stops the core dumps, but **disables all L7 functionality** (L7 policies, Ingress, Gateway API).

Reference: [cilium-envoy failing on RPi4 + RaspbianOS](https://github.com/cilium/proxy/issues/1027)

### 3. Hubble segfault on ARM64

Enabling Hubble on Raspberry Pi 4 (ARM64) causes the Cilium agent to crash with a nil-pointer dereference in the policy code path. If you need Hubble, test on the target hardware first; if the agent crash-loops, disable Hubble.

Reference: [Hubble causes segmentation fault on ARM64 (Raspberry Pi 4) - nil pointer dereference in policy correlation](https://github.com/cilium/cilium/issues/41466)

### 4. `/run` fills up from CNI logs

Cilium's CNI plugin writes logs to `/var/run/cilium/cilium-cni.log` with a rotation policy that can retain hundreds of MB. On a 4 GB Raspberry Pi 4, `/run` is a tmpfs of roughly 400 MB, so the log files fill it completely and Pod sandbox creation fails with `no space left on device`. Redirect the log path to real disk (`cni.logFile`) or lower the log level.

Reference: [cilium-cni: default file-log rotation can fill /run tmpfs, blocking all pod sandbox creation on the node](https://github.com/cilium/cilium/issues/48279)

### 5. Raspberry Pi 5 silent network death

Users have reported the Pi 5's built-in NIC (macb/RP1 driver) going silent under sustained load — the network stops passing traffic with no obvious kernel error, requiring a reboot. Ubuntu is also affected. Initial reports were concentrated among Cilium users. A USB or PCIe NIC is the usual workaround.

Reference: [[JFYI] Raspberry Pi 5 + kernel 6.17: Silent network death](https://github.com/cilium/cilium/issues/43198)

### Recommendation

If you must run Cilium on Raspberry Pi hardware, prefer **Ubuntu for Raspberry Pi** over Raspberry Pi OS — its kernel enables BTF and uses a virtual address layout compatible with Envoy. If you cannot change the OS, consider running **Flannel** on the affected node instead, and reserve Cilium for nodes where the kernel supports it.

## Assumptions

- Role is only supported on Debian-based systems — unsupported OS families and versions will be skipped
- K3s is already installed with `flannel-backend: "none"` (set via the K3s role's `k3s_config_overrides`)
- The kubeconfig at `/etc/rancher/k3s/k3s.yaml` is readable by the Ansible user
- `cilium_version` is pinned; do not rely on `latest`, as regressions on ARM64 are common between releases
- The role does not enable Hubble or L7 proxy by default; enable them only after verifying the node does not crash

## Role Variables

### Required

| Variable | Default | Description |
|---|---|
| `cilium_version` | `v1.20.3` | Pinned Cilium version, e.g. `v1.17.3` |

### Optional

| Variable | Default | Description |
|---|---|---|
| `cilium_kubeconfig` | `/etc/rancher/k3s/k3s.yaml` | Kubeconfig used by the Cilium CLI |
| `cilium_helm_values_overrides` | `{}` | Per-host Helm value overrides, merged recursively over `cilium_helm_values_defaults` |
| `cilium_force_reinstall` | `false` | Force reinstall even if already installed. Pass via CLI: `-e "cilium_force_reinstall=true"` |

## Internal

The following variables are defined in `vars/` and are not intended to be overridden:

| Variable | Description |
|---|---|
| `cilium_supported` | Set to `true` for supported OS families and versions |
| `cilium_helm_values_defaults` | Base Helm values (see below) |
| `cilium_helm_values` | Result of merging `cilium_helm_values_defaults` and `cilium_helm_values_overrides`; written to `cilium_path.values_file` |


#### `cilium_helm_values_defaults`

The values file must at minimum disable features that are known to crash on Raspberry Pi hardware. A conservative starting point:

```yaml
cilium_helm_values_defaults:
  ipam:
    mode: "cluster-pool"
    operator:
      clusterPoolIPv4PodCIDRList: "10.42.0.0/16"
      clusterPoolIPv4MaskSize: 24
  operator:
    replicas: 1
  envoy:
    enabled: false      # avoids tcmalloc core dumps
  l7Proxy: false        # required together with envoy.enabled=false
  hubble:
    enabled: false      # avoids ARM64 segfault
  kubeProxyReplacement: true
  k8sServiceHost: "{{ inventory_hostname }}"
  k8sServicePort: "6443"
  devices: "eth0"
```

## License

MIT - see [LICENSE](../../LICENSE) for details.

## Author

ibrahim — [GitHub](https://github.com/ibrahimmd)