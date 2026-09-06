# Before you open an issue

Most reports in this tracker were fixed quickly, and the ones that were fixed fastest all included the same four things.

## What to collect

**1. Versions.**

```bash
pveversion                  # Proxmox VE
python3 --version
git -C /usr/local/bin/vm_autoscale log -1 --oneline    # or the release you installed
```

The `qm status` output format has changed between Proxmox releases and has broken parsing more than once, so the Proxmox version is not a formality.

**2. The log around the failure.**

```bash
journalctl -u vm_autoscale.service -n 200 --no-pager
```

Not just the error line: the lines before it show which step was reached.

**3. The raw node output for the affected guest.**

```bash
qm status <vmid> --verbose
```

Run it on the node itself, over SSH, exactly as the service does. Several parsing bugs were only fixable because somebody pasted this.

**4. The relevant part of `config.yaml`**, redacted. See below.

## What to redact

`config.yaml` holds credentials for `root` on your hypervisors. Before pasting anything from it, remove:

- SSH key paths and any key material, passwords, or API tokens
- SMTP credentials and Gotify tokens
- Public IP addresses and hostnames that resolve on the internet

Keep the structure and the values that matter: thresholds, limits, `check_interval`, `scale_cooldown`, and the per-VM flags. Those are what a maintainer needs.

Never paste a full unredacted `config.yaml` into a public issue. If a credential does get posted, rotate it: assume it is compromised the moment it is public, not when someone notices.

## Reproduce it safely first

```yaml
dry_run: true
```

Everything is evaluated, nothing is changed, no `qm set` is issued, and the log records what would have happened. A dry-run log is often a better bug report than a live one, because it shows the decision without the side effect.

## Security issues do not go here

Vulnerabilities go through [private disclosure](https://github.com/fabriziosalmi/proxmox-vm-autoscale/blob/main/SECURITY.md), never a public issue. This service runs as root against your hypervisors: treat anything touching that boundary as sensitive.
