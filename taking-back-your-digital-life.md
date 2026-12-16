# Taking back your digital life, one service at a time

Most of our digital lives now depend on rented services. A subscription may buy convenience, but it can also leave access to personal files, photographs, listening history, and reference material dependent on a provider's decisions. Self-hosting offers another option: run software on equipment you control, keep a usable copy of the data, and choose how the applications fit together.

The point is not to eliminate the internet, cancel every subscription, or become a full-time system administrator. It is to make independence an achievable choice.

## Start with the thing you want to own

| What you want to manage | Examples to investigate |
| --- | --- |
| Files and synchronization | Nextcloud; ordinary network file sharing |
| Photographs and videos | Immich |
| Scanned records and searchable documents | Paperless-ngx |
| Passwords | Vaultwarden, with a separate recovery plan |
| Your own films and shows | Jellyfin |
| Audiobooks and podcasts | Audiobookshelf |
| Your own music | Navidrome |
| Game and ROM collections you may lawfully store | RomM |
| Offline reference sites | Kiwix |
| Offline educational materials | Kolibri |

These are different jobs. A photo library is not a backup by itself. A media server does not supply the media. A password manager becomes critical infrastructure as soon as you rely on it. Start with the workload you can safely learn and test.

## What a real self-hosted ecosystem looks like

Think of it as several cooperating stacks rather than one replacement for the entire internet:

| Stack | How the software works together |
| --- | --- |
| Secure access | AdGuard Home and Unbound handle name resolution; Caddy provides HTTPS; Tailscale supplies an optional private remote path; Fail2ban is one part of host abuse mitigation. |
| Personal media | Seerr is a request interface, Sonarr/Radarr organize films and episodes with Prowlarr-managed sources and Transmission as a transfer client; Bazarr provides subtitles, Jellyfin serves the library, Jellystat collects playback statistics. Gluetun can isolate selected outbound transfer traffic. |
| Files and collaboration | Nextcloud provides sync and browser access; its database and app state are separate from the user's files. Ordinary Samba shares can serve other local apps. |
| Photos and documents | Immich can manage phone uploads, photos and search, while Paperless-ngx can turn scans and PDFs into a searchable archive. They are candidates, not completed migrations in this example. |
| Reading and offline learning | Calibre-Web and Kavita serve books, Audiobookshelf serves audio, Kiwix serves site archives and Kolibri delivers offline lessons. |
| Passwords | Vaultwarden provides a self-hosted password-manager backend; compatible clients, private HTTPS, authentication and a tested restore make it usable in practice. |

The series' [personal media guide](personal-media-library.md), [network guide](secure-self-hosting-foundations.md) and [offline library guide](offline-knowledge-library.md) explain the flows in more detail. The goal is a working ecosystem on ordinary hardware and storage, not a list of applications to install on day one. Several of these roles are drawn from documented operations; others are proposed replacements or intentionally stopped services.

## Sovereignty extends to AI and software development

The same issue arises when a hosted AI tool changes its usage allowance, stops a session, changes prices or becomes unavailable. A person who relies on it for daily work should have a way to keep useful work moving independently of that provider. Keeping code, documentation, decisions and task state in an accessible Git repository is one part of that. Local inference, portable model interfaces and a self-hosted chat front end are options to evaluate, with real tradeoffs in model quality, memory, electricity and maintenance. This is a goal, not a claim that local AI already replaces every hosted tool. Retain hosted tools where they make sense while making it possible to switch or continue elsewhere.

## Use hardware you already have

A retired business desktop, an available laptop or a small single-board computer can be a useful starting point. First establish that the equipment is reliable enough for the intended role: storage health, available RAM, supported operating system, cooling, network reliability and practical recovery access. A tiny board can serve reference files; large photo-indexing and video-transcoding workloads may justify more capable equipment.

One practical approach is to keep bulky reference and media files on suitably sized storage while treating application databases and configuration as separate state. That makes it possible to replace an application or machine without treating the whole collection as disposable. Making everything run on many machines is not itself progress; one working machine may be sufficient.

## Decide what needs to reach the internet

A local server can be useful without being exposed to the world. Test private access, local names, browser or app compatibility and remote-access needs separately. A public website and a household photo archive have different audiences and data sensitivities. There is no benefit to exposing the latter merely because the former is reachable.

## Give yourself a success test

Choose a small, nonessential collection. Import it, access it on your ordinary devices, try exporting it, and restore a representative backup to an independent test location. If the application fails in a way that matters to you, stop and select a better fit. Keep the old service until the migration has been proven.

Consider total cost, including hardware, disks, electricity, replacement parts, your time and any offsite backup or remote connectivity. Open-source availability is not the same thing as a free operational service. Conversely, capabilities that are worth maintaining locally may be valuable even when they do not save money.

The most satisfying outcome is not a screenshot filled with application logos. It is being able to retrieve what you care about, recover from failure, and decide when you actually need the cloud.

## Further reading

- [Nextcloud documentation](https://docs.nextcloud.com/)
- [Jellyfin documentation](https://jellyfin.org/docs/index.html)
- [Immich project](https://github.com/immich-app/immich)
- [Paperless-ngx project](https://github.com/paperless-ngx/paperless-ngx)
- [Kiwix](https://kiwix.org/)
- [Seerr](https://docs.seerr.dev/), [Gluetun](https://github.com/qdm12/gluetun), [Calibre-Web](https://github.com/janeczku/calibre-web), [Kavita](https://www.kavitareader.com/)
