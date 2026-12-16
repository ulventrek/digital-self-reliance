# How a personal media library fits together

*Examples use owned, licensed or public-domain material.*

A media server is the interface through which you view your collection; it does not need to be the tool that organizes every file, manages every subscription, or finds every source. Treating the pieces as distinct responsibilities makes it easier to keep a working library even when an application changes.

## The actual software relationships

The arrangement I have been developing is based on distinct control, transfer, storage and viewing layers. This example preserves those roles without publishing my network configuration or inventory.

```mermaid
flowchart LR
    S[Seerr requests] --> A[Sonarr: TV]
    S --> R[Radarr: movies]
    P[Prowlarr: indexer management] --> A
    P --> R
    A --> T[Transmission: authorized transfers]
    R --> T
    G[Gluetun: VPN boundary] -. network .-> T
    T --> D[Staging files]
    D --> I[Arr import and naming]
    I --> L[Organized library]
    A --> B[Bazarr: subtitles]
    R --> B
    B --> L
    L --> J[Jellyfin: playback]
    J -. library availability .-> S
    J --> JS[Jellystat: activity statistics]
```

| Software | Role in the stack |
| --- | --- |
| Seerr | A request and discovery interface; checks Jellyfin availability and passes approved requests to Sonarr or Radarr. |
| Sonarr | Tracks series and episode identity, desired versions, import and organization. |
| Radarr | The corresponding movie library manager. |
| Prowlarr | Centralizes compatible indexer definitions for the managers; it is not the normal file-transfer engine. |
| Transmission | Transfers files over BitTorrent; keep staging separate from the library. |
| Gluetun | Provides a container-scoped VPN network boundary for selected transfer clients rather than indiscriminately routing the entire server. |
| Bazarr | Uses Sonarr and Radarr to identify media and manage matching subtitle files from permitted sources. |
| Jellyfin | Reads the finished collection, maintains a viewing catalog and streams to clients. |
| Jellystat | Collects Jellyfin activity statistics; its database is separate from the media and playback need not depend on it. |

Here is a concrete walk-through using a public-domain training film and an independently authorized educational series. A request in Seerr is a request for a catalog item, not a license to obtain it. The relevant manager identifies the film or episode. Prowlarr provides the configured permitted indexer relationships; the manager hands an eligible transfer to Transmission. When the transfer is complete the manager checks its identity, imports it into the library and assigns the appropriate title and season or episode organization. Jellyfin discovers the imported file, not the transfer client's queue item; Bazarr can fill subtitle gaps when a suitable authorized source exists. Jellystat records viewing, not transfer completion.

Not all content has a matching external catalog identity. A recording you made yourself can go through a manual intake and become playable in Jellyfin without Seerr, an indexer, or an automated transfer. The management layer is optional; use only owned, licensed or public-domain material and sources you are entitled to use.

## Other branches of the media ecosystem

- **Music:** Lidarr manages albums and artists; Soularr is a bridge between Lidarr and the slskd client for the Soulseek network. Those tools have distinct catalog and transfer roles. Navidrome serves an organized music collection to playback clients. The private deployment contains documented music-management components, but the Navidrome service was intentionally stopped at the last documented baseline. No completed end-to-end music transfer or playback workflow is asserted here.
- **Audiobooks and podcasts:** Audiobookshelf reads organized audio collections and provides a separate listening library and progress tracking. It does not require the movie and TV acquisition pipeline.
- **Books and comics:** Calibre-Web presents a Calibre-managed book catalog, and Kavita offers another reading interface for books and comics. Source discovery, rights review and importing books are independent jobs; see the offline knowledge article for that branch.
- **Games:** RomM organizes supported game collections independently of the film and television pipeline.
- **Online educational video:** TubeSync is a separate application for locally archiving permitted channel or playlist material. Its output can become a media library; it need not go through Sonarr or Radarr. Respect the source's terms and permissions.

The recorded container estate also includes Byparr as additional indexer-compatibility tooling; it is not required to understand or reproduce this example. The diagram describes intended software relationships, not a claim that every integration or client was independently exercised at the latest checkpoint.

These are complementary projects, not one mandatory installation bundle. A person might begin with nothing but Jellyfin, a folder of home recordings and a simple backup.

