---
type: changed
---
Cloudflare DNS record creation and replacement for private and non-public server IP addresses

- Servers with private, reserved, CGNAT, or link-local IP addresses can publish A and AAAA records through Cloudflare, and those records are always created or replaced as DNS-only regardless of the `Proxy DNS records through Cloudflare` setting
