# Replacing digital subscriptions: a practical comparison

*Products are alternatives to evaluate, not guarantees of equivalent features or current deployment.*

Self-hosting is sometimes framed as replacing a subscription with a piece of free software. That description misses two significant parts of the decision: what the subscription includes, and what you still need to provide.

| Category | Self-hosted candidate | What to compare before migrating |
| --- | --- | --- |
| File storage | Nextcloud | File sync, sharing, collaboration, mobile clients, available space, independent backups |
| Photo and video library | Immich | Mobile upload behavior, originals, search, sharing, users and restoration of both assets and database |
| Document filing | Paperless-ngx | Scanning, OCR, classification, export, sensitive account access and storage |
| Password management | Vaultwarden | Exact client compatibility, authentication and decryption, recovery, secure access and patching |
| Personal video collection | Jellyfin | Media already lawfully available, client support, transcoding, subtitle and audio compatibility |
| Personal music | Navidrome | Your own music files, client compatibility, tagging, playback and remote access |
| Audiobooks and podcasts | Audiobookshelf | Your collection, metadata, series organization, playback progress, mobile clients |
| Games collection | RomM | Lawful content, supported platforms, metadata and actual client/emulator capabilities |

The software may cover some or most of the service's functions, but does not provide equivalent licensed catalogs, a provider's support organization, or their storage infrastructure. Subscription providers may remain the sensible choice for a given household.

## How the replacement stacks are assembled

| Former dependency | Example self-hosted arrangement |
| --- | --- |
| Cloud file drive | Nextcloud application + database + storage; desktop/mobile sync clients access the same account. The database and file data must be recoverable together. |
| Photo cloud | Mobile devices upload to Immich; the server indexes photos and manages metadata; independent backup preserves originals and application state. |
| Paid document organization | A scanner or phone generates PDFs; Paperless-ngx ingests documents, applies OCR and indexes them; the user retrieves them in the web interface. |
| Hosted password manager | Bitwarden-compatible clients connect to Vaultwarden over trusted HTTPS; app data and a recoverable backup are separate concerns. |
| Streaming personal collections | Jellyfin, Navidrome and Audiobookshelf serve separately organized video and audio; they do not supply competing subscriptions' licensed content. |

For instance, a phone uploads photographs to Immich while a desktop syncs work files to Nextcloud. A downloaded copy of an electricity bill goes into Paperless-ngx, which extracts searchable text, rather than needing to be buried in the photo library or synchronized file tree. The applications need not be directly integrated with each other: each sees its own data and provides appropriate clients. Independent backups are the common foundation.

Each app has a user-facing endpoint, durable storage and an application-specific recovery path. Caddy can provide a private HTTPS entry point for an application designed to work behind it, while local DNS or a private overlay makes that entry reachable to intended users. Not every application needs external access, and not all share the same database or identity provider.

## A migration experiment that protects the original

Imagine replacing an online photo service. Choose a deliberately small set of your own photographs and videos representing the real formats, dates and sizes you use. Export without modifying the provider's originals, and preserve the exported files. Import into the candidate application and check:

1. Can you find the original and inspect representative metadata?
2. Do mobile upload, viewing, export and any sharing functions you need work?
3. Can you recover from a simulated application/database loss using the documented backup method?
4. Does the new service work for the people and devices that will actually use it?
5. Is there a straightforward exit path if it fails later?

For Immich, the official recovery guidance includes both original asset files and database state. Preserving only the pictures or only a database dump is not a complete application recovery plan. Always consult the current upstream instructions for the specific version deployed.

Paperless-ngx and Immich are useful priorities to explore, not applications I can claim to have completed a production migration to. The private documented infrastructure includes working media/file services and an isolated password-manager evaluation; the photo and document alternatives remain candidates in the recorded plan. That distinction matters because a recommendation based on a feature list is not the same as a successful migration.

## Compare ownership cost fairly

Use your own current bills and equipment costs rather than someone else's estimate:

- Recurring provider fees actually replaced.
- Electricity: average measured watts multiplied by hours per year, divided by 1,000 and multiplied by the electricity rate.
- Disk and hardware replacement provision.
- Independent backup capacity and any offsite service.
- Time spent on updates, troubleshooting and user support.

For example, an illustrative 25-watt continuous load uses about 219 kWh over 365 days. Multiply by your own rate; do not treat this as a measured server or an estimate of your total system. Include extra disks and other equipment if they are part of the decision.

Do not cancel the old service or delete its data until you're satisfied with the replacement and its recovery path. A small successful trial may save far more trouble than an ambitious one-week migration.

## Official starting points

- [Nextcloud](https://docs.nextcloud.com/), [Immich](https://github.com/immich-app/immich), [Immich recovery guide](https://docs.immich.app/administration/backup-and-restore/), [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)
- [Vaultwarden](https://github.com/dani-garcia/vaultwarden), [Jellyfin](https://jellyfin.org/docs/index.html), [Navidrome](https://www.navidrome.org/docs/), [Audiobookshelf](https://www.audiobookshelf.org/), [RomM](https://github.com/rommapp/romm)
