# Field notes

Every entry here is a real report from the [issue tracker](https://github.com/fabriziosalmi/proxmox-vm-autoscale/issues?q=is%3Aissue+is%3Aclosed), with what the cause turned out to be. All of them are fixed, so the first question to ask is which version you are running: **upgrade before debugging**, because several of these look like configuration mistakes and are not.

## Everything looks configured, nothing ever scales, and the log blames an ACL token

```
[ERROR] Failed to check host resources: Command execution error:
        user config - ignore invalid acl token 'root@pam!something'
[ERROR] Error processing VM 101 on host pve1: Command execution error: ...
```

That message is a **warning** printed by `pvesh` on a call that **succeeded** — a
stale API token entry in `/etc/pve/user.cfg` produces it and the command still
exits 0. The host check raised on any non-empty stderr while ignoring the exit
status it already had, so every VM on that node was skipped every cycle, for the
lifetime of the service, with an error notification each time.

Confirm on the node:

```bash
pvesh get /nodes/$(hostname)/status --output-format json >/dev/null
echo "exit status: $?"     # 0, despite the warning
```

Fixed in **v1.7.1**: the gate judges by exit status. Found by running the
service against a real Proxmox VE 9.1.7 node, where it was completely inert
while 303 unit tests passed. Cleaning up the stale ACL entry removes the noise
either way.

## RAM never grows, and the log shows the node refusing every attempt

```
[ERROR] Failed to set RAM to 2560: `qm set 101 -balloon 2560` failed on VM 101
        with exit status 255: balloon value too large
        (must be smaller than assigned memory)
```

Two values, and confusing them broke RAM scaling outright. `memory` is the
**ceiling** — the most the guest may ever have. `balloon` is the
**allocation** — what it has right now. Proxmox refuses any configuration where
the second exceeds the first, in either direction.

The service read `memory` as the current value and always wrote `balloon`, so a
scale-up computed `memory + 512` and asked for a balloon above its own ceiling.
That is rejected on **every guest whose balloon sits at its ceiling**, which is
the Proxmox default and the state the shipped example configuration produces.

```bash
qm config <vmid> | grep -E '^(memory|balloon):'
```

Equal values mean the guest is at its ceiling. Note that an absent `balloon`
line is not zero — it means the allocation tracks `memory`. `balloon: 0` is
different again: ballooning is switched off and `memory` is the allocation.

Fixed in **v1.7.2**: the balloon alone moves under the ceiling, and both move
together in a single command above it. Found by the end-to-end suite on its
first run against a real node, while 344 unit tests passed — every fixture
encoded the same wrong assumption the code did.

### A related trap if you are doing this by hand

Lowering `memory` on a **running** guest unplugs a DIMM, and the guest is
entitled to refuse:

```
try to unplug memory dimm dimm1
memory: hotplug problem - 400 Parameter verification failed.
dimm1: error unplug memory module
```

Proxmox writes the new value **anyway**, so the configuration and the guest end
up disagreeing. The service does not use that path — a scale-down deflates the
balloon instead, which returns the memory just as effectively.

## A scale-up made the guest smaller

A guest with four cores, all online, asked to scale **up** and came back with
two vCPUs.

Proxmox omits `vcpus` from `qm config` when every core is online — which is the
default, so most VMs have no `vcpus` line at all. The code read that absence as
**1**, so a scale-up computed `1 < 4` and issued `qm set -vcpus 2`. A scale-down
computed `max(1 - 1, 1)` and dropped straight to one, past the
one-step-at-a-time rule.

```bash
qm config <vmid> | grep -E '^(cores|vcpus)'
```

No `vcpus` line means every core is online, not one. Fixed in **v1.7.1**;
setting `vcpus` explicitly also side-steps it on an affected version.

## The service refuses to start after upgrading

```
CRITICAL Refusing to start. 2 configuration problem(s) found:
  - virtual_machines[0].proxmox_host: 'pve-typo' does not match any
    proxmox_hosts name (pve1)
  - scaling_limits.min_cores: 16 is above max_cores (8)
```

Not a regression. Before **v1.7.0** the only check was that four top-level keys
existed, so a configuration could be half wrong and run anyway with the broken
half silently ignored — which is how `scaling_limits`, per-VM `thresholds` and
`ssh_port` each shipped inert. The whole file is now validated and every problem
is listed at once, so one restart is enough to see all of them.

An unknown key is a **warning**, not an error: the service starts and says so.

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
