# Uptime Kuma on local storage

I run one Kuma pod on Spike3 and reach it through port `30001` on any Talos node. The pod writes its monitor definitions and history to a 2 GiB local-path volume on Spike3. A `Recreate` rollout stops the old pod before its replacement opens that database, so updates leave a gap in monitoring. The live deployment uses `louislam/uptime-kuma:1` and has no Kubernetes health probes or resource budgets.

## What the checks tell me

![Kuma DNS monitor showing recent successful lookups above a history of query timeouts and recoveries](../../images/kuma-dns.png)

Every minute, Kuma asks my AdGuard Home resolver for the A records of `google.com`. The green bars cover the last hour. Farther down, each red row records a lookup that timed out, and the next green row lists the addresses AdGuard returned when it recovered. I'd miss that distinction if I only pinged the host.

For Jellyfin I check HTTP. When the history says `ECONNREFUSED`, I start by checking whether the service is listening. When it says `EHOSTUNREACH`, I look at the guest and the network path first. A `200 OK` tells me Jellyfin answered the request. I'd still have to play a title to check playback or transcoding.

<details>
<summary>Jellyfin HTTP check and failure history</summary>

![Kuma's Jellyfin monitor showing HTTP 200 responses between connection-refused and host-unreachable errors](../../images/kuma-http.png)

</details>

## The example

[`kuma.yaml`](kuma.yaml) keeps the observed single-replica, Recreate, and 2 GiB storage design. It is a **proposed example, not the live manifest**. It has not been deployed.

It uses a separate `kuma-example` namespace, pins the image digest observed in the running pod, adds startup/readiness probes and provisional resource budgets, and uses a ClusterIP Service instead of the live NodePort. The service-account token is not mounted because this application does not need to call the Kubernetes API.

The digest is a reproducibility reference, not a claim that this version is current or free of vulnerabilities. Review the upstream release and migration notes before choosing an image for a new deployment. Requests of 100 millicores and 128 MiB, with limits of 500 millicores and 512 MiB, are starting values that need observation under your monitor count.

The HTTP probes check whether Kuma answers. They do not establish that its monitors are passing or that its database can be restored. A liveness probe is left out until the behavior under slow storage and database maintenance has been tested.

## Before trying it

Use a disposable cluster or an explicitly approved test namespace with an existing, working `local-path` StorageClass. Check its reclaim policy and free disk space. This file does not install the provisioner, configure Talos host mounts, create an ingress, or configure monitor credentials.

The repository checks YAML and Kubernetes schema validity offline. An operator can additionally run a server-side dry run against their chosen test cluster:

```sh
kubectl --context "$TEST_CONTEXT" apply --dry-run=server -f kubernetes/uptime-kuma/kuma.yaml
```

Do that only after the example namespace exists in the test cluster: a server-side dry run does not persist the Namespace for subsequent documents. This command contacts the API server and can invoke admission webhooks; it is not part of the offline test suite. No live-cluster dry run or deployment was performed for this repository.

If you later deploy the example, access it temporarily with:

```sh
kubectl --context "$TEST_CONTEXT" -n kuma-example port-forward service/kuma 3001:3001
```

Complete initial account setup through that local connection. Store monitor credentials through the application's supported interface, outside Git. Before removing the example namespace or PVC, decide whether its data should be retained; deletion can remove a local-path volume.

The [cluster notes](../../projects/talos.md) describe current storage placement. [Monitoring notes](../../projects/monitoring.md) describe the running collector and its handling of missing and stale data. Upstream: [Uptime Kuma](https://github.com/louislam/uptime-kuma).