## Keep the files independent of the presentation

A movie file, its catalog identity and its playback interface are related but not identical. Document which directories contain originals, which are temporary intake areas and which are derived metadata/cache locations. Name files and identify the exact library root so that an interface doesn't inadvertently scan a large unrelated directory.

The database of a media server can still be valuable: it can hold user profiles, viewing history, favorites and metadata decisions. If you want to recover those, back up the application state as well as preserving files.

A useful portable example is a container host and a storage server holding separate folders for intake and finished media. The transfer client writes only intake; Sonarr/Radarr can write both as required for import; the playback container receives the finished library read-only and has separate writable application state. Use the same consistent directory view for cooperating containers where practical. A hard link is another name for the same file on a filesystem; it cannot span filesystems, and container mount boundaries can make linking impossible. A copy consumes additional space. A remote path mapping translates the path reported by the transfer client into the path the manager can actually see; it does not itself move files.

A shared storage server can make the same collection available to multiple interfaces without requiring duplicate full copies. Where appropriate, give playback applications read-only access to the media and separate the writable application-state directory. Docker can make a bind mount read-only; distinguish that local enforcement from the permissions on the underlying file server. Test both boundaries using disposable files, not irreplaceable originals.

## Verify the whole path

One recurring challenge is that a download or import queue can indicate success while the expected title never appears in the media library. Receipts, file presence, organization, correct library scanning and actual playback are distinct checks.

Make a small fictional sample: two short authorized videos, each with a recognizable title and distinct metadata. Validate the intended file locations, server catalog, actual playback from an ordinary client and read-only behavior. Test missing storage and recovery rather than assuming that the media application will behave the same way when a drive is absent.

If you evaluate automated import or file deduplication, test against disposable material on the actual storage arrangement. Filesystem links, moves and copies have different consequences. Do not remove a source merely because a queue says the import completed.

## A real lesson from operating media services

A media-server deployment once failed to start when its storage was unavailable. Bringing the storage back and checking actual directory reads before starting the existing containers recovered the service; endpoint checks passed. That was evidence for this specific recovery path, not proof that the next boot would automatically recover or that every title was playable. Subsequent startup-order hardening remained a separate task.

In another documented deployment, the movie and television managers could create hard links in disposable tests after their storage presentation was corrected, but a real automatic import had not yet demonstrated that behavior. A request queue also had a title-year mismatch and a synchronization guard that stopped otherwise valid requests. Correcting the catalog identity and reconciling the queue restored intake; that did not establish completed transfers. This is why request accepted, transfer done, import done and playable must be separate states. Storage-dependent applications were also made to wait for their required mounts before starting; independent services could remain available.

Similarly, the documented music service definition in this environment was intentionally non-running; the software is useful to investigate, but a tracked deployment file is not evidence of an operational music server. Keep the difference visible when documenting a home lab.

## Official project references

- [Jellyfin libraries](https://jellyfin.org/docs/general/server/libraries/)
- [Audiobookshelf](https://www.audiobookshelf.org/), [Navidrome](https://www.navidrome.org/docs/), [RomM](https://github.com/rommapp/romm)
- [Sonarr](https://github.com/Sonarr/Sonarr), [Radarr](https://github.com/Radarr/Radarr), [Prowlarr](https://github.com/Prowlarr/Prowlarr), [Transmission](https://github.com/transmission/transmission)
- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Seerr](https://docs.seerr.dev/), [Prowlarr quick start](https://wiki.servarr.com/en/prowlarr/quick-start-guide), [Radarr quick start](https://wiki.servarr.com/en/radarr/quick-start-guide), [Bazarr](https://wiki.bazarr.media/Additional-Configuration/Settings/Library/)
- [Gluetun](https://github.com/qdm12/gluetun), [Jellystat](https://github.com/CyferShepard/Jellystat), [Lidarr](https://github.com/Lidarr/Lidarr), [Soularr](https://github.com/mrusse/soularr), [slskd](https://github.com/slskd/slskd), [TubeSync](https://github.com/meeb/tubesync)
- [Calibre-Web](https://github.com/janeczku/calibre-web), [Kavita](https://www.kavitareader.com/)
