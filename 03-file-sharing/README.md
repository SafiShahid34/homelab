# 03 · File sharing and storage

I had two goals for my file server. First, I wanted one central place for my files and documents, so my laptop, desktop and phone all work from the same copies instead of each device keeping its own. Samba gives me that as a shared drive I can open right in Windows Explorer. Second, I wanted my own cloud storage for photos and videos, without handing them to a big provider. Nextcloud gives me that same "upload from my phone" convenience, but everything stays on hardware I own. Both run on the same Debian VM, the File Server, and building it was also my way to learn how storage really works underneath: disks, partitions, virtual drives and backups.

Getting the services running was the easy part. The harder question was what I'd actually get back if something failed. In Proxmox, the File Server looks like one server, but its operating system, its files and its database don't all live in the same place. A backup that only captured the boot disk would give me a working Linux server with none of the data I built it for. Mapping out where everything lives ended up shaping every decision below.

## 1 · Where my data actually lives

```mermaid
flowchart TB
    subgraph host["Proxmox host · Dell OptiPlex 7060"]
        ssd[("250 GB SSD")]
        hdd[("8 TB HDD")]
    end

    subgraph vm["File Server · Debian 13 VM"]
        boot["Boot disk · 16 GB<br/>Debian 13"]
        subgraph datadisk["Data disk · 1 TB"]
            p1["Samba partition<br/>~466 GB"]
            p2["Nextcloud partition<br/>~186 GB"]
            p3["Unallocated<br/>~372 GB"]
        end
    end

    ssd --> boot
    hdd --> datadisk
    p1 --> smb["Samba share<br/>Windows network drive"]
    p2 --> nc["Nextcloud stack<br/>app · database · Docker storage"]
```

The Proxmox host has two drives with two jobs. The 250 GB SSD runs Proxmox and the operating systems of my VMs. The 8 TB HDD holds bulk storage: VM data disks, ISOs and local backups.

The File Server gets one disk from each. Its 16 GB boot disk on the SSD runs Debian 13, and its 1 TB data disk on the HDD holds everything worth keeping. Inside Debian, I split the data disk into separate partitions for Samba and Nextcloud, because they grow differently: copying a big folder from my laptop shouldn't eat the space Nextcloud's database needs. I left about 372 GB unallocated instead of guessing which service will need it first.

Two settings make the VM easier to recover and safer to use:

- **It boots even if the data disk is missing.** If that disk dies or gets disconnected, Debian still starts instead of hanging at boot, so I can log in and fix it. The catch is that a running VM doesn't prove my files are there, so I check that the disk is mounted, not just that the VM is up.
- **Files on the share can't do anything sneaky.** The share is mounted with `nodev` and `nosuid`, so a file on it can't pretend to be hardware or run with admin rights, even if someone uploads one built to try. It just holds files.

All of this gives me flexibility, but not redundancy. Both partitions still sit on the same physical HDD, and that's the biggest gap I'm working to close (see the last section).

## 2 · Samba: a Linux share I open from Windows

For everyday work on my laptop, I wanted to open a folder in Explorer, move files around and close it. Samba makes a Linux server look like a normal Windows network drive by speaking **SMB**, the file-sharing protocol Windows already uses. Windows never knows it's talking to Linux. It just sees a shared folder.

### Connecting the storage, layer by layer

The trickiest part wasn't Samba itself. It was making sure each layer of storage lined up with the next. A file I save in Explorer passes through several of them before it lands on a physical disk:

> **Proxmox virtual disk** → **disk inside Debian** → **partition** → **mounted folder** → **Samba share**

I created the virtual disk in Proxmox on the HDD and attached it to the File Server as a second drive. Inside Debian, I identified the new disk carefully before touching it, since partitioning the wrong one would have wiped the operating system. Then I partitioned and formatted it, mounted each partition to its own folder, and pointed Samba at a folder on that mount, so the share lives entirely on the HDD and never touches the boot disk. I set the mounts to reference each partition by its unique ID rather than a device name, because device names can change between reboots, and I didn't want the wrong partition ending up in the wrong place.

After every step, I verified the layer below before building the next one, finishing with a test file from Windows to confirm it landed on the right partition.

### Locking it down

A file share is an easy thing to leave too open, so I secured it at several levels:

- **Network:** the share is only reachable from my Home network. Remote access goes through my private VPN, never the open internet.
- **Accounts:** only a dedicated account can connect, with no guest access.
- **File permissions:** files in the share are private to their owner, so other accounts on the server can't read them.
- **The partition:** it's mounted as pure storage, so Linux ignores anything on it that could be used to gain elevated privileges.

