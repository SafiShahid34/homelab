# 01 · Networking

I got the OptiPlex because I wanted something to plug into my switch and practice networking on. At first, having my laptop and a couple of VMs on the same LAN was enough. Then I started hosting my website, added a GitHub Actions runner to deploy it, and started building out a File Server. By the time I added monitoring and patching, I had a few different problems: the runner needed to reach my application servers, my phone needed to reach my files, and neither one needed access to the Proxmox admin page.

That's what pushed me to rebuild the network around pfSense. I split the workloads across separate Proxmox bridges, gave Management its own physical port, and wrote firewall rules based on which side is allowed to start each connection. Now each server lives on its own segment and can only reach what it actually needs, while the admin pages for Proxmox and pfSense sit on a network that nothing else can touch. The only ways in are the dedicated management port or my admin laptop, so a compromised server or device on Wi-Fi can't get anywhere near the controls for the whole lab.

Once that foundation was in place, I used it for three things I wanted at home: filtering ad domains at the resolver, giving one Wi-Fi network its own Proton VPN exit, and reaching my files from my phone without opening Nextcloud to the public internet.

<br>

<div align="center">

| # | Section | Covers |
|---|---|---|
| 1 | [pfSense, segmentation and the management network](#1--pfsense-segmentation-and-the-management-network) | Proxmox bridges, management port, firewall rules, what broke |
| 2 | [Network-wide DNS ad blocking](#2--network-wide-dns-ad-blocking) | pfBlockerNG, DNSBL, null blocking, limits |
| 3 | [A second Wi-Fi network through Proton](#3--a-second-wi-fi-network-that-exits-through-proton) | VLAN 50, Catalyst 2960X trunks, UniFi SSIDs, WireGuard, kill switch |
| 4 | [Remote access with Tailscale](#4--remote-access-to-the-file-server-with-tailscale) | Tailscale Serve, Nextcloud, SMB share, troubleshooting |
| 5 | [Scripts](#5--scripts) | PHP, Terraform, JSON, Python |
| – | [SIEM](#pending--siem) | Wazuh (future) |

</div>

<br>

## 1 · pfSense, segmentation and the management network

The pfSense Server runs as a VM on my Dell OptiPlex 7060 SFF. The onboard Intel I219-LM connects to the modem. An Intel I350 dual-port card handles the other two physical connections: NIC 2 goes to my Cisco switch for Home, and NIC 3 gives me a dedicated way into Management.

The server networks are virtual. Each one has its own Proxmox bridge and a pfSense interface acting as its gateway. I use **VLAN 1–6** as segment labels throughout this repo, but the internal bridges don't need 802.1Q tags to stay separate. **VLAN 50** is the exception: it needs a tag because the VPN SSID shares a physical uplink with regular Home Wi-Fi.

```mermaid
flowchart TB
    internet(("Internet")) -->|"WAN · NIC 1"| fw["pfSense Server"]

    subgraph home["VLAN 1 · Home / LAN"]
        sw["Cisco 2960X"] --> ap["Ubiquiti access point"]
        sw --> laptop["Wired laptop"]
        fs["File Server"]
    end

    subgraph servers["Internal Proxmox bridges"]
        app["VLAN 2 · Website Server"]
        ci["VLAN 3 · GitHub Runner Server"]
        trade["VLAN 4 · Claude Trader Server"]
        mon["VLAN 5 · Monitoring Server"]
        patch["VLAN 6 · Patching Server"]
    end

    subgraph mgmt["Management · dedicated bridge"]
        port["NIC 3 · physical admin access"]
        pve["Proxmox management"]
    end

    fw -->|"NIC 2 · Intel I350"| sw
    fw -->|"Home bridge"| fs
    fw --> app & ci & trade & mon & patch
    fw --> mgmt
    ci -.->|"Deploys website"| app
    ci -.->|"Deploys trader"| trade
```

The solid lines show where each network connects. The dotted arrows show two connections I actually use: the GitHub Runner Server on VLAN 3 pushes configuration to the Website Server on VLAN 2 and the Claude Trader Server on VLAN 4. Those arrows don't represent extra cables or a bridge joining the three networks. When a workflow runs, the runner sends traffic to its gateway, pfSense routes it to the destination segment, and the target replies over that connection. Keeping CI on its own bridge gives me a place to control deployment access without putting the runner on either application's network.

### Moving management off Wi-Fi

Before the change, the Proxmox web UI and pfSense admin page were reachable from Home. Proxmox also still had an admin address on the modem side from the original install. Adding a Management subnet without removing those addresses would have left the old paths open.

I gave NIC 3 its own Proxmox bridge, added an interface and DHCP subnet on pfSense, and moved the Proxmox host's admin address and default gateway there. I updated `/etc/hosts` so the Proxmox hostname resolved to its new address, then removed the old addresses from Home and the modem side. The File Server, access point and regular Wi-Fi devices stayed on Home.

The dedicated port earned its keep almost immediately. After locking down the firewall, I lost admin access from ordinary Wi-Fi. That was the behavior I wanted, and plugging into NIC 3 gave me a way back in without undoing the rules.

### Who can start a connection?

I built the rules around what a device actually needs to do. A phone needs DNS from pfSense. It doesn't need the pfSense login page. A server may need internet access for updates without needing any access to the hypervisor.

| Source | Rule logic | Reason |
|---|---|---|
| Regular Home devices | Allow DNS to pfSense, then block access to pfSense itself, Management and the modem subnet. | Home keeps name resolution without exposing the admin interfaces. |
| Admin laptop on Home | Two pass rules above the Home blocks allow my laptop's mapped Ethernet addresses to reach pfSense and Management. | I can administer the lab from my desk without granting that access to every Home device. |
| Server segments | Inbound floating rules marked **quick** block access to Management and to pfSense admin ports: SSH, HTTP and HTTPS. | The servers keep DNS and internet access, but can't use those paths to administer the infrastructure. |
| Dedicated Management port | Gives me a physical connection to the admin subnet. | I can recover when a Home rule or laptop DHCP mapping doesn't behave as expected. |

My laptop has two Ethernet adapters. I gave each one a DHCP static mapping and put both addresses in an `ADMIN_HOSTS` alias. The exception is tied to those wired addresses; it doesn't follow my laptop onto Wi-Fi. I grouped the pfSense admin ports in an `ADMIN_PORTS` alias and disabled the LAN anti-lockout rule so it wouldn't override the restriction I had just built.

I use the same question for the other server networks: which machine starts the conversation? When a host ships logs, the host starts the connection and the Monitoring Server receives it. When Prometheus scrapes an exporter, the Monitoring Server starts the connection instead. For patching, the Patching Server is the intended initiator and the managed host replies. That distinction matters on a stateful firewall: allowing a host to answer a request doesn't require giving it permission to start a new session in the opposite direction. Across all of those segments, I keep the same management boundary: a workload that can deploy an app, send logs or fetch updates still doesn't need access to the Proxmox UI or pfSense admin ports.

I applied the lockdown with small PHP scripts over SSH using pfSense's configuration functions to read the existing rules, update them, save the configuration and reload the filter. I tested from the client side as well. Seeing the admin page time out from Home and then opening it from Management told me more than a successful save alone.


### What broke

- **Proxmox wouldn't attach the new network card to pfSense.** I'd created the new Management bridge, but Proxmox keeps network changes pending until you click *Apply Configuration*, so the bridge didn't exist yet. Once it was applied, pfSense still couldn't see the new card until I fully shut the VM down and started it again from Proxmox. A reboot from inside pfSense isn't enough.
- **Scripts I pasted into pfSense just hung.** pfSense's default shell is `tcsh`, and my scripts were written for `sh`, so `tcsh` never recognized where they ended. Typing `sh` first and then pasting fixed it.
- **A DHCP reservation doesn't replace an existing lease.** I reserved a fixed address for my laptop in pfSense, but the laptop kept the address it already had, and pfSense kept honoring the old lease. The reservation only took effect after I deleted that lease, restarted the DHCP service, and had the laptop request a new address.
- **The type of failure told me where to look.** Right after the lockdown, the Proxmox web UI wouldn't load from the Home network. Chrome waited about 30 seconds and then showed `ERR_TIMED_OUT`. pfSense's *block* action silently drops packets, so a timeout pointed to the firewall. A crashed or stopped service would have refused the connection instantly instead. Testing from the management port confirmed it: the page loaded immediately, so Proxmox was healthy, and the rule was doing exactly what I'd designed it to do.


## 2 · Network-wide DNS ad blocking

I already had most of the plumbing for network-wide ad blocking: my clients used pfSense for DNS, and the Home firewall rules allowed DNS to the firewall while blocking access to its admin services. I installed **pfBlockerNG-devel**, ran the wizard across the internal interfaces, and configured the localhost virtual IP required by DNSBL. That put filtering at a point my devices were already using. I didn't have to install anything on each phone or laptop.

The easiest way to see how it works is to follow a page load. Say I open a news site. My browser asks pfSense for the site's address and gets a normal DNS answer, so it can load the article. The page then asks the browser to fetch an ad from a different domain. That's a second DNS lookup. If the ad domain is on a DNSBL list, pfSense returns a null IPv4 answer for that name. The article still loads, but the browser can't reach the ad server. pfSense makes that decision from the domain being requested; it doesn't need to inspect the contents of the HTTPS page.

My first setup made some pages feel slower. DNSBL was directing blocked requests toward a block page, but my firewall lockdown prevented Home clients from reaching that page. The browser ended up waiting on a connection I'd deliberately blocked. I switched DNSBL to **Null Blocking (logging)** so the ad request would fail immediately and I'd still have a log entry to check. I verified it with `nslookup` against pfSense, then opened news sites and saw blank ad slots. The lookup confirmed why the slots were blank.

That also explains the limits. If a YouTube ad and the video come from the same domain, DNSBL sees the same name for both. Blocking it risks breaking playback; there's no separate ad hostname for the resolver to reject. And DNSBL only sees requests that reach pfSense. Chrome used my resolver with its OS-default DNS setting, but a browser configured to send DNS-over-HTTPS queries to an external resolver can bypass the filter.

<p align="center">
  <img src="screenshots/cmd.png" width="40%" alt="nslookup of an ad domain returning 0.0.0.0 from pfSense">
  <img src="screenshots/ads.png" width="46%" alt="News page with the ad slot left blank">
</p>
<p align="center"><em>Left: pfSense answers an ad domain with 0.0.0.0. Right: the page loads, but the ad slot stays empty.</em></p>

## 3 · A second Wi-Fi network that exits through Proton

I wanted to be able to change my internet exit just by switching Wi-Fi networks. My regular Home SSID keeps using my ISP. For the second SSID, I chose a Proton WireGuard endpoint in Mexico. The idea is that a phone or laptop can join that network without installing a VPN client: the AP identifies its traffic, the switch carries it to pfSense, and pfSense handles the tunnel. Mexico is the exit I configured; verifying the public exit from a wireless client is part of my end-to-end test.

```mermaid
flowchart TB
    home["Home SSID"] -->|"Native · untagged"| ap["Ubiquiti access point"]
    vpn["VPN SSID"] -->|"Tagged · VLAN 50"| ap
    ap -->|"PoE injector and patch panel"| sw["Cisco 2960X"]
    sw -->|"Server uplink · native Home + VLAN 50"| bridge["NIC 2 · Proxmox LAN bridge"]
    bridge --> lan["pfSense · Home interface"]
    bridge --> wifi["pfSense · VPNWIFI"]
    lan --> isp["Regular ISP exit"]
    wifi -->|"Policy route + outbound NAT"| wg["PROTONWG · WireGuard"]
    wg --> proton["Proton exit"]
```

There are two pfSense interfaces because there are two different routing decisions here. `VPNWIFI` is the client-facing side: it's VLAN 50 on the existing LAN adapter, and it's where pfSense first sees a packet from the VPN SSID. This is where I can block that client from reaching Home or Management. `PROTONWG` is the tunnel-facing side: once a packet passes the client rules, the policy route selects the Proton gateway and outbound NAT translates the client's address to the tunnel address. The encrypted WireGuard traffic still leaves through my physical WAN to reach Proton. I didn't have to change the default gateway for the house.

### Getting VLAN 50 from the AP to pfSense

My first attempt was to add another tagged virtual NIC to the running firewall VM. Proxmox rejected the hotplug even though the LAN bridge had a physical member. I used a VLAN 50 interface on pfSense's existing LAN adapter instead. That let pfSense receive both untagged Home traffic and tagged VPN traffic over the same link.

The harder problem turned out to be a switch-port label. I trusted a port description that suggested it led to the PoE equipment. It was actually my laptop. Home Wi-Fi went down during the change, and I had to go back to the physical connections. The corrected map was:

| Cisco port | Actual endpoint | Intended configuration |
|---|---|---|
| Port 3 | Server uplink | Trunk: native Home plus tagged VLAN 50 |
| Port 5 | Wired laptop | Access port on Home |
| Port 7 | Ubiquiti AP through the patch panel and PoE injector | Trunk: native Home plus tagged VLAN 50 |

I'm using an older Cisco Catalyst 2960X between the OptiPlex and the Ubiquiti AP. The switch configuration comes down to three ports: the server and AP uplinks need to be static 802.1Q trunks carrying native VLAN 1 and tagged VLAN 50; the wired laptop stays on an access port in VLAN 1. I set the trunks explicitly rather than relying on negotiation. The patch panel and PoE injector are just part of the physical AP run. The injector supplies power; the AP and switch handle the VLANs.

In the UniFi Network panel, I mapped the regular SSID to **Native Network** and selected **Home-VPN (VLAN 50)** for the second SSID. Both can use the same AP and the same 2.4 and 5 GHz radios. The important setting is the network attached to each SSID: it tells the AP whether to send the client's traffic untagged or add the VLAN 50 tag on its wired uplink. UniFi doesn't need the Proton keys or a routing rule. Its job ends at putting the client on the right network.

### Routing, NAT and the kill-switch design

I kept the ISP as the default IPv4 gateway for the house. On pfSense I configured a WireGuard peer for Proton, then added a hybrid outbound NAT rule for the VPN Wi-Fi subnet on `PROTONWG`. NAT translates the client's source address to the tunnel address. The firewall rule selecting the Proton gateway is what chooses the route.

I prepared the VPN Wi-Fi rules in this order:

| Order | Intended behavior |
|---|---|
| 1 | Block IPv6. This SSID design is IPv4-only. |
| 2 | Allow plain DNS to Proton's resolver through the tunnel. This exception has to come before the internal-address block. |
| 3 | Block clients from reaching pfSense itself. |
| 4 | Block destinations on internal networks, including Home and Management. |
| 5 | Block other plain DNS so clients can't simply select a different resolver on port 53. |
| 6 | Allow remaining IPv4 internet traffic through the Proton gateway. |
| 7 | Block traffic left over rather than let it fall through to the regular ISP route. |

**What I verified:** WireGuard showed a recent handshake with traffic moving in both directions. I also checked the live NAT table and found the VPN subnet translating on the tunnel interface. That check caught a misleading script result: the reload had reported a warning, but the NAT rule was active.

**What I haven't called finished:** A later script generated all seven firewall entries, but generating entries isn't the same as seeing them active or testing them from a wireless client. My acceptance test is to join the VPN SSID, get a lease on its subnet, confirm a Proton public exit, and confirm Home and Management are unreachable. Then I want to take the tunnel down and try a **new** internet connection. The VPN client should lose internet while regular Home Wi-Fi keeps working. That last check is what proves the kill switch; a healthy handshake doesn't.

## 4 · Remote access to the File Server with Tailscale

The other VPN solves the opposite problem. When I'm away, I want to open Nextcloud or reach my file share without publishing either service on the internet. I installed Tailscale on the **File Server** and connected my phone and Windows PC to the same private network. pfSense is still my home router, but the File Server is the endpoint for this tunnel.

```mermaid
flowchart TB
    phone["Phone · cellular"] --> tail["Private Tailscale network"]
    pc["Windows PC"] --> tail
    tail --> fs["File Server · Tailscale endpoint"]
    fs -->|"HTTPS · Tailscale Serve"| proxy["Loopback HTTP port"]
    proxy --> nc["Nextcloud · Apache container"]
    fs -->|"SMB"| smb["Samba file share"]
```

My phone, my Windows PC and the file server all run Tailscale, which puts them on a private, encrypted network of their own. When I'm out on cellular, my phone reaches the file server by its Tailscale name instead of my home network address. Tailscale tries to connect the two devices directly, and if a network along the way blocks that, it relays the traffic through its servers instead, still encrypted end to end. While troubleshooting, I noticed my phone was using a relay. That told me the tunnel itself was working, so the problem had to be on the server side, which helped me narrow things down quickly.

The two services take different paths through the tunnel. Nextcloud is a web app, so I set up Tailscale Serve to give it a proper HTTPS address on the private network. Serve accepts the secure connection from my phone and hands it to Nextcloud on the same machine, through a port I exposed only to the server itself, while devices at home keep connecting the same way they always have. The file share is simpler. Windows file sharing (SMB) connects straight through the tunnel to the share and signs in with its own credentials. It doesn't use HTTPS, but it doesn't need to, because the tunnel encrypts all of that traffic on its way across the internet.

I chose this over the traditional approach of opening ports on my firewall, and it came with trade-offs. On the plus side, nothing on my network is exposed to the internet, every connection is encrypted, and it works behind my ISP's router without any port forwarding. In return, I rely on Tailscale's service to coordinate connections, every device needs the Tailscale app, and relayed connections can be slower than direct ones. Remote traffic also reaches the file server through Tailscale rather than through pfSense, so Tailscale's device list decides who gets in, not my firewall rules. Finally, connecting gives my phone access to the file server only, not every device on my home network. That's deliberate, since it keeps a lost or compromised phone from reaching anything else.

<br>
<p align="center">
  <img src="screenshots/tail.png" width="70%" alt="nslookup of an ad domain returning 0.0.0.0 from pfSense">
</p>
<p align="center"><em>Tailscale setup</em></p>

### Why the browser worked before the app did

When I first connected my iPhone over Tailscale, the VPN connected but Nextcloud wouldn't load. I checked the pieces one at a time and found that both Nextcloud and the VPN were working fine. What was missing was the link between them: I hadn't configured Tailscale Serve, which passes requests coming in over the VPN through to Nextcloud. Once I set it up, Nextcloud loaded on my phone.

The Nextcloud iPhone app was the next hurdle. It got stuck at the "Grant access" step, even though the same login worked in the browser. Instead of resetting a password I knew was correct, I looked at what Nextcloud was sending the app, and found it was handing out insecure links because it didn't realize it was being reached over a secure connection. After I told Nextcloud it was being served over HTTPS, the app signed in, and I tested it over cellular to confirm everything was really going through the VPN.

## 5 · scripts

## Pending · SIEM

My next networking project is Wazuh on its own segment. I want agents to reach the SIEM on the ports they need without opening Management to every monitored host. I'll document collection, alerting and a tested detection here once they're running.
