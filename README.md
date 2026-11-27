# 🖥️ Homelab

My Proxmox VE environment. It runs my network edge, monitoring and logging, file sharing, and the self-hosted CI runners that deploy my production apps. Each project below covers the design, the build, sanitized configs, and what broke along the way.

## Architecture

```mermaid
flowchart TB
    internet(("Internet"))
    remote(["Remote devices"])

    subgraph PVE["Proxmox VE host"]
        pf["pfSense<br/>firewall · VPN"]
        lan{{"LAN / VLANs"}}
        siem["SIEM"]
        mon["Observability<br/>Prometheus · Grafana · Loki"]
        files["Nextcloud + Linux file share"]
        runner["GitHub Actions runner"]
        web["Portfolio website"]
        trader["Claude AI Trader"]
        ai["Local AI VM<br/>GTX 1070 Ti passthrough"]

        pf --> lan
        lan --> siem
        lan --> mon
        lan --> files
        lan --> runner
        runner -. deploys .-> web
        runner -. deploys .-> trader
        runner -. deploys .-> ai
    end

    internet --> pf
    remote -. VPN .-> pf
```

## Hardware

| Component | Spec |
|---|---|
| CPU | TODO |
| RAM | TODO (see [DDR4 troubleshooting](docs/troubleshooting/ddr4-memtest.md)) |
| Storage | TODO |
| GPU | NVIDIA GTX 1070 Ti, passed through to the Local AI VM |
| NIC(s) | TODO |
| Hypervisor | Proxmox VE TODO |

More detail, including BIOS settings and the GPU passthrough steps, is in [docs/hardware.md](docs/hardware.md).

## VMs and containers

| ID | Name | Type | OS | vCPU | RAM | Role |
|---|---|---|---|---|---|---|
| TODO | pfsense | VM | pfSense CE | | | Firewall, routing, VPN |
| TODO | siem | | | | | Security event collection |
| TODO | monitoring | | | | | Prometheus, Grafana, Loki |
| TODO | nextcloud | | | | | Nextcloud |
| TODO | fileshare | | | | | Linux file share |
| TODO | runner | | | | | Self-hosted GitHub Actions runner |
| TODO | portfolio | | | | | Portfolio website |
| TODO | ai-trader | | | | | Claude AI Trader |
| TODO | local-ai | VM | | | | Local AI, GPU passthrough |

## Projects

| # | Project | Covers |
|---|---|---|
| 01 | [Networking](01-networking/) | pfSense, VLANs, VPN, SIEM |
| 02 | [Observability](02-observability/) | Prometheus metrics, Grafana dashboards, Loki logs |
| 03 | [File sharing](03-file-sharing/) | Nextcloud, Linux shares |
| 04 | [CI runners](04-ci-runners/) | Self-hosted runners that deploy to 3 production servers |

**Troubleshooting:** [Faulty DDR4: isolating a bad stick with memtest](docs/troubleshooting/ddr4-memtest.md)

**Network reference:** [docs/network-map.md](docs/network-map.md)

## Apps deployed from this lab

- [portfolio-website](https://github.com/USERNAME/portfolio-website)
- [claude-ai-trader](https://github.com/USERNAME/claude-ai-trader)
- [local-ai-lab](https://github.com/USERNAME/local-ai-lab)

## A note on configs

Everything in `configs/` is sanitized. Public IPs, hostnames, keys and credentials are removed or replaced with placeholders, and every push is scanned for secrets.