### Reaching the share remotely

When I'm away, my laptop connects to the share through Tailscale, my private VPN, so I never had to expose Samba to the internet. It's the same share and the same account I use at home: a document I edit remotely is the same file on the Samba partition, not a synced copy. Windows file sharing doesn't encrypt its traffic the way a website does, but everything inside the VPN tunnel is encrypted, so my files are protected in transit. The trade-off is speed. Windows file sharing is "chatty" over long distances, so remotely I use the share for documents rather than large files.

### A troubleshooting moment

I set up a second Samba account just for backups, but when I opened the backup folder from Windows with it, access failed. The account and password were fine. The catch is that Windows only allows one account per server at a time. It still had a background connection open from my everyday account, so it kept using that one instead of switching. Checking the active sessions on the File Server confirmed it: my PC was still signed in as the everyday account. Closing that connection and reconnecting with the backup account fixed it.

Keeping the two accounts separate is deliberate. My everyday account needs full control over my files, while the backup account can only drop off new backups, so it could never touch or erase my backup history.

## 3 · Nextcloud: web and phone access

Samba covers the mapped drive. Nextcloud adds a web interface and a phone app, with **its own** storage. They're separate services, so a file I drop into the Samba share doesn't automatically appear in Nextcloud.

### Running it in Docker

Instead of installing Nextcloud, a web server and a database directly on Debian, I ran it with **Docker Compose**: one file describes the whole stack, and Docker runs each piece in its own container.

```mermaid
flowchart LR
    user["Browser · phone app"] --> app

    subgraph docker["Docker Compose · private container network"]
        app["Nextcloud<br/>web + app"]
        db["MariaDB<br/>database"]
        redis["Redis<br/>cache"]
        cron["Cron<br/>background jobs"]
        app --> db
        app --> redis
        cron --> db
    end

    subgraph disk["Nextcloud partition · HDD"]
        files["App, config<br/>+ user files"]
        dbdata["Database files"]
    end

    app --- files
    db --- dbdata
    cron --- files
```

| Container | Its job |
|---|---|
| Nextcloud 34 (Apache) | Serves the web interface and the mobile app |
| MariaDB 11.4 | Stores Nextcloud's database, which has to match the files on disk when restoring |
| Redis 7.4 | Caching, to keep Nextcloud responsive |
| Cron | Runs Nextcloud's background jobs on a schedule, so they don't depend on someone having the page open |

A few choices made this setup easier to run and safer:

- **Only the front door is open.** The containers talk to each other on a private Docker network. Only Nextcloud's web interface is reachable from outside it, so the database and cache are never directly exposed.
- **The data lives outside the containers.** Containers are meant to be disposable, so I mapped Nextcloud's files and the database to folders on the Nextcloud partition. I can delete and recreate any container, for example to update it, and nothing is lost.
- **Everything stays on the HDD.** Even Docker's own storage (its images and internal volumes) lives on the Nextcloud partition. If I'd moved only the uploads folder, the database and Docker layers would have kept growing on the 16 GB boot disk. It also made the backup gap obvious: a copy of the boot disk alone captures none of Nextcloud.
- **Pinned versions.** Each container uses a specific major version instead of "latest", so updates happen when I choose them. That matters for Nextcloud, which has to be upgraded one major version at a time.
- **Health checks.** The containers report their own health, so I can quickly tell whether the app, database and cache are running properly.

### Reaching it from anywhere

This is what makes Nextcloud feel like a real cloud service. Away from home, my phone connects through Tailscale and reaches Nextcloud at a secure HTTPS address that's never exposed to the internet. Photos and videos I upload on cellular land directly on the Nextcloud partition at home, in the same account I use on my home network, with no third-party cloud holding a copy. Getting the iPhone app to sign in took one fix: Nextcloud didn't realize it was being reached securely, so it handed the app insecure links, and setting its `overwriteprotocol` option to `https` solved it. Large uploads are slower over cellular than at home, but my files never leave hardware I own. The full VPN setup is in the [networking project](../01-networking/).

## 4 · Backups and long-term retention

When I audited the server, there were no backup jobs, no backup scripts and no backup files. Worse, the 1 TB data disk was excluded from Proxmox's VM backups, so even a standard backup job would have missed every Samba file and the whole Nextcloud stack.

I split the problem in two:

