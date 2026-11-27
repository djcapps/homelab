# Hardware inventory

Four Lenovo Tiny PCs fit in the rack under my desk. The two M90q machines and the P330 run Proxmox. The fourth, a ThinkCentre M920q, is my Fedora NAS. Its hostname is `p920`, which is why you'll see that name on dashboards and in the Orrery.

<p align="center">
  <img src="../images/mini-rack.jpg" width="300" alt="The status screen at the top of the mini rack, with four Lenovo Tiny PCs on shelves below it">
</p>

## In the rack

| System | CPU and RAM | What I use it for |
| --- | --- | --- |
| ThinkCentre M90q Gen 5 | Core i9-14900, 32 GB | Proxmox. The RTX 3050 goes to a Windows VM. |
| ThinkCentre M90q Gen 3 | Core i9-12900T, 32 GB | Proxmox. Jellyfin uses this Arc A310 for transcoding. |
| ThinkStation P330 Tiny | Core i7-9700T, 24 GB | Proxmox. A second Arc A310 goes to the Orrery VM. |
| ThinkCentre M920q | Core i5-8500T, 32 GB | Fedora Server 44, NAS, Proxmox Backup Server and admin host. |
| Raspberry Pi 4 Model B | Broadcom BCM2711, 4 GB | Moonlight client for the 1280 × 400 rack display. |

Each Proxmox host has a single-disk ZFS root pool. The NAS has an 8 TB data disk and a separate 4 TB backup disk. Both depend on that one M920q. When I check storage on Fedora, I use `findmnt -T` on the photo library path to see which filesystem holds it, then `df -h` on that path to see how much room is left. [Proxmox, storage and recovery](proxmox.md)

## GPU workstations

| GPU | CPU and system RAM | What I use it for |
| --- | --- | --- |
| GeForce RTX 5090, 32 GB VRAM | Ryzen 9 9950X, 64 GB | Windows workstation and local llama.cpp CUDA backend. |
| GeForce RTX 4090, 24 GB VRAM | Ryzen 7 7800X3D, 32 GB | Windows workstation and llama.cpp RPC worker. |

The workstations sit beside the rack and talk over Ethernet. I run Qwen on each machine on its own, or use llama.cpp to split a larger model across both cards. [Local AI on the desktops](local-ai.md#rtx-5090-desktop) · [Two-GPU inference](gpu-inference.md)

## ThinkPad P1 Gen 6

My daily workstation is a Lenovo ThinkPad P1 Gen 6. It has a Core i9-13900H (14 cores, 20 threads), an RTX 4090 Laptop GPU with 16 GB of VRAM, 64 GB of DDR5 in two 32 GB modules and a 2 TB SK hynix NVMe drive. The built-in panel is 2560 × 1600. I had Fedora 43 in my earlier inventory. The laptop now runs Fedora 44 Workstation with GNOME 50. [The local models I start from GNOME](local-ai.md#thinkpad-p1-gen-6)

On the road I pair it with a GL.iNet Mudi 7 (GL-E5800). My Panorama Antennas DMM-6-60-2TS9 portable 4G/5G MiMo antenna plugs into the router's two TS-9 ports. I've seen over 1 Gb/s with this setup. Either the laptop or the router can bring Wayfarer back to its berth. [How docking works](network-orrery.md#wayfarer-and-the-docking-station) · [Mudi 7 antenna ports](https://docs.gl-inet.com/router/en/4/tutorials/how_to_change_x3000_and_xe3000_antennas/) · [Panorama antenna](https://panorama-antennas.com/product/dmm-6-60-4g-5g-desk-mount-mimo-antenna-portable-antenna/)

## Network map

The rack and the workstations share the home LAN. When I connect from outside the house, the M920q also acts as my Tailscale subnet router. [How I reach the lab from my phone](mobile-access.md#the-route-home)

```mermaid
flowchart LR
    router[Home router] --- lan[Managed switches]
    lan --- cluster[Three Proxmox hosts]
    lan --- nas[Fedora NAS]
    lan --- towers[Two GPU workstations]
    lan --- pi[Rack display Pi]
```

- **Photos and backups.** Immich runs in a Proxmox container and reads the originals over NFS. Guest backups land on the NAS through Proxmox Backup Server. [Storage and recovery](proxmox.md#backups-and-the-photo-library)
- **Kubernetes storage.** AWX and Kuma run on the three Talos VMs. Their local data volumes live on Spike3. [What happens if Spike3 goes down?](talos.md#what-happens-if-spike3-goes-down)
- **Rack display.** The Orrery VM on the P330 renders the scene. The Pi receives the video stream and sends touch input back. [How the Orrery reaches the screen](network-orrery.md#how-it-reaches-the-rack)

[Back to the homelab overview](../README.md)
