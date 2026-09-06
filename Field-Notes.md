# Field notes

Every entry here is a real report from the [issue tracker](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues?q=is%3Aissue+is%3Aclosed), with what the cause turned out to be. All of them are fixed, so the first question to ask is which version you are running: **upgrade before debugging**, because several of these look like configuration mistakes and are not.

## The change shows up orange in the GUI and needs a reboot

The service issues the change, Proxmox records it as pending, and the running guest is untouched. Editing the same value by hand in the GUI applies immediately, which makes it look like a permissions problem. It is not.

`qm set -memory` and `-cores` change the stored configuration; they do not hotplug. Applying to a live guest needs `balloon` for memory and `vcpus` for CPU, and the guest needs `hotplug: cpu,memory` plus NUMA for memory hotplug.

Fixed in **v1.2.0**: the service now uses balloon and vcpus on running guests, can configure hotplug and NUMA itself with `auto_configure_hotplug: true`, and falls back to config-only mode with an explicit warning where hotplug is unavailable. Reported in [#37](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/37).

## CPU usage reads 0%, or the log says it cannot parse the status

```
[WARNING] vm_resource_manager: Could not parse CPU usage information from output: balloon: 4294967296
[WARNING] vm_resource_manager: All parsing methods failed for output: blockstat: ...
```

The output of `qm status <id> --verbose` differs between Proxmox versions, and the parser met shapes it did not expect. The visible effect is worse than a missing metric: a VM read as 0% CPU is below every low threshold, so the service scales it **down to the minimum**.

Addressed across several fixes. Reported in [#8](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/8), [#12](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/12), [#18](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/18) and [#5](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/5), the last one with the memorable symptom of 0% CPU and 100% RAM on a guest doing neither.

If you still see it, paste the raw output of `qm status <id> --verbose` from the node itself: that is what made these fixable.

## Host reports around 90% RAM and scaling is suppressed

```
[INFO] host_resource_checker: Host CPU Usage: 0.00%, Host RAM Usage: 89.53%
```

on a host that `free -h` shows as comfortable. The host check was reading free memory rather than used memory, counting reclaimable buff/cache against you. With the host apparently at its limit, every scale-up is refused.

Fixed in **v0.1.1**: the host check now reads the `used` field from `pvesh` node status, which excludes buff/cache and matches what the Proxmox web UI shows. Reported in [#38](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/38).

## `Error processing VM <id> on host <node>: 'ssh_port'`

A KeyError, not a connection failure, which is why SSH from the same box works fine: the host block was read before the connection was attempted, and `ssh_port` was accessed without a default. Current code reads `host.get('ssh_port', 22)`, so on an up-to-date install the key is optional and omitting it means 22. On an affected version, add it explicitly to every host in `proxmox_hosts`:

```yaml
proxmox_hosts:
  - name: pve1
    host: 10.0.0.11
    ssh_user: root
    ssh_key: /root/.ssh/vm_autoscale_ed25519
    ssh_port: 22
```

Reported in [#31](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/31). Setting it explicitly is harmless either way, and it documents a non-standard port for whoever reads the file next.

## `[Errno 24] Too many open files`

SSH sessions were not being closed, so the service ran out of file descriptors after enough cycles. It fails progressively: fine for hours, then every VM errors. Fixed by session housekeeping, reported in [#7](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/7).

## `VM <id> is not running. Skipping scaling`

The guest is running, but the running-state check did not read it that way. Reported in [#13](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/13) and confirmed fixed by the reporter.

## Only one resource scales, or both do when only one should

With `cpu_scaling: true` and `ram_scaling: false` the wrong resource moved, or both moved together. The two decisions are meant to be independent, each against its own threshold. Reported in [#30](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/30).

## Notifications

Two separate problems, both fixed:

- **Configured email, but the log says no notification method is enabled** ([#15](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/15)). A regression: the configuration was valid, the service was not reading it.
- **A notification announces a scale-down that never happened** ([#23](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/23)). The log correctly said no CPU scaling while the email said the opposite. Worth knowing if you have alerting built on these messages: on affected versions, trust the log over the notification.

## Reinstalling destroys the config backup

The installer backed up `config.yaml` into the installation directory and then removed that directory. Fixed, reported in [#14](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues/14), but the habit is worth keeping anyway: copy `config.yaml` somewhere outside the install path before reinstalling.
