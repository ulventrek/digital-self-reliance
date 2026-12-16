# Five practical lessons from maintaining self-hosted services

*Historical observations are bounded, not a current infrastructure inventory.*

Installing an application can be the easiest part of self-hosting. Keeping it useful through reboots, upgrades, disconnected storage and ordinary human changes is the harder part. Here are five lessons from actual troubleshooting and verification.

## 1. A running container is not a working service

A container can show a running status before it is ready to answer a request, and a web endpoint can answer before its actual library or data is available. Use an acceptance ladder: process status, expected endpoint, authenticated action, data completeness, and recovery behavior. Record which rung you actually reached.

A monitoring dashboard is useful for tracking known endpoints. [Uptime Kuma](https://github.com/louislam/uptime-kuma) is one option. Alert status can also be misleading when a deliberately retired or stopped service is still registered. Reconcile the intended service lifecycle before treating it as an outage.

## 2. Check storage before blaming the application

Several media applications once failed to start because their required remote media paths were unavailable. Checking that the storage was mounted and that real directory reads succeeded, then starting the existing containers, restored the observed health endpoints. This was narrower and less disruptive than rebuilding the applications.

Design boot and recovery tests to handle missing storage. A path existing on disk is not proof that the intended filesystem is mounted there. An empty fallback directory may look valid but represent the wrong failure domain.

## 3. A file on the host can differ from what a container sees

A reverse proxy returned a healthy response, yet validation of its running configuration failed. Inspection found that the host configuration existed, while the running container saw a stale view of the bind-mounted directory. Host and container directory inode evidence confirmed they were different views. The cause of the directory replacement was not established.

An explicitly scoped recreation of only the affected proxy, preserving the pinned image and application volumes, restored its configuration validation and LAN TLS health. Replacing unrelated applications or rewriting a known-good configuration was unnecessary. This is a specific container lifecycle lesson, not a guarantee that recreation fixes every configuration error.

## 4. Keep operational edits separate from software changes

A reusable application's source, the exact deployed configuration, local data, and historical recovery material have different lifecycles. Tracking a sanitized service definition in Git helps a future maintainer understand the intended baseline, but Git does not recreate databases, protected keys or private data automatically.

Capture the pre-change state, smallest proposed change, evidence and rollback condition. If another service depends on the same proxy, storage or resolver, include a check for it. Avoid broad restarts when a targeted diagnosis is enough.

## 5. Design around what people actually use

Older computers can be valuable as a dedicated media front end, file-service host, LAN administration workstation or offline library. Their suitability depends on the actual workload, storage health, client compatibility, electricity use, and ability to recover. An older machine that meets a bounded need is more useful than an elaborate new architecture that never reaches an accepted deployment.

Start with one task and one test. Expand only once the existing service remains usable.

## Further reading

- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/) and [Compose startup and shutdown ordering](https://docs.docker.com/compose/how-tos/startup-order/)
- [Caddy configuration documentation](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)
- [Uptime Kuma](https://github.com/louislam/uptime-kuma)
