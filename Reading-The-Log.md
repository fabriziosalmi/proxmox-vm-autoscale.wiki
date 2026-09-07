# Reading the log

Everything the service does goes to the journal:

```bash
journalctl -u vm_autoscale.service -f
```

One cycle per `check_interval` seconds. For each VM in `virtual_machines` it checks that the guest is running, that the host still has headroom, reads the guest's CPU and RAM, compares against your thresholds, and acts or does not. The log is written so you can tell which of those steps stopped it.

The lines below are quoted from the current source. Older releases used different wording, and [Field notes](Field-Notes) quotes some of it, so if what you see does not appear here, check your version first.

## A cycle that is working

| Line | Meaning |
| --- | --- |
| `Starting VM Autoscaler 1.7.2` | Service start, with the version it is running. One per restart, not per cycle |
| `Configuration: <path>: <message>` | Startup validation found something suspicious but usable — an unknown key, a dead band narrow enough to flap, a `scale_cooldown` below `check_interval` |
| `Successfully connected to <host> on port <port>` | SSH is up. `Already connected to <host>. Reusing the connection.` on later cycles |
| `Executing command to check VM status: ...` then `VM <id> is running.` | The guest passed the running check |
| `Command executed successfully on <host>: qm ...` | The node accepted a command |
| `Host CPU Usage: 12.40%, Host RAM Usage: 44.10%` | The host headroom check ran, before any per-VM decision |
| `No CPU scaling required.` / `No RAM scaling required.` | A decision was made: usage sat between the low and high thresholds |
| `DRY RUN: no command that changes a VM will be issued.` | Once at startup, when `dry_run: true` |
| `[dry-run] VM 101: would run \`qm set 101 -vcpus 3\`` | `dry_run: true` is set. Nothing is being changed, by design |
| `VM 101: cpu below its low threshold (1/2 consecutive readings). Holding until it is sustained.` | A shrink is being *considered*. Growing acts on the first reading; shrinking has to be sustained for `scale_down_after_cycles` |

A cycle that checks a VM and then says `No CPU scaling required.` is the service working. Most cycles look like this.

## A cycle that acted

Read the suffix, because it tells you whether the change reached the running guest:

| Line | What it means |
| --- | --- |
| `Scaled up vCPUs to 4 for VM 101 (hotplug applied).` | Live. The guest has it now |
| `RAM balloon set to 4096 MB for VM 101 (hotplug applied).` | Live |
| `CPU cores config set to 4 for VM 101.` | The stored configuration. `cores` takes effect on the next boot; `vcpus` is what moves live |
| `RAM set to 4096 MB for VM 101 (hotplug applied).` | Live, and the ceiling moved with it — the target was above `memory`, so a DIMM was hotplugged |
| `VM 101: RAM set to 4096 MB, but the guest cannot take the change live. Enable 'hotplug: memory' for live memory scaling. It applies on the next reboot.` | **Pending.** The sentence in the middle names the one thing in the way: the guest is stopped, `hotplug: memory` is off, or NUMA is disabled |
| `RAM set to 4096 MB for VM 101.` | The guest is not running, so there was nothing to apply live |
| `VM 101: Enabling NUMA for memory hotplug support` | `auto_configure_hotplug` is doing its work. NUMA is a topology change and needs one guest reboot before memory hotplug works |
| `VM 101: Enabling hotplug for cpu,memory,network,disk,usb` | Same |
| `CPU scaling completed for VM 101` / `RAM scaling completed for VM 101` | The action finished without raising |

`(requires reboot)` against `(hotplug applied)` is the fastest answer to "did it actually apply", and it is worth grepping for after the first scaling event on a new guest.

## Where a cycle stopped

| Line | Where it stopped, and what to check |
| --- | --- |
| `VM <id> is not running. Skipping scaling.` | The running-state check. Confirm with `qm status <id>` on the node |
| `Host <name> resources maxed out. Skipping scaling.` | The host gate, before any VM decision. Preceded by `Host CPU usage exceeds maximum allowed limit:` or the RAM equivalent. Every VM on that node is skipped while this holds |
| `VM <id>: no 'cpu' field in cluster resources.` | The metric read. The node's answer did not carry the field |
| `VM <id>: non-numeric 'cpu' value ...` | Same step, unparseable value |
| `Failed to retrieve resource usage for VM <id>: ...` | The read failed outright. It raises now rather than substituting a default, which is the fix described below |
| `Command execution failed on <host> with exit status <n>` | The node rejected a command. Since v1.6.0 this raises `CommandFailed` instead of being discarded |
| `CPU scaling failed for VM <id>: \`qm set ...\` failed on VM <id> with exit status 25: ...` | A `CommandFailed` surfacing. The cooldown is **not** consumed, so it retries next cycle |
| `Authentication failed for <host>. Check credentials or key file.` | SSH auth, not scaling |
| `Failed to connect to <host> after <n> attempts.` | SSH, after `Retrying connection to <host> in <n> seconds` |
| `Error processing VM <id> on host <name>: ...` | The catch-all around one VM. The rest of the cycle continues |
| `No notification method is enabled in configuration` | Notification dispatch only. Scaling is unaffected |
| `Refusing to start. <n> configuration problem(s) found:` | Startup validation, before anything ran. Every problem is listed, one per line |
| `Billing is enabled but its history could not be read` | The billing state file was unreadable. It has been preserved as `.corrupt-<timestamp>`, billing writes are off for this run, and **scaling continues** |

