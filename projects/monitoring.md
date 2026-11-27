# Monitoring the service and the monitor

I run Prometheus and Grafana in a Proxmox container. Prometheus collects readings from the rack and workstations, and Grafana plots their history. Uptime Kuma runs separately in Kubernetes and checks service availability. The rack display gives me a quick view of the lab without opening several management pages.

When a tile goes red, I want to know whether an application stopped answering or the collector lost sight of it.

![Grafana showing CPU, GPU, temperature, memory, and power history for my RTX 4090 workstation](../images/grafana-workstation.png)

## Following a reading

The workstation dashboard combines Windows and hardware exporter data. I can line up GPU activity with temperature and power to see whether a warmer card was also doing more work.

![Grafana summary gauges for the three Proxmox hosts and the NAS](../images/grafana-cluster.png)

*Each group covers four machines. Three run Proxmox, and the fourth is my Fedora NAS.*

The [Homepage summary](homepage.md) and [Orrery](network-orrery.md) reuse these monitoring sources. Agreement between three displays is therefore not three independent health checks. When they disagree, I check the source, collection time, and aggregation window before treating one display as authoritative.

For availability, [Kuma's DNS and HTTP checks](../kubernetes/uptime-kuma/README.md#what-the-checks-tell-me) provide a different view. A host can be reachable while DNS queries time out, and an HTTP endpoint can answer while a background job is broken. The check has to match the failure I want to detect.

## Tracking PCIe errors on the Fedora NAS

After my Fedora NAS froze, I found 36 correctable PCIe receive errors on its NVMe link in just over six minutes. I turned off L1 link power saving for that SSD alone and watched the same kernel counter. It stayed flat for the next 11 minutes with error reporting still enabled. That gave me a setting worth keeping under observation. The cause of the freeze is still open.

## A small collector with a real failure case

My first version of the Kuma collector could read an HTTP error as an empty list of monitors and publish `0/0 up`. The Python collector now polls Kuma's authenticated Prometheus endpoint every minute. It checks the response status, looks for actual monitor samples, and counts pending checks separately. An empty response gives me a collection error.

On my Fedora NAS, the collector writes a timestamped JSON file beside its destination, atomically replaces the previous file, and restores its SELinux label. A separate reader serves that file to Homepage. If the timestamp is missing or the observation is more than three minutes old, the reader returns `UNKNOWN`. That's what I want to see if the collector stops just after a good reading.

## Availability and alert expectations

Prometheus scrapes the rack and the two main workstations, and Grafana displays their metrics. Several client machines are used on demand, so target intent needs to be part of an alert policy. A failed scrape alone cannot distinguish a sleeping laptop from an unexpected outage.

Kuma's feed summarizes seven service checks. When I see `7/7 up`, I know each check passed on its latest observation. To find out if DNS failed earlier in the day, I open that monitor's history.

## Improvements to test

- Separate always-on services from client machines in alert expectations, with a documented maintenance or off state.
- Test notification delivery and collector failure deliberately in a disposable environment.
- Add Kubernetes resource metrics so I can compare pod usage with its requests and limits.

The [Kuma example](../kubernetes/uptime-kuma/README.md) adds proposed startup and readiness checks. Those confirm that the application answers locally; its configured monitors still determine whether the services it watches are reachable.