1. **Recover the lab's configuration.** That means pfSense and Proxmox, the setup that runs everything. This part is built and running.
2. **Recover the data itself.** That means the VMs' disks, the Samba files and Nextcloud. This part is next.

I started with configuration because it's what would take longest to recreate. If the whole lab were destroyed, I could install Proxmox and pfSense on new hardware and restore my firewall rules, network layout and VM definitions right away, instead of rebuilding everything from memory. These backups bring back the *structure* of the lab. The VMs' disks and my files aren't covered yet.

### How the configuration backups flow

```mermaid
flowchart LR
    subgraph mgmt["Management network"]
        fw["pfSense<br/>config"]
        pve["Proxmox<br/>config"]
        local["Local copies · SSD<br/>keep 4"]
        enc["Encrypt<br/>with age"]
    end

    drop["File Server drop folder · HDD<br/>keeps every backup"]
    b2["Backblaze B2 · off-site<br/>1-year retention"]
    acb["pfSense Auto<br/>Config Backup"]

    fw -->|"weekly"| local
    pve -->|"weekly"| local
    local --> enc
    enc -->|"write-only"| drop
    drop -->|"weekly restic"| b2
    fw -.->|"on every change"| acb
```

Every week, the management side of the lab saves the pfSense configuration and Proxmox's host settings and VM definitions, and keeps the last four copies on the SSD. Each new backup is copied, encrypted with `age` and handed to a protected drop folder on the File Server, which keeps **every** backup indefinitely. They're only a few megabytes each, so the full history can grow for years. A weekly `restic` job also sends that folder to a private Backblaze B2 bucket, which keeps an off-site copy of the past year. Separately, pfSense's built-in Auto Config Backup saves an encrypted copy every time I change the firewall.

A few decisions made this design safer than "copy the files somewhere":

- **Encrypt before anything leaves Management.** A firewall config can contain password hashes, certificates and VPN keys. Encrypting with a public key means the backups can be created automatically, but only the matching private key can open them. That key has an offline recovery copy, so losing the Proxmox host doesn't lock me out of my own backups.
- **Write-only delivery.** The credential that delivers backups to the File Server can drop new files, but it can't read, change or delete anything already there. If the Proxmox host were ever compromised, it couldn't wipe the history I'd need to recover it.
- **A complete history at home, a year off-site.** The File Server holds every version I've ever made, and Backblaze covers the case where the whole server is gone.
- **Scoped cloud access.** The B2 credential only works on that one bucket, and restic adds a second layer of encryption on top.

### Which copy saves me from what

| If this happens… | I restore from… |
|---|---|
| I break a firewall rule or a setting | The local copy on the SSD, the fastest option |
| I change the firewall between weekly runs | pfSense Auto Config Backup |
| I need a configuration from months or years ago | The File Server's full history |
| The SSD dies | The encrypted copy on the File Server, on a different physical drive |
| I lose the whole server (fire, theft, both drives) | Backblaze B2, up to a year back |

### What I actually tested

I tested the encrypted handoff with real pfSense and Proxmox backups. For pfSense, I took the encrypted file from the File Server, decrypted it, and compared the result byte for byte with the original configuration. That proved more than "a file showed up in a folder": I had the right recovery key, and what came back exactly matched what went in.

To restore, I pick a backup from before the change I need to undo. I take it from the File Server, which has the full history, or pull it from B2 with restic if the File Server itself is gone, then decrypt it. pfSense's config imports through its Backup & Restore page, and for Proxmox I copy back the files I need, including the VM definitions to recreate each VM.

To be clear about the scope: that was a file-level recovery test, not a full rebuild of the hypervisor or a disaster-recovery drill from B2. And cloud recovery depends on three things I keep safe offline: the B2 credentials, the restic password and the `age` private key. Extra copies of encrypted files don't help if I lose the keys that open them.

## What still depends on a single hard drive

My lab's configuration has off-site backups, but my Samba and Nextcloud data still lives on one physical HDD. If it failed, I could rebuild the lab's structure, but not a single document or photo. Next steps:

- **Add a second drive**, either as a mirror or a dedicated backup target, so my data and its backups never share one disk.
- **Split storage across multiple file servers**, keeping personal files, photos and backups on separate disks, so one failure stays contained.
- **Back up the data itself.** I've held off for now, since my library is small and off-site costs grow with it. I'll revisit it once a second drive is in place.
- **Back up the VMs' OS disks**, add disk health monitoring, and retire the old file server VM.
