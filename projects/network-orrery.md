# Network Orrery

![A narrow jet crosses the black hole at the center of a blue orbital grid, with planets and service moons on either side](../images/orrery-overview.jpg)

An orrery is a mechanical model of a planetary system. Mine is a slightly unreasonable way to look at a home network. The black hole marks my gateway. Hosts are planets, and the small moons around them are guests and services. To see whether Homepage is answering, I pick its moon beside P920, my ringed storage server. On the right, Wayfarer is docked. That tells me at least one piece of my travel gear is answering.

## Wayfarer and the docking station

![Wayfarer on the left, its gold spine and white forward module leading to the collar that joins it to the station on the right](../images/wayfarer-docked.jpg)

*Only the ThinkPad is answering here, over Tailscale.*

I gave my travel gear one ship and a fixed station. Wayfarer docks when either my ThinkPad P1 Gen 6 or my GL.iNet Mudi 7 (GL-E5800) answers over the LAN or Tailscale. If I shut the laptop but the router still answers over Tailscale, the ship stays put. I can open the inspector to see which device answered and over which connection. [My ThinkPad and travel kit](../README.md#thinkpad-p1-gen-6)

When fresh checks show both devices are unreachable, Wayfarer backs away and disappears. The station stays exactly where I left it, labeled **Empty berth**. If neither has answered and either check is missing or too old to trust, the label reads **Presence unknown**. The Orrery polls the presence feed once a second. It treats a feed more than four seconds old as stale and discards individual device readings after eight seconds.

![The earlier station's solar arrays frame an unoccupied docking port under the label Wayfarer / Empty Berth](../images/wayfarer-empty-earlier.jpg)

*An earlier rack view with both devices away. Only the station is left.*

## From a service check to a moon

The Orrery VM tries to open a TCP connection to Homepage on P920. When Homepage accepts the connection, its moon gets a cyan status ring. If the connection fails, the ring turns amber and the inspector says the probe failed. I can still select P920 to check the host's own readings. That distinction matters when a service stops answering on a machine that's otherwise fine.

The Node collector combines those probes with Prometheus metrics and Frigate's stats. The browser polls a snapshot that contains the objects, their relationships and the evidence behind their readings. If the snapshot goes stale, the map stays in place and old readings clear. My gateway also has two distinct signals. A connection to the router tells me the LAN side answers. Three consecutive failed rounds of external checks dim the light at the center.

## Three Talos VMs, three X-15s

I keep Spike1, Spike2 and Spike3 together in their own orbit so I can see my Kubernetes cluster as a group. Each one is a Talos control-plane VM. To find the hardware underneath it, follow its X-15 shuttle or select the VM and read the host name in the inspector.

![Spike1's blue planet next to its inspector, which identifies Talos VM 111 and its X-15 link to the m90q-12900t host](../images/orrery-spike1.jpg)

| Talos planet | Proxmox VM | Shuttle's other endpoint |
| --- | --- | --- |
| Spike1 | 111 | ThinkCentre M90q (`m90q-12900t`) |
| Spike2 | 122 | ThinkCentre M90q (`m90q-14900`) |
| Spike3 | 133 | ThinkStation P330 Tiny (`p330-9700t`) |

The collector matches each VM ID to the host reported by the Proxmox exporter. The carrier **ARCHITECT** follows the middle of the three-VM formation and stands for one AWX installation. Uptime Kuma is a moon of Spike3. [Inside the cluster with AWX and Kuma](talos.md)

## Look at the far side of the disk

![A blue-white disk curves above and below the dark central shadow, with starlight stretched into arcs at its edges](../images/orrery-black-hole.jpg)

In **Event Horizon** view, look at the bright arc above the black hole. Part of what you're seeing is the far side of the same accretion disk. A WebGL2 shader follows light paths backward from the camera around a spinning black hole. Where a path crosses the disk, it picks up light. Paths that fall into the hole give the center its shadow. The plasma moving toward the camera appears brighter than the side moving away.

I use a cheaper approximation for the rest of the scene. The renderer bends the background using its depth buffer, so a planet behind the hole can stretch into an arc while a ship crossing in front keeps its outline.

## How it reaches the rack

The P330 Tiny runs a Debian VM with a dedicated Intel Arc A310. Chromium runs the Three.js scene there and Sunshine streams it to Moonlight on a Raspberry Pi 4. The Pi decodes the video for the 1280 x 400 rack touchscreen and sends touch input back. Jellyfin has its own A310 in a different host. I recorded an [earlier rack tour](../images/network-orrery-tour.mp4) and a [closer look at the host inspector](../images/network-orrery.jpg).

## The workstation version

I also built Kerr Orrery, a separate TypeScript/WebGPU renderer on my RTX 4090 workstation. It reads the rack collector through a local server and gives me a place to work on GPU picking, procedural materials and HDR output.

[![The bright accretion disk wrapping around the black hole in the workstation renderer](../images/kerr-closeup.gif)](../images/kerr-closeup.mp4)

I can orbit a machine the same way and see its service moons from the side. [Planet flyby](../images/kerr-tour.mp4) ([still view](../images/kerr-tour.jpg)).

## What I want to test next

I want to test what the Pi shows when the stream drops and reconnects. I also want to publish a small example of the code that ages out stale readings.

[Credits for planetary textures and star maps](../images/README.md#orrery-artwork)