## Stopping

| Line | Meaning |
| --- | --- |
| `Received SIGTERM; finishing the current VM and stopping.` | A clean stop was requested. The loop finishes the VM it is on rather than being killed mid-command |
| `Shutting down VM Autoscaler` | The loop has exited and the metrics endpoint is closed |

`systemctl stop` should complete in well under a second. If it takes 45 seconds
and systemd reports a timeout, you are on a version before **v1.7.0**, which
handled `SIGINT` only — so every stop was an abrupt kill, including mid-write of
the billing state file.

## What changed in v1.6.0, and why your log may look worse

Before v1.6.0, `execute_command` returned the exit status and every caller discarded it. A failed `qm set` was logged as a completed scaling action, sent a notification, wrote a billing record and consumed the cooldown. Failed reads were worse: the getters returned `1` core, `1` vCPU or `512` MB, and that invented number fed the next scaling decision.

Both now raise. So `CommandFailed` appearing after an upgrade is not new breakage: it is a failure that was already happening and is now visible. An **absent** configuration key still resolves to the documented Proxmox default, because absence legitimately means the default; a failed command does not.

## Raising the detail, and the trap in doing so

Two mechanisms exist and only one of them usually applies.

The service is started with `logging_config_path=/usr/local/bin/vm_autoscale/logging_config.json`. **If that file exists, it is loaded with `dictConfig` and the `logging:` block in `config.yaml` is ignored entirely.** The `config.yaml` values are the fallback for when the JSON is missing. Setting `logging: level: DEBUG` in `config.yaml` on a normal install therefore changes nothing, which is confusing enough to be worth stating plainly.

Edit `logging_config.json` instead. Note that it pins three loggers to `INFO` with `propagate: false`:

```json
"loggers": {
  "ssh_utils":             { "level": "INFO", "propagate": false },
  "vm_resource_manager":   { "level": "INFO", "propagate": false },
  "host_resource_checker": { "level": "INFO", "propagate": false }
}
```

Those are precisely the modules that emit the raw command output, so raising only the root level leaves you with nothing new. Lower those three to `DEBUG` as well.

DEBUG logs host and VM identifiers and raw command output. Read [Before you open an issue](Before-You-Open-An-Issue) before pasting it in public.

## Watching from outside

If you would rather not tail a journal, there is an optional Prometheus endpoint, off by default and bound to localhost when enabled:

```yaml
metrics:
  enabled: true
  bind: 127.0.0.1
  port: 9808
```

Seventeen series. The ones that answer the questions in this page without reading a log:

| Series | Answers |
| --- | --- |
| `vm_autoscale_host_gate_blocked_total` | Is the host gate suppressing scaling, and on which node |
| `vm_autoscale_metric_unavailable_total` | How often a reading could not be taken |
| `vm_autoscale_scaling_failures_total` | Actions that raised |
| `vm_autoscale_scaling_actions_total` | Actions taken, by resource and direction |
| `vm_autoscale_vm_running`, `vm_autoscale_vm_cpu_percent`, `vm_autoscale_vm_ram_percent` | Per-VM state as the service sees it |
| `vm_autoscale_cycles_total`, `vm_autoscale_cycle_duration_seconds`, `vm_autoscale_last_cycle_timestamp_seconds` | Whether the loop is still running, and how long a cycle takes |
| `vm_autoscale_build_info` | Which version is running, and whether it is in dry-run |
| `vm_autoscale_billing_degraded` | Billing was disabled because its history was unreadable |

A metric that could not be read is **absent** rather than zero, which is deliberate: absent means unknown, and unknown is exactly the condition that used to scale VMs down by mistake. Alert on staleness of `vm_autoscale_last_cycle_timestamp_seconds` rather than on a gauge reading zero.
