# Windows network access

## Release check

When online, PROJECT OT checks GitHub once at startup for newer public releases. It never polls in the background or downloads updates automatically. [Title screen update notifications](getting-started.md#update-notifications)

## LAN VS authorization

Choose **LAN VS** from Title. If Windows prompts for access, check the application name and executable path against your current installation. Allow only intended access on a trusted **Private** network.

PROJECT OT leaves firewall rules and Windows network profiles under your control. Keep Windows Firewall enabled. Avoid broad exceptions.

If stations cannot connect, check app permissions on both PCs. A fresh extraction can change the executable path. Choose **Retry** after correcting access. [Direct Connect](lan-vs.md#direct-connect) helps when discovery fails and still requires network permission.

## Solo and same-PC Local VS

Solo needs no LAN opponent. Local VS connects both cabinets on one PC using loopback. If Windows prompts unexpectedly, check which application requested access. Record mode, executable path and time for your own troubleshooting. Remove personal details before sharing.

[LAN troubleshooting](troubleshooting.md#lan-stations-cannot-connect) · [Compatibility](known-issues.md)
