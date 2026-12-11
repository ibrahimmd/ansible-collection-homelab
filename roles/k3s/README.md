# ibrahimmd.homelab.k3s

Installs and configures a lightweight Kubernetes cluster using [K3s](https://k3s.io/) on Debian-based systems. The role installs K3s, generates the cluster configuration including TLS SANs, sets the kubeconfig to be world-readable so CLI tools can use it directly, and can optionally disable the default Flannel CNI so Cilium or other CNIs can be deployed separately.

## Requirements

- Raspberry Pi OS Bookworm (Debian 12) or Trixie (Debian 13), or Ubuntu for Raspberry Pi
- Memory cgroups enabled on OS (see [Assumptions](#assumptions))

## Dependencies

- `ibrahimmd.homelab.facts` — ensures `/etc/ansible/facts.d` exists
- `ibrahimmd.raspberry.storage` — sets memory cgroups (this should be moved to `bootstrap` role)

## Assumptions

- Role is only supported on Debian-based systems — unsupported OS families and versions will be skipped
- Memory cgroups (`cgroup_memory=1 cgroup_enable=memory`) must be present on the kernel command line on OS, otherwise K3s fails to start
- When `k3s_cni: cilium`, Flannel must be disabled at install time by setting `flannel-backend: "none"` in `k3s_config_overrides`

## Role Variables

### Required

| Variable | Default | Description |
|---|---|---|

### Optional

| Variable | Default | Description |
|---|---|---|
| `k3s_version` | `v1.37.1+k3s1` | K3s version channel or pinned version |
| `k3s_cni` | CNI to use. `flannel` (default) or `cilium`. Set per host in `host_vars` |
| `k3s_config_defaults` | see below | Base K3s config written to `/etc/rancher/k3s/config.yaml` |
| `k3s_config_overrides` | `{}` | Per-host overrides merged on top of `k3s_config_defaults` |
| `k3s_force_reinstall` | `false` | Force reinstall even if already installed. Pass via CLI: `-e "k3s_force_reinstall=true"` |

## Internal

The following variables are defined in `vars/` and are not intended to be overridden:

| Variable | Description |
|---|---|
| `k3s_supported` | Set to `true` for supported OS families and versions |
| `k3s_config_defaults` | Base K3s config written to `/etc/rancher/k3s/config.yaml` |


#### `k3s_config_defaults`

```yaml
k3s_config_defaults:
  flannel-backend: "vxlan"
  cluster-cidr: "10.42.0.0/16"
  service-cidr: "10.43.0.0/16"
  write-kubeconfig-mode: "0644"
  tls-san:
    - {{ inventory_hostname }}
```


## License

MIT - see [LICENSE](../../LICENSE) for details.

## Author

ibrahim — [GitHub](https://github.com/ibrahimmd)