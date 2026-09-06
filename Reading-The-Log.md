# Reading the log

Everything the service does goes to the journal:

```bash
journalctl -u vm_autoscale.service -f
```

One cycle per `check_interval` seconds. For each VM in `virtual_machines` it checks that the guest is running, that the host still has headroom, reads the guest's CPU and RAM, compares against your thresholds, and acts or does not. The log is written so you can tell which of those steps stopped it.

## Messages that mean the service is working

| Line | Meaning |
| --- | --- |
| `Checking: <id>` | The cycle reached this VM |
| `Command executed successfully on <host>: qm status <id> --verbose` | SSH is fine and the node answered |
| `Host CPU Usage: x%, Host RAM Usage: y%` | The host headroom check ran, before any per-VM decision |
| `no CPU scaling` | A decision was made: usage sat between the low and high thresholds |
| `[dry-run] VM 101: would run qm set 101 -vcpus 3` | `dry_run: true` is set. Nothing is being changed, by design |

A cycle that logs a check and then nothing else for that VM usually means the thresholds were simply not crossed. That is the service working.

## Messages that mean it stopped early

| Line | Where it stopped, and what to check |
| --- | --- |
| `VM <id> is not running. Skipping scaling` | The running-state check. Confirm with `qm status <id>` on the node. Also a known bug on old versions, see [Field notes](Field-Notes) |
| `Could not parse CPU usage information from output: ...` | The metric read. The parser did not recognise the `qm status --verbose` shape. The VM is then treated as 0%, which scales it **down** |
| `All parsing methods failed for output: ...` | Same cause, harder failure |
| `Host CPU Usage: 0.00%, Host RAM Usage: 89.53%` on an idle host | The host headroom check, reading free instead of used memory on old versions. Every scale-up is refused while this is true |
| `Error processing VM <id> on host <node>: 'ssh_port'` | Configuration parsing, not SSH. `ssh_port` is missing for that host |
| `[Errno 24] Too many open files` | SSH sessions were not closed. Restart the service to recover, then upgrade |
| `No notification method is enabled` | Notification dispatch only. Scaling is unaffected |

## What the service will not tell you

- **Whether the guest applied the change.** With hotplug or NUMA missing, `qm set` succeeds and Proxmox queues the change as pending. Recent versions warn when they fall back to config-only mode; older ones just look successful. Check the guest in the GUI: a pending change is shown in orange.
- **Why usage looks wrong.** The service reports what it parsed. If the number is implausible, run `qm status <id> --verbose` on the node yourself and compare.

## Turning up the detail

Logging is configured in `logging_config.json` in the installation directory. Raising the level to `DEBUG` adds the raw command output, which is the useful thing to attach to an issue. Note that DEBUG also logs host and VM identifiers, so read [Before you open an issue](Before-You-Open-An-Issue) before pasting it in public.

## Watching from outside

If you would rather not tail a journal, there is an optional Prometheus endpoint, off by default and bound to localhost when enabled:

```yaml
metrics:
  enabled: true
  bind: 127.0.0.1
  port: 9808
```

It exports cycle count and duration, per-VM CPU, RAM and running state, scaling actions by resource and direction, failures, and per-node utilisation. A metric that could not be read is **absent** rather than zero, which is deliberate: absent means unknown, and unknown is exactly the condition that used to scale VMs down by mistake.
