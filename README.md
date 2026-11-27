# Homelab

A small rack, two GPU workstations, and a fairly persistent list of things to fix. I run the services my household uses here, from DNS to photo storage. The little screen in the rack is how I keep an eye on them.

## Network Orrery

[![Wayfarer's engines and exposed truss in the foreground, docked to a solar-panel station in front of the gateway's bright jet](images/orrery-fleet.jpg)](projects/network-orrery.md)

That's Wayfarer, seen from the engine end. When I see it attached to the station, I know my ThinkPad or my travel router is reachable. The black hole beyond the station is my gateway. Each planet is a host, the moons are its guests and services, and three little X-15 shuttles show me which Proxmox machines carry my Talos cluster.

The P330 Tiny's Intel Arc A310 draws the scene and streams it to the Pi behind the rack screen. I can pull back to see what's answering, then move right up to the docking collar to see the panels and trusswork on the models I built. [Tour the Orrery, from Wayfarer's berth to the far side of the black hole.](projects/network-orrery.md)

## The lab

![The mini rack under my desk beside the two GPU workstations and UPS](images/desk-area.jpg)

Three Lenovo Tiny PCs run Proxmox. The fourth is my NAS. Its hostname is `p920`, but the box in the rack is a ThinkCentre M920q.

| System | CPU | RAM | What I use it for |
| --- | --- | --- | --- |
| ThinkCentre M90q Gen 5 | Core i9-14900 | 32 GB | Proxmox. The RTX 3050 goes to a Windows VM. |
| ThinkCentre M90q Gen 3 | Core i9-12900T | 32 GB | Proxmox. Jellyfin uses this Arc A310 for transcoding. |
| ThinkStation P330 Tiny | Core i7-9700T | 24 GB | Proxmox. A second Arc A310 goes to the Orrery VM. |
| ThinkCentre M920q | Core i5-8500T | 32 GB | Fedora Server, NAS, Proxmox Backup Server and admin host |
| Raspberry Pi 4 Model B | Broadcom BCM2711 | 4 GB | Moonlight client for the 1280 × 400 rack display |
| RTX 5090 workstation (32 GB VRAM) | Ryzen 9 9950X | 64 GB | Windows, llama.cpp CUDA backend |
| RTX 4090 workstation (24 GB VRAM) | Ryzen 7 7800X3D | 32 GB | Windows, llama.cpp RPC worker |

Each Proxmox host has a single-disk ZFS root pool. The NAS has an 8 TB data disk and a separate 4 TB backup disk. Both NAS disks depend on that one M920q. [Rack close-up and recovery notes](projects/proxmox.md)

### ThinkPad P1 Gen 6

My daily workstation is a Lenovo ThinkPad P1 Gen 6. It has a Core i9-13900H (14 cores, 20 threads), an RTX 4090 Laptop GPU, 64 GB of DDR5 in two 32 GB modules and a 2 TB SK hynix NVMe drive. The built-in panel is 2560 × 1600. I had Fedora 43 in my earlier inventory. The laptop now runs Fedora 44 Workstation with GNOME 50.

On the road I pair it with a GL.iNet Mudi 7 (GL-E5800). My Panorama Antennas DMM-6-60-2TS9 portable 4G/5G MiMo antenna plugs into the router's two TS-9 ports. I've seen over 1 Gb/s with this setup. Either the laptop or the router can bring Wayfarer back to its berth. [How docking works](projects/network-orrery.md#wayfarer-and-the-docking-station) · [Mudi 7 antenna ports](https://docs.gl-inet.com/router/en/4/tutorials/how_to_change_x3000_and_xe3000_antennas/) · [Panorama antenna](https://panorama-antennas.com/product/dmm-6-60-4g-5g-desk-mount-mimo-antenna-portable-antenna/)

## Linux at work and at home

I administer Red Hat Enterprise Linux (RHEL) professionally. If a service fails after a reboot, `systemctl status <unit>` gives me the exit status. I use `journalctl -b -u <unit>` to read what the service logged just before it stopped, without mixing in failures from earlier boots.

At home, Fedora also runs the rack's storage. The M920q runs Fedora Server 44 and exports the photo library to Immich over NFS. Proxmox Backup Server runs in Podman on the same box. When I check storage, I use `findmnt -T` on the library path to see which filesystem holds it, then `df -h` on that path to see how much room is left.

That mount matters when I check backups. My Python audit compares the VMs and containers I expect to protect with the snapshots in PBS. Immich can pass that check while its originals still need restoring from the separate NAS backup. [Run the backup check](automation/README.md#backup-freshness) or [see what an Immich restore needs](projects/proxmox.md#backups-and-the-photo-library).

## Kubernetes in the rack

I run one Talos cluster on Proxmox. Spike1, Spike2 and Spike3 all run the control plane and take application workloads. When I open AWX through its HTTPS NodePort, the request goes to the web pod on Spike1. Spike2 runs the tasks. PostgreSQL lives on Spike3 alongside the AWX operator and Uptime Kuma. If Spike3 goes down, the other two can keep the control plane running. Neither can mount the files for the AWX database. [Follow an AWX request through the cluster.](projects/talos.md)

## Around the rack

- [Homepage and services](projects/homepage.md) is my front door to the lab. I can check backups, open an SSH session or start a workload from the dashboard.
- [Monitoring](projects/monitoring.md) follows the readings through Prometheus, Grafana and Kuma, including the collector bug that reported `0/0 up` after a failed request. I also used the Fedora kernel's PCIe counters to [track errors on the NAS SSD](projects/monitoring.md#tracking-pcie-errors-on-the-fedora-nas).
- For [local GPU inference](projects/gpu-inference.md), I ran an 80B model across two Windows workstations over Ethernet. I used llama.cpp's buffer logs and each card's free VRAM to choose the split. The logs show all 49 transformer layers offloaded.
- [Desktop tools](projects/desktop-tools.md) covers the widgets I use to see GPU load, switch monitor inputs and change HDR one screen at a time.
- [Remote and mobile access](projects/mobile-access.md) follows my phone through Tailscale to the NAS wake relay and workstation terminals.

## Architecture

```mermaid
flowchart TB
    router[Home router] --- lan[Managed Ethernet switches]
    lan --- pve[Three Proxmox hosts]
    lan --- nas[Fedora NAS and backup host]
    lan --- gpu[RTX 5090 and RTX 4090 workstations]
    pve --> talos[Spike1, Spike2 and Spike3]
    pve --> services[Monitoring, DNS, Immich and other guests]
    talos --> apps[Uptime Kuma and AWX]
    apps --> local[Local data volumes on Spike3]
    pve --> orrery[Orrery VM with Intel Arc A310]
    orrery -->|Video stream| display[Raspberry Pi rack display]
    services -->|Immich originals| nas
    pve -->|Guest backups| nas
    gpu --> inference[Manual llama.cpp CUDA and RPC workloads]
```

## What I'm working on

I want to restore Kuma and the photo library to test copies and check the data that comes back. I'd also like to add resource metrics and probes in Kubernetes and test the inference launcher's network assumptions after address changes. GitOps can wait until I've tested storage recovery.

The [automation directory](automation/README.md) has the offline backup and inference checks. See the [validation instructions](CONTRIBUTING.md) to run them, or the [media notes](images/README.md) for photo edits and artwork credits.
