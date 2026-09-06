# Proxmox VM Autoscale Wiki

A systemd service that resizes CPU cores and RAM of Proxmox VE guests based on actual usage, over SSH, driving the standard `qm` and `pvesh` tools. No agent inside the guests, no API token.

This wiki is the operational companion to the [documentation site](https://fabriziosalmi.github.io/proxmox-vm-autoscale/). The docs site is the reference: installation, every `config.yaml` key, the threat model, the known limitations. The wiki is the record of what actually went wrong for people running it, and how to read what the service tells you.

## Reference material lives on the docs site

Linked, not copied, so there is one version to keep correct:

- **[Getting started](https://fabriziosalmi.github.io/proxmox-vm-autoscale/guide/)** and **[installation](https://fabriziosalmi.github.io/proxmox-vm-autoscale/guide/installation.html)**
- **[How scaling decisions are made](https://fabriziosalmi.github.io/proxmox-vm-autoscale/guide/how-it-works.html)**
- **[Configuration reference](https://fabriziosalmi.github.io/proxmox-vm-autoscale/reference/configuration.html)** and **[hotplug guide](https://fabriziosalmi.github.io/proxmox-vm-autoscale/guide/hotplug.html)**
- **[Troubleshooting](https://fabriziosalmi.github.io/proxmox-vm-autoscale/guide/troubleshooting.html)**, **[known limitations](https://fabriziosalmi.github.io/proxmox-vm-autoscale/reference/limitations.html)**, **[threat model](https://fabriziosalmi.github.io/proxmox-vm-autoscale/security/)**

## In this wiki

- **[Field notes](Field-Notes)**: every recurring failure reported in the tracker, what the cause turned out to be, and the release or commit that addressed it. Start here if the service is installed but not doing what you expect.
- **[Reading the log](Reading-The-Log)**: the log lines people actually paste into issues, what each one means, and what to check next.
- **[Before you open an issue](Before-You-Open-An-Issue)**: what to collect so a report is actionable, and what to redact before pasting it.
- **[FAQ](FAQ)**: scope of the project, guest reboots, scaling granularity, and what it deliberately does not do.

## Asking a question

[Q&A](https://github.com/fabriziosalmi/proxmox-vm-autoscale/discussions/55) is for questions about running this against your own fleet. The [v1.6.0 announcement](https://github.com/fabriziosalmi/proxmox-vm-autoscale/discussions/56) explains why failed commands now appear in your log as `CommandFailed`, which is the one upgrade note worth reading before you upgrade rather than after.

## The one thing that catches almost everyone

For changes to apply to a **running** guest, the VM needs both **NUMA** (Hardware, Processors, Enable NUMA) and **Hotplug** for CPU and Memory (Options, Hotplug). NUMA is a topology change and needs a guest reboot before it takes effect. Without them the service still issues the change, Proxmox marks it as pending, and nothing happens until the next reboot. Set `auto_configure_hotplug: true` and the service configures both for you.
