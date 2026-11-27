# Network map

> Subnets below are examples or sanitized. Don't publish your public IP or DDNS hostname.

## VLANs

| VLAN | Name | Subnet | Purpose |
|---|---|---|---|
| TODO | LAN | 10.0.10.0/24 | Trusted home devices |
| TODO | LAB | 10.0.20.0/24 | Proxmox VMs and containers |
| TODO | MGMT | 10.0.99.0/24 | Proxmox UI, switch and firewall management |
| TODO | VPN | 10.0.50.0/24 | Remote VPN clients |

## Firewall policy summary
<!-- Plain-English rules, e.g. "LAB can't reach LAN", "VPN clients can reach MGMT only", "only the runner can reach the prod servers over SSH". -->

## Physical layout
<!-- Modem → firewall → switch → host. Which ports carry which VLANs. -->
