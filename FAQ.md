# FAQ

### Does it need an agent inside the guests?

No. The service connects to the Proxmox nodes over SSH and drives the standard `qm` and `pvesh` tools. There is nothing to install inside a VM, and no API token to issue.

### Will it reboot my VMs?

Not by itself. Scaling a running guest uses hotplug, which is why NUMA and hotplug for CPU and memory must be enabled first. **Enabling NUMA is a topology change and does need one guest reboot** before it takes effect. After that, changes apply live. Where hotplug is unavailable, the service says so in the log and the change stays pending until the guest restarts on its own.

### How much does it change at a time?

One core, or 512 MB of RAM, per decision. Movement is bounded by `scaling_limits` and paced by `scale_cooldown`. It is deliberately unhurried: there is no burst mode and no prediction, just one instantaneous sample per cycle compared against your thresholds.

### Why is `min_ram_mb` 1024 in the example?

NUMA misbehaves below 1 GB. Setting a lower floor is asking for trouble that has nothing to do with this project.

### Can it scale LXC containers?

No. That is [proxmox-lxc-autoscale](https://github.com/fabriziosalmi/proxmox-lxc-autoscale), and there is a model-driven variant, [proxmox-lxc-autoscale-ml](https://github.com/fabriziosalmi/proxmox-lxc-autoscale-ml), for LXC scaling that is not threshold-based.

### Can it add more VMs when load is high?

No. There is no horizontal scaling: it never creates, clones, destroys or migrates a guest. It also does not scale disk, network or GPU. CPU cores, vCPUs and memory only.

### Can I see what it would do without letting it act?

Yes, `dry_run: true`. Everything is evaluated, no `qm set` is issued, the log records the decision, and notifications carry a `[DRY RUN]` prefix. This is the recommended way to pilot it.

### It is installed and nothing happens

In order: is the service started (the installer enables it but does not start it), is `scaling_enabled` true for that VM, is the host under its `host_limits`, and is usage actually crossing a threshold. If all four look right, read [Field notes](Field-Notes): several closed bugs present exactly as "nothing happens".

### Is it safe to run against production?

It resizes live virtual machines using root credentials on your hypervisors. The [threat model](https://fabriziosalmi.github.io/proxmox-vm-autoscale/security/) is documented and worth reading before you decide. Pilot it with `dry_run` on guests you can afford to disturb, and note that `config.yaml` must stay root-owned and mode `600` because it holds those credentials in plain text.
