# Building a secure self-hosted environment without exposing everything

*A design and verification guide, not a copy of a live firewall or install procedure.*

One of the first questions in self-hosting should be who actually needs to reach a service. A private application, a remotely accessible personal service and a publicly reachable site are three different requirements. A trusted certificate does not transform one into another.

## Give each layer a job

| Layer | Purpose | Examples |
| --- | --- | --- |
| Network access | Permit the intended clients and deny unintended ones | Router/firewall policy; a private overlay if needed |
| Local names | Let applications be found by stable names | Local DNS records |
| DNS filtering | Filter configured categories/domains | AdGuard Home |
| DNS resolution | Look up names; optionally perform recursive DNSSEC validation | Unbound |
| Web ingress | Route HTTP requests to the intended application and manage HTTPS | Caddy |
| Authentication | Identify users and enforce application permissions | Application accounts and supported MFA |
| Abuse mitigation | Respond to repeated failed authentication attempts | Fail2ban, when logs and jail/filter behavior are appropriate |

A practical distinction: AdGuard Home is a DNS filtering service, Unbound is a validating recursive caching resolver, and Caddy is a web server/reverse proxy. They do not replace one another. Fail2ban can react to logged failures; it is not a replacement for safe authentication, patches or restricted reachability.

## How the network pieces actually connect

There are two distinct network paths. Here is a fictional example of the design, not the addresses, configuration or firewall rules of a real household.

```mermaid
flowchart LR
    L[Local device] --> D[AdGuard Home: local DNS and filtering]
    D --> U[Unbound: recursive resolution]
    L --> C[Caddy: HTTPS entry]
    R[Remote authorized device] --> T[Tailscale: private overlay]
    T --> C
    C --> V[Vaultwarden or another private app]
    V --> S[App data and backup]
    F[Fail2ban] -. watches suitable auth logs .-> A[SSH or other supported service]
    X[Selected transfer client] --> G[Gluetun: WireGuard VPN]
    G --> E[VPN provider egress]
```

- **Local DNS:** the client uses AdGuard Home for filtering and names, with Unbound as a recursive upstream. A private service name resolves to a local entry point without needing to publish it to the internet.
- **Caddy:** accepts HTTPS and forwards requests to a named backend. The certificate provides identity and encryption, not permission to use the backend. The router/firewall and application authentication still control access.
- **Tailscale:** connects authorized devices over an encrypted private network; useful when away from the LAN. Treat tailnet policy and application login as independent controls. A mesh VPN does not mean all internet traffic automatically goes through a commercial VPN.
- **Gluetun and Mullvad:** a separate use of VPN technology, namely routing selected applications' outbound traffic through a provider. In the documented stack, Gluetun uses a Mullvad WireGuard connection; Transmission and slskd share Gluetun's container network namespace. The selected applications depend on that boundary rather than being given independent internet routes. VPN use does not confer anonymity or change content rights. Keep management access separate, check actual traffic paths including DNS and IPv6, and test failure behavior using harmless permitted traffic. The last documented checks included distinct provider and host egress and a networking correction; deliberate tunnel-loss testing remained unverified.
- **Fail2ban:** can act on recognized repeated failures in supported service logs, including SSH. It complements narrowly reachable services and strong authentication; it does not encrypt traffic or replace a firewall.

A non-VPN service can remain functional when a transfer VPN is unavailable. Likewise, local playback of already stored files need not depend on a transfer VPN or the internet. This division is more useful than treating every service as if it had one shared network requirement.

## Make your first service local

For a fictional host that already runs a small application on the loopback interface, the core of a local Caddy example is:

~~~caddyfile
localhost {
    bind 127.0.0.1
    reverse_proxy 127.0.0.1:9000
}
~~~

This is illustrative, not a standalone deployment: the backend must already exist, client trust must be established for Caddy's local certificate authority as applicable, and actual IPv4/IPv6 listeners and firewall exposure must be verified, including any automatically created HTTPS redirect listener. The upstream documentation explains other certificate options and activation conditions. Do not expose the backend or change router forwarding merely to make a web page load.

For administration from another network, first identify the required users and evaluate a private access method. A public reverse proxy can be appropriate for an explicitly public service; do not assume every other application should share that route. Keep administrative interfaces private by design and test the boundary from permitted and non-permitted client locations.

## DNS lessons from a real router experiment

A local router experiment retained the existing local-name mechanism, used AdGuard Home for filtering, and placed a separate recursive Unbound service behind it. The documented initial query, filtering and DNSSEC checks passed. However, the configuration added a dependency: if the new resolver fails, name lookups may fail even while the network link is healthy.

Before changing the resolver for an entire household, preserve independent administration access, record the previous configuration, test a deliberate fallback, and validate multiple client types. Confirm local-name behavior without external connectivity; verify actual reboot persistence and restore coverage rather than assuming the initial test proves them. In this experiment, those longer-term checks remained open. No universal router instructions can be inferred from a single model.

## Use a narrow acceptance test

- From an allowed client, resolve the intended name and confirm certificate trust and the authenticated application workflow.
- Separately check the backend's reachability and service health. A healthy page alone is not proof of access control.
- From a test client that should be denied, verify the denial against the service boundary.
- Test the relevant IP families and paths; a successful IPv4 test says nothing about an untested IPv6 path.
- Document update, rollback and recovery requirements, including the resolver, certificates, app state and secret storage.

These are verification objectives, not instructions to alter a particular firewall. Exact steps depend on platform and threat model. Security is an ongoing operational property: recheck after changes and follow the upstream security advisories relevant to the installed versions.

## Further reading

- [Caddy automatic HTTPS](https://caddyserver.com/docs/automatic-https) and [reverse proxy directive](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) and [bind directive](https://caddyserver.com/docs/caddyfile/directives/bind)
- [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome)
- [Unbound](https://github.com/NLnetLabs/unbound)
- [Fail2ban](https://github.com/fail2ban/fail2ban)
- [Tailscale quickstart](https://tailscale.com/docs/how-to/quickstart)
- [Gluetun](https://github.com/qdm12/gluetun), [Tailscale: other VPNs](https://tailscale.com/docs/reference/faq/other-vpns)
