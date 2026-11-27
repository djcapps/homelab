# Homelab

A small rack, two GPU workstations, and a fairly persistent list of things to fix. The rack under the left edge of my desk runs the services my household uses, from DNS and Jellyfin to our Immich photo library. The two workstations beside it share the larger inference jobs.

<p align="center">
  <img src="images/desk-area.jpg" width="720" alt="The mini rack at the far left of my desk, with the two GPU workstations beside it and the monitors above">
</p>

<a name="architecture"></a>

Three Lenovo Tiny PCs run Proxmox. A fourth runs Fedora Server and holds the photo library and backups. The little screen at the top of the rack lets me check on the lab from my chair. [Hardware inventory](projects/hardware.md) · [Network map](projects/hardware.md#network-map)

<a name="linux-at-work-and-at-home"></a>

## How I back up the rack

I use Ansible to set up backups on my Fedora NAS. My rebuild playbook configures Proxmox Backup Server for the rack's VMs and containers. It also installs systemd timers to mirror shared files to a second disk overnight and check for missing or stale guest backups the next morning. For our Immich library, the container backup holds the database and a separate NAS job copies the original photos. [Photo library backups](projects/proxmox.md#backups-and-the-photo-library)

I run on-demand playbooks from AWX on the Talos cluster in my mini rack. I pick a job template and follow its output in the browser. Nightwatch reads Prometheus metrics and flags failed services or filesystems running low on space. A smaller smoke test checks that AWX itself can run a job.

<a name="thinkpad-p1-gen-6"></a>

I use Fedora Workstation on my [ThinkPad P1 Gen 6](projects/hardware.md#thinkpad-p1-gen-6) every day. Tracking down a missing mount on Fedora or following a Talos volume back to its Proxmox disk has made me a better troubleshooter on the Red Hat Enterprise Linux (RHEL) systems I administer at work.

## Kubernetes in the rack

I run one Talos cluster on Proxmox. Spike1, Spike2 and Spike3 each run the control plane and take application workloads. When I open AWX through its HTTPS NodePort, the request reaches the web pod on Spike1. Spike2 runs the tasks. PostgreSQL and the operator live on Spike3. If Spike3 goes down, the other two can keep the control plane running, but the database volume stays with that VM. [Follow an AWX job through the cluster](projects/talos.md)

## Monitoring and service health

[Homepage](projects/homepage.md) is the first page I open to check backups and service status. When something looks wrong, I use Prometheus and Grafana for its history and Uptime Kuma to see what actually answered. For example, Kuma can reach the DNS host while a lookup still times out. [DNS and HTTP checks](kubernetes/uptime-kuma/README.md#what-the-checks-tell-me) · [Tracking PCIe errors on the Fedora NAS](projects/monitoring.md#tracking-pcie-errors-on-the-fedora-nas)

## Local AI

I run Qwen on both desktops and on my Fedora ThinkPad. When I want to look something up in a PDF, I open a chat on the NAS and the RTX 5090 answers. The desktop 4090 runs a 27B model on its own. For the 80B model I split the layers between the two towers over Ethernet. Away from my desk, I pick Forge from the ThinkPad's GNOME menu and run my coding tools on the laptop. [Which models run where](projects/local-ai.md) · [How I checked the two-GPU split](projects/gpu-inference.md#why-split-the-workload)

## Network Orrery

I built a second way to read the rack. In the Orrery, the black hole is my gateway, planets are hosts, and the moons are their guests and services. The P330's Arc A310 draws the scene and streams it to the Pi behind the rack screen.

<p align="center">
  <a href="projects/network-orrery.md#gravity-grid-and-orbital-layout"><img src="images/orrery-gravity-grid.jpg" width="600" alt="Seen from near the orbital plane, blue grid lines curve into a deep well beneath the gateway black hole"></a>
</p>

From this low angle I can see the grid dip under the gateway. From above, I can pick out the three Proxmox hosts on one lane and the ringed NAS farther out. I used TRELLIS.2 on my desktop RTX 4090 to turn reference images into five textured 3D models, including Wayfarer and the station where it docks when my travel gear is online. [See the grid and orbital layout](projects/network-orrery.md#gravity-grid-and-orbital-layout) · [How I built the fleet and connected it to the lab](projects/network-orrery.md#making-the-fleet-with-trellis2)

## Workstations and remote access

- SysWidget shows me which processes are using the GPUs. Separate desktop controls let me switch monitor inputs or toggle HDR on one screen. [Desktop tools](projects/desktop-tools.md)
- From my phone, I can reach the NAS over Tailscale, wake a workstation and open its terminal. [The route home](projects/mobile-access.md)

## What I'm working on

I want to restore Kuma and the photo library to test copies and check the data that comes back. I'd also like to add resource metrics and probes in Kubernetes and test the inference launcher's network assumptions after address changes. GitOps can wait until I've tested storage recovery.

[Automation and offline checks](automation/README.md) · [Repository checks](CONTRIBUTING.md) · [Media notes and artwork credits](images/README.md)
