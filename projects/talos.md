# Talos on Proxmox

I run one Kubernetes cluster across three Proxmox hosts. Each host currently runs one Talos VM. All three VMs are control-plane nodes with an etcd member, and all three run application pods. Each gets four vCPUs, 4 GiB of RAM, and a 64 GiB disk. They're running Talos 1.13.8 and Kubernetes 1.36.2.

## Follow an AWX job

I open AWX from my LAN using HTTPS on Spike1's address at port `30443`, with a certificate signed by my lab's private CA. That port is a Kubernetes NodePort. I can connect to the same port on any of the three nodes, and the `awx-private` Service forwards the connection to the web pod on Spike1. Opening the console through Spike2 still brings me to the same AWX installation.

When I launch an Ansible job from the web UI, all three VMs have a part in it.

1. **Spike1 serves the request.** My i9-12900T M90q hosts VM 111 and its AWX web pod, which serves the UI and API. This is where I submit a job and watch its output.
2. **Spike2 runs the job.** My i9-14900 M90q hosts VM 122. Its task pod runs the playbook in an execution environment. If the UI answers but a job won't start, I check this pod.
3. **Spike3 keeps the record.** VM 133 runs on my i7-9700T P330 Tiny. Its PostgreSQL 15 instance stores AWX's configuration and job history. The AWX Operator also runs here and reconciles the installation.

Proxmox HA can move those VMs. When I'm tracing a problem, I check the pod's Talos node first, then look up which physical host owns that VM. The [Network Orrery](network-orrery.md) shows that same relationship in the rack display.

## What happens if Spike3 goes down?

PostgreSQL has an 8 GiB persistent volume from the local-path provisioner. Its files live on Spike3's virtual disk, and the volume's node affinity ties it to Spike3. If the database pod restarts on Spike3 with its disk intact, it can mount those files again. If the whole VM is down, Spike1 and Spike2 can still have control-plane quorum, but AWX has lost its database. A replacement pod on either surviving node can't mount Spike3's volume.

Proxmox asynchronously replicates the VM disk to the other hosts. Recovering the whole Spike3 VM from one of those copies brings back its local files as of the last successful replication. There's still only one running PostgreSQL instance. Its volume has the `Retain` reclaim policy, so removing the claim leaves the volume for manual recovery. I keep the [Proxmox recovery notes](proxmox.md#before-recovering-a-guest) handy for that layer.

## What I monitor with Kuma

I reach Uptime Kuma through a second NodePort, `30001`. Its one pod and 2 GiB local-path volume are also on Spike3. When that VM is down, I lose the monitor along with its view of the outage. Kuma's volume has the `Delete` reclaim policy, so deleting its claim can remove its history.

Kuma asks AdGuard Home for the A record of `google.com` every minute. A host can answer a ping while that DNS lookup times out. For Jellyfin I check HTTP so I can see whether the application answers. The [two monitor histories](../kubernetes/uptime-kuma/README.md#what-the-checks-tell-me) show what those failures look like.

## How I check placement

Flannel links the pod networks, kube-proxy forwards Service traffic, and CoreDNS resolves Service names. I use the Kubernetes API to follow a request from the Service to its endpoint, then compare the pod's node with the volume's node affinity. I use these read-only checks against my chosen context.

```sh
kubectl --context "$CONTEXT" get nodes -o wide
kubectl --context "$CONTEXT" -n awx get service awx-private
kubectl --context "$CONTEXT" -n awx get endpointslices -l kubernetes.io/service-name=awx-private -o wide
kubectl --context "$CONTEXT" -n awx get pods --field-selector=status.phase=Running -o wide
kubectl --context "$CONTEXT" -n awx get pvc
kubectl --context "$CONTEXT" describe pv "$POSTGRES_VOLUME"
```

For the last command, I take the volume name from the bound PostgreSQL claim. If the Talos node itself is in trouble, I check its services and etcd membership through the Talos API, then its VM state in Proxmox.

## Future work

I want to test a restore of Kuma and check that its monitor definitions and history survive, then test recovery of the AWX database. I also want pod resource metrics and startup and readiness probes for Kuma. The [proposed Kuma manifest](../kubernetes/uptime-kuma/kuma.yaml) shows the probes and resource budgets I'd test in a separate namespace. It uses a ClusterIP Service. The running deployment still uses its NodePort.

The [Talos documentation](https://docs.siderolabs.com/talos/v1.13/overview/what-is-talos) and [Kubernetes persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) cover the underlying APIs.
