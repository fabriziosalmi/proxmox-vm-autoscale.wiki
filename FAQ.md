# FAQ

### Does it need an agent inside the guests?

No. The service connects to the Proxmox nodes over SSH and drives the standard `qm` and `pvesh` tools. There is nothing to install inside a VM, and no API token to issue.

### Will it reboot my VMs?

Not by itself. Scaling a running guest uses hotplug, which is why NUMA and hotplug for CPU and memory must be enabled first. **Enabling NUMA is a topology change and does need one guest reboot** before it takes effect. After that, changes apply live. Where hotplug is unavailable, the service says so in the log and the change stays pending until the guest restarts on its own.

### How much does it change at a time?

One core, or 512 MB of RAM, per decision. Movement is bounded by `scaling_limits` and paced by `scale_cooldown`. It is deliberately unhurried: there is no burst mode and no prediction, just one instantaneous sample per cycle compared against your thresholds.

Growing and shrinking are not symmetric. Adding capacity fails safe, so it acts
on the first reading. Reclaiming memory from a guest that is using it can drive
it into swap or to the OOM killer, and a vCPU unplug may simply be refused — so
a shrink needs `scale_down_after_cycles` consecutive readings below the low
threshold (two by default), and any reading back in the dead band resets the
count.

### Why is `min_ram_mb` 1024 in the example?

NUMA misbehaves below 1 GB. Setting a lower floor is asking for trouble that has nothing to do with this project.

**Omitting the key is not the same as leaving it at the example value.** If
`min_ram_mb` is absent from `scaling_limits` and there is no legacy `min_ram`, the
built-in fallback is **512**, which is the floor this answer just told you to stay
above. The `scaling_limits` section as a whole is mandatory and the service refuses
to start without it, but an individual key inside it is not, and dropping one is
silent. Write the floors you want rather than relying on the defaults.

### Where does a limit actually come from?

Four sources, most specific first. The first one that has a non-null value wins:

1. the VM's own `scaling_limits` block, inside its entry in `virtual_machines`
2. the global `scaling_limits` section
3. a flat top-level key from the older configuration layout (`max_cores`,
   `max_ram`, `min_ram`)
4. the built-in default: `min_cores` 1, `max_cores` 8, `min_ram_mb` 512,
   `max_ram_mb` 16384

The per-VM block is the part worth knowing about, because it is what lets a
two-core web server and a sixteen-core database sit in the same instance:

```yaml
virtual_machines:
  - vm_id: 101
    scaling_limits:
      max_cores: 16
      max_ram_mb: 32768
```

Any key you omit there falls through to the global section, so a per-VM block is
an override of the keys you name and nothing else.

Note the name change between layers: the `scaling_limits` keys are `max_ram_mb`
and `min_ram_mb`, while the legacy flat keys they fall back to are `max_ram` and
`min_ram`. A configuration that still uses the old names keeps working, and one
that mixes the two takes the `scaling_limits` value.

### Can it scale LXC containers?

No. That is [proxmox-lxc-autoscale](https://github.com/fabriziosalmi/proxmox-lxc-autoscale), and there is a model-driven variant, [proxmox-lxc-autoscale-ml](https://github.com/fabriziosalmi/proxmox-lxc-autoscale-ml), for LXC scaling that is not threshold-based.

### Can it add more VMs when load is high?

No. There is no horizontal scaling: it never creates, clones, destroys or migrates a guest. It also does not scale disk, network or GPU. CPU cores, vCPUs and memory only.

### Can I see what it would do without letting it act?

Yes, `dry_run: true`. Everything is evaluated, no `qm set` is issued, the log records the decision, and notifications carry a `[DRY RUN]` prefix. This is the recommended way to pilot it.

Reads still happen and the cooldown still applies, so what you see is a real
evaluation against real usage at the cadence you would actually get — not a
sketch.

### It is installed and nothing happens

In order: is the service started (the installer enables it but does not start it), is `scaling_enabled` true for that VM, is the host under its `host_limits`, and is usage actually crossing a threshold. If all four look right, read [Field notes](Field-Notes): several closed bugs present exactly as "nothing happens".

### Is it safe to run against production?

It resizes live virtual machines using root credentials on your hypervisors. The [threat model](https://fabriziosalmi.github.io/proxmox-vm-autoscale/security/) is documented and worth reading before you decide. Pilot it with `dry_run` on guests you can afford to disturb, and note that `config.yaml` must stay root-owned and mode `600` because it holds those credentials in plain text.
