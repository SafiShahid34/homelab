# 🖥️ Homelab

My Proxmox VE environment. It runs my network edge, file sharing, and the VMs that host my production apps. Each project below covers the design, the build, sanitized configs, and what broke along the way.

## Architecture

```mermaid
flowchart TB
    internet(("Internet"))
    remote(["Remote devices"])

    subgraph PVE["Proxmox VE host"]
        pf["pfSense<br/>firewall · VPN"]
        lan{{"LAN / VLANs"}}
        siem["SIEM"]
        files["Nextcloud + Linux file share"]
        web["Portfolio website"]
        trader["Claude AI Trader"]
        ai["Local AI VM<br/>GTX 1070 Ti passthrough"]

        pf --> lan
        lan --> siem
        lan --> files
        lan --> web
        lan --> trader
        lan --> ai
    end

    internet --> pf
    remote -. VPN .-> pf
```

## Hardware

| Component | Spec |
|---|---|
| CPU | TODO |
| RAM | TODO |
| Storage | TODO |
| GPU | NVIDIA GTX 1070 Ti, passed through to the Local AI VM |
| NIC(s) | TODO |
| Hypervisor | Proxmox VE TODO |

## VMs and containers

| ID | Name | Type | OS | vCPU | RAM | Role |
|---|---|---|---|---|---|---|
| TODO | pfsense | VM | pfSense CE | | | Firewall, routing, VPN |
| TODO | siem | | | | | Security event collection |
| TODO | nextcloud | | | | | Nextcloud |
| TODO | fileshare | | | | | Linux file share |
| TODO | portfolio | | | | | Portfolio website |
| TODO | ai-trader | | | | | Claude AI Trader |
| TODO | local-ai | VM | | | | Local AI, GPU passthrough |

## Projects

| # | Project | Covers |
|---|---|---|
| 01 | [Networking](01-networking/) | pfSense, VLANs, VPN, SIEM |
| 03 | [File sharing](03-file-sharing/) | Nextcloud, Linux shares |

## Apps deployed from this lab

- [portfolio-website](https://github.com/USERNAME/portfolio-website)
- [claude-ai-trader](https://github.com/USERNAME/claude-ai-trader)
- [local-ai-lab](https://github.com/USERNAME/local-ai-lab)

## A note on configs

Everything in `configs/` is sanitized. Public IPs, hostnames, keys and credentials are removed or replaced with placeholders, and every push is scanned for secrets.
