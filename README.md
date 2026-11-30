# 🖥️ Homelab

This is my homelab: a small Dell OptiPlex 7060 SFF that runs a lot more than it probably should. It runs Proxmox VE 9, which splits one machine into a bunch of virtual servers, each with its own job.

Everything sits behind a pfSense firewall that carves the network into six VLANs. My apps, CI runner, monitoring and patching each get their own segment, and pfSense decides what's allowed to talk to what. On top of that I run Prometheus, Grafana and Loki to keep an eye on everything, a file server for my own cloud storage, and a self-hosted GitHub runner that deploys my projects automatically whenever I push code.


| # | Projects | Covers |
|---|---|---|
| 01 | [Networking](01-networking/) | pfSense, VLANs, SSIDs, VPN, SIEM (Future) |
| 03 | [File sharing](03-file-sharing/) | Nextcloud, Samba (SMB) share, long-term backups |

## Background


This whole thing started small. I was learning networking, so I picked up a switch to practice on, and pretty quickly figured out a switch on its own can only teach you so much. I had an old OptiPlex I'd picked up from a previous job, so I threw in more RAM and an SSD and turned it into a server

From there it snowballed. One server became a portfolio site, then a file server, and once I had real stuff running I needed patching and monitoring to keep it all healthy. Along the way it picked up an 8 TB hard drive and even more RAM

I got into this for networking and nothing else, but it opened the door to Linux, hypervisors, containers, cloud, and actually deploying apps with CI/CD. Not bad for an old office PC. And I'm not done yet: future plans include a SIEM, a local AI model, and CPU/RAM upgrades for more resources

This repo documents my homelab's architecture, the design decisions behind it, and my thoughts as it keeps evolving, with case studies of the builds along the way

## Architecture

```mermaid
flowchart TB
    internet(("Internet")) -->|"WAN · NIC 1"| pf["pfSense Server<br/>firewall · router"]

    subgraph V1["VLAN 1 · LAN (NIC 2)"]
        fs["File Server"]
    end

    subgraph V2["VLAN 2 · Apps"]
        app["Website Server"]
    end

    subgraph V3["VLAN 3 · CI"]
        runner["GitHub Runner"]
    end

    subgraph V4["VLAN 4 · Trading"]
        trader["Claude Trader"]
    end

    subgraph V5["VLAN 5 · Monitoring"]
        mon["Monitoring Server"]
    end

    subgraph V6["VLAN 6 · Patching"]
        patch["Patching Server"]
    end

    pf --> V1 & V2 & V3 & V4 & V5 & V6
    pf -->|"NIC 3"| nic3["<br/><br/><br/>"]
    V1 -->|"NIC 2"| sw["Cisco 2960X"]
    sw --> ap["Ubiquiti AP"]
    runner -.->|"deploys"| app
    runner -.->|"deploys"| trader

    style nic3 fill:none,stroke:none
```

## Hardware

| Component | Spec |
|---|---|
| Host | Dell OptiPlex 7060 SFF |
| CPU | Intel Core i5-9500, 6 cores / 6 threads, 3.0 GHz |
| RAM | 48 GB DDR4-2666 (2×8 GB Micron + 2×16 GB Crucial) |
| Storage | Samsung 850 EVO 250 GB SSD (Proxmox + VM disks) · Seagate 8 TB HDD (bulk storage) |
| GPU | Intel UHD 630 (integrated) |
| NIC 1 | onboard NIC |
| NIC 2 | Intel I350 port 1 |
| NIC 3 | Intel I350 port 2 |
| Hypervisor | Proxmox |

## VMs and containers

No LXCs yet.

| Name | OS | vCPU | RAM | Status | Role |
|---|---|---|---|---|---|
| Monitoring Server | Debian 13 | 1 | 4 GB | Running | Prometheus, Grafana, Loki |
| pfSense Server | pfSense CE | 1 | 2 GB | Running | Firewall, routing, VLANs |
| Patching Server | Debian 13 | 1 | 2 GB | Running | Patch management |
| Website Server | Debian 13 | 1 | 2 GB | Running | Application server |
| GitHub Runner Server | Debian 13 | 1 | 2 GB | Running | Self-hosted GitHub Actions runner |
| Claude Trader Server | Debian 13 | 1 | 4 GB | Running | Claude AI Trader |
| File Server | Debian 13 | 1 | 4 GB | Running | Nextcloud + Linux file share |
<!-- | siem | – | – | – | Planned | SIEM | -->
<!-- | local-ai | – | – | – | Planned | Local AI (GTX 1070 Ti) | -->
### Why Debian for everything?

Every VM except pfSense runs Debian 13, on purpose. One OS means one patching routine, one package manager and one way of managing services, so admin work stays boring. That's exactly what I want for these servers, because boring here means reliable.

I also picked Debian for its size. A minimal install with no desktop gives me a stripped-down base where I add only the tools each server needs. Less running means less to patch and lighter VMs, which lets me make the most of my compact SSD. pfSense is the exception, since it's a firewall appliance with its own FreeBSD-based OS.

## Upgrades

**RAM:** I have a 32 GB kit that I'll be putting through a full memtest soon. If it passes every test, it goes in, and the testing and install will get written up here as a future case study.

**CPU:** I'm planning a processor upgrade for more cores, so I can run more VMs. It also lays the groundwork for the local AI VM I have planned.

**External storage:** Still brainstorming, but the goal is redundancy. Right now all my file data lives on a single hard drive, so if that drive fails, everything on it goes with it. An external storage setup would give me a second copy to back up to, so one dead drive doesn't mean lost data.

## A note on configs

Everything in `configs/` is sanitized. Public addresses, hostnames, keys and credentials are removed or replaced with placeholders, and every push is scanned for secrets
