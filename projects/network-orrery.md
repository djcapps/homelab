# Network Orrery

[![A blue jet cuts through the gateway black hole at the center of the orbital grid. Host planets and their moons surround it, with Wayfarer and its station together on the right.](../images/orrery-overview.jpg)](../images/orrery-overview.jpg)

I built a slightly unreasonable way to look at my home network. The black hole is my gateway. The planets are hosts, and the little moons are guests and services. In this view I can see that Wayfarer's at its berth, which tells me at least one piece of my travel gear is online. If I want to know whether Homepage is answering, I pick its moon beside the ringed planet. That's my NAS.

## Wayfarer and the docking station

[![Wayfarer's white engine pods and exposed truss on the left lead to a docking collar. The station's mast and banks of blue solar panels extend to the right.](../images/wayfarer-docked.jpg)](../images/wayfarer-docked.jpg)

*Only the ThinkPad is answering here, over Tailscale. That's enough to keep Wayfarer docked.*

I gave my travel gear one ship and a fixed station. I check my ThinkPad P1 Gen 6 over both the LAN and Tailscale, and my GL.iNet Mudi 7 (GL-E5800) over Tailscale. Either device can bring Wayfarer home. If I shut down the laptop but the Mudi still answers, the ship stays put. I can open the inspector to see which device answered and over which connection. [My ThinkPad and travel kit](hardware.md#thinkpad-p1-gen-6)

When fresh checks show both devices are unreachable, Wayfarer backs away and disappears. The station stays where it is, labeled **Empty berth**. If neither device has a fresh positive reading and either check is missing or stale, the label reads **Presence unknown**. The Orrery polls once a second. A presence feed more than four seconds old expires, and an individual device reading expires after eight seconds.

![The earlier station's solar arrays frame an unoccupied docking port under the label Wayfarer / Empty Berth](../images/wayfarer-empty-earlier.jpg)

*An earlier view with both devices away. Look at the open collar where the ship was.*

## Making the fleet with TRELLIS.2

Wayfarer started with one reference image of a white ship with engine pods around an open truss. I ran Microsoft's TRELLIS.2 image-to-3D model locally on my desktop RTX 4090, using Ubuntu 22.04 under WSL2. I repeated the process with a separate image each for the docking station, the X-15 shuttle, the ARCHITECT carrier and the AEGIS relay. [Microsoft's TRELLIS.2 project](https://github.com/microsoft/TRELLIS.2)

I used the 1536 resolution setting in low-memory mode on the 24 GB card. For Wayfarer I set the export target to 500,000 faces and saved a GLB containing the mesh and two 4096 × 4096 textures. One supplies the color. The other tells the renderer how rough or metallic each part is. Look at how differently the white hull, reddish foil and bare truss catch the light.

<p align="center">
  <a href="../images/trellis-wayfarer.jpg"><img src="../images/trellis-wayfarer.jpg" width="350" alt="The original TRELLIS.2 preview of Wayfarer alone, with four engine bells around its exposed truss"></a>
  <a href="../images/orrery-fleet.jpg"><img src="../images/orrery-fleet.jpg" width="384" alt="Wayfarer seen from the engine end in the live Orrery, with its nose attached to the station in front of the gateway"></a>
</p>

*Follow the truss from the engines to the nose. In the Orrery, that's where the two models meet.*

In Blender I repaired the station's lower truss, leveled the solar panels and added a docking collar with an attachment point named `Wayfarer_berth`. In Three.js I marked the center of Wayfarer's nose ring and lined it up with that point. When my travel gear comes online, the Orrery moves the ship into place while the station stays put.

ARCHITECT needed a different edit. I split its hangar face into three moving doors and added a cradle so the Orrery could animate a separate craft coming through the opening. [See the carrier in the scene](#architect-and-aegis)

### What changes when I move closer

Across the system, Wayfarer takes about 35,000 triangles to draw. When I move in close, I get all 469,305. Both levels use the same textures, so the markings stay put as I approach. That leaves the Arc A310 less work to do when the ship is only a few pixels wide on the rack screen.

## Gravity Grid and orbital layout

[![A low view across the orbital plane shows the blue grid bending into a funnel beneath the black hole, with planets on either side](../images/orrery-gravity-grid.jpg)](../images/orrery-gravity-grid.jpg)

When I lower the camera, I can see the gap between the black hole and the grid beneath it. The spokes twist as they drop into the central well. Smaller dips follow the planets as they move. The renderer uses each planet's position and size to shape that patch of the grid. In **Overview**, I can press **G** to hide the grid and leave the orbital paths visible. [Find the Gravity Grid control on the toolbar](../images/orrery-grid-controls.jpg)

[![The orbital layout seen from above, with the gateway in the center, groups of service moons around host planets and the ringed NAS on the outer lane](../images/orrery-orbital-layout.jpg)](../images/orrery-orbital-layout.jpg)

I use two landmarks in the high view. The ringed planet on the far left is my M920q NAS. The three bodies clustered just below and right of the gateway are my Talos VMs, with their AWX carrier alongside.

There are five lanes from the gateway out. The switches, UPS and rack Pi take the inside lane. The Talos VMs share the next one with peripherals. The three Proxmox hosts sit farther out, followed by the GPU workstations, then the NAS. The inner planets come around faster than the outer ones. The little loops around individual planets are the orbits of their guests and services.

## From a service check to a moon

[![The M920q NAS as a blue and tan Saturn, with gaps in its broad rings and smaller service moons orbiting alongside it](../images/orrery-p920.jpg)](../images/orrery-p920.jpg)

The hostname of my Fedora NAS is `p920`. I gave it Saturn's rings so I can spot it from across the map. Those broad bands are part of the artwork. The thin status ring around a service moon is where I look for a change.

The Orrery VM tries to open a TCP connection to Homepage on P920. When Homepage accepts it, its moon gets a cyan status ring. If the connection fails, the ring turns amber and the inspector says the probe failed. I can still select the planet to check the host's own readings. Selecting P920 also brings in its 4096 × 2048 Saturn map. The i9-14900 M90q gets Jupiter and the i7-9700T P330 gets Mars. I only keep one of those close-up maps in GPU memory at a time.

The Node collector combines the probes with Prometheus metrics and Frigate's stats. The browser polls for the objects, their relationships and the evidence behind their readings. If the snapshot goes stale, the map stays in place and old readings clear. My gateway has two signals of its own. A connection to the router tells me the LAN side answers. Three consecutive failed rounds of external checks dim the light at the center.

## Three Talos VMs, three X-15s

[![An X-15 shuttle from above, with white wing markings on its dark fuselage and blue exhaust behind the engine](../images/orrery-x15.jpg)](../images/orrery-x15.jpg)

I keep Spike1, Spike2 and Spike3 in their own orbit so I can see my Kubernetes cluster as a group. Each one is a Talos control-plane VM. An X-15 flies between each VM and its physical Proxmox host. I can follow the shuttle across the scene or select the VM to read the same relationship straight from the inspector.

[![Spike1's cratered globe beside its inspector, which shows the VM online, its ID of 111 and its X-15 link to m90q-12900t](../images/orrery-spike1.jpg)](../images/orrery-spike1.jpg)

| Talos planet | Proxmox VM | Shuttle's other endpoint |
| --- | --- | --- |
| Spike1 | 111 | ThinkCentre M90q (`m90q-12900t`) |
| Spike2 | 122 | ThinkCentre M90q (`m90q-14900`) |
| Spike3 | 133 | ThinkStation P330 Tiny (`p330-9700t`) |

The collector matches each VM ID to the host reported by the Proxmox exporter. AWX spans all three VMs. Its web pod runs on Spike1, its tasks run on Spike2, and its PostgreSQL volume lives on Spike3. Uptime Kuma is a moon of Spike3. [Follow an AWX request from the NodePort to the database.](talos.md)

### ARCHITECT and AEGIS

[![ARCHITECT with its box-shaped hangar on the left and rows of reflective panels extending along the carrier](../images/orrery-architect.jpg)](../images/orrery-architect.jpg)

I gave AWX one carrier, **ARCHITECT**, for the whole installation. It follows the center of the three-VM formation. The tall box on the left is its hangar. **AEGIS** is the smaller relay that orbits P920. In the close-up you can see the open end of its cylindrical body and the amber panels behind it. [Look closer at AEGIS above the NAS rings.](../images/orrery-aegis.jpg)

## Look at the far side of the disk

[![The far side of the blue accretion disk forms an arc over the black hole's shadow. The near side crosses in front and brightens on the right.](../images/orrery-black-hole.jpg)](../images/orrery-black-hole.jpg)

In **Event Horizon** view, look at the bright arc above the black hole. Part of what you're seeing is the far side of the same accretion disk. A WebGL2 shader follows light paths backward from the camera around a spinning black hole. Where a path crosses the disk, it picks up light. Paths that fall into the hole give the center its shadow. The plasma moving toward the camera appears brighter than the side moving away.

I use a cheaper approximation for the rest of the scene. The renderer bends the background using its depth buffer, so a planet behind the hole can stretch into an arc while a ship crossing in front keeps its outline.

## How it reaches the rack

The P330 Tiny runs a Debian VM with a dedicated Intel Arc A310. Chromium runs the Three.js scene there and Sunshine streams it to Moonlight on a Raspberry Pi 4. The Pi decodes the video for the 1280 × 400 rack touchscreen and sends touch input back. On that Arc, the overview, berth, carrier and NAS close-up each reached a median of 30 FPS after the assets loaded. Jellyfin has its own A310 in a different host. [Earlier rack tour](../images/network-orrery-tour.mp4) · [Rack host inspector](../images/network-orrery.jpg)

## The workstation version

I also built Kerr Orrery, a separate TypeScript/WebGPU renderer on my RTX 4090 workstation. It reads the rack collector through a local server and gives me a place to work on GPU picking, procedural materials and HDR output.

[![The bright accretion disk wrapping around the black hole in the workstation renderer](../images/kerr-closeup.gif)](../images/kerr-closeup.mp4)

I can orbit a machine the same way and see its service moons from the side. [Planet flyby](../images/kerr-tour.mp4) ([still view](../images/kerr-tour.jpg)).

## What I want to test next

I want to test what the Pi shows when the stream drops and reconnects. I also want to publish a small example of the code that ages out stale readings.

[Credits for planetary textures and star maps](../images/README.md#orrery-artwork)
