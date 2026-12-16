# Building a useful digital library that works offline

*The unified catalog described here is a design direction, not a released application.*

When internet connectivity is unreliable, even ordinary lookup tasks can become difficult. A useful offline knowledge library should let you retain, locate, verify and read important material without relying on the original website being reachable.

There are two questions: what content do you have, and which applications let you use it?

## Interfaces, not competing copies of everything

[Kiwix](https://kiwix.org/) can read locally stored ZIM archives of websites, including selected encyclopedias and documentation collections. Its server can make supported archives available over a local network. [Kolibri](https://learningequality.org/kolibri/about-kolibri/) addresses a different need: delivery and organization of offline educational resources. Media servers, document readers, ebook management tools and offline GIS viewers address other categories. A library does not have to replace these applications in order to provide a coherent catalog of the underlying collections.

## A practical book and reference stack

```mermaid
flowchart LR
    A[Permitted sources and author/publisher releases] --> I[Intake and rights review]
    I --> E[Books and comics]
    I --> Z[ZIM archives]
    I --> K[Offline courses]
    I --> M[Maps, manuals and datasets]
    E --> C[Calibre and Calibre-Web]
    E --> V[Kavita]
    E --> P[PDF or ebook reader]
    Z --> W[Kiwix]
    K --> L[Kolibri]
    M --> G[Specialist viewers]
    E -. metadata .-> U[Unified catalog concept]
    Z -. metadata .-> U
    K -. metadata .-> U
    M -. metadata .-> U
```

Calibre organizes an ebook collection; Calibre-Web presents books from a Calibre database in a browser. Kavita is an alternative reading interface for supported ebooks, comics and PDFs. Audiobookshelf serves audio editions with independent playback progress. Kiwix serves website archives and Kolibri serves educational resources; neither replaces the other reading systems.

For finding books, a source may be a publisher, author, a public-domain catalog such as Project Gutenberg, or a repository of open-access works. Anna's Archive is also discussed in the proposed library design as a possible discovery reference. It is a controversial shadow library containing material of mixed rights status, not a reliable source of permission to obtain or redistribute anything. For public-domain and openly licensed works, prefer authorized repositories and check the rights for the particular edition and jurisdiction. A searchable record, a file availability claim and authorization to hold a copy are three different things. No connection, download, access workaround or automated Anna's Archive integration is represented as implemented.

The envisioned unified catalog can record a book's identity, the rights basis, locally verified availability and which application reads it; it need not replace Calibre-Web or Kavita. This is the difference between a discovery layer and a reading application. The catalog proposal is still under review.

Start with information that serves your needs, rather than trying to mirror the internet:

- Manuals for equipment you actually use.
- Trusted field guides, agricultural, emergency-preparedness and technical references.
- Educational courses and selected encyclopedic archives.
- Local map datasets and documentation, with geographic coverage and dates.
- Software and dependencies that you need for a defined offline task.
- Lawfully held books, audiovisual collections and datasets.

Use authoritative sources and respect the redistribution rights and licenses associated with each collection. A freely accessible download is not necessarily freely redistributable.

## Treat the catalog as a separate asset

A simple, fictional record might represent a locally held manual:

~~~json
{
  "title": "Sample pump maintenance manual",
  "source": "Example publisher",
  "edition": "2026 training example",
  "content_type": "pdf",
  "rights": "fictional example; verify real rights",
  "state": "planned",
  "expected_bytes": null,
  "checksum": null,
  "access_interface": "PDF reader"
}
~~~

This record is not a download instruction. In a real catalog, store stable source identity, editions, provenance, coverage, expected and observed size, maintained checksums when available, storage location relative to the library, and the access tool. Distinguish wishlist, requested, downloaded, verified, indexed and accessible states. Never label an asset SHA-verified solely because its filename or byte count matches.

Disk capacity changes over time. Keep a prioritized wishlist independent of current capacity; acquiring everything now is neither required nor always desirable. Unavailable storage, missing metadata and uncertain rights should remain explicit.

## Test independence rather than assuming it

For a small offline experiment, obtain a permitted archive from its official catalog, inspect its integrity metadata if available, and open several unrelated pages locally. If serving it across your LAN, use a second normal client. Compare behavior before and during a deliberately bounded loss of upstream connectivity, with a known recovery route.

In one documented network outage exercise, local file-service and media health endpoints remained available even as external DNS and HTTPS failed; external connectivity recovered when the upstream was restored. The initial baseline already lacked internet access, so the exact outage duration and pre-outage external baseline were not established. Other knowledge services were not tested in that exercise. A local media endpoint succeeding is not proof of an entirely offline library.

## The longer-term goal

A unified catalog across media, books, manuals, datasets, software and maps could act as a discovery/availability layer above specialist applications. It need not download every kind of content itself, nor replace established reading interfaces. Start with trustworthy metadata and evidence of actual availability. A search or AI retrieval layer is more useful when it can identify the source, edition and exact content location; owning a ZIM archive alone does not make its text searchable by an AI.

The local project documents a whole-library roadmap and acquisition experiments, not a completed universal catalog application. The existing Kiwix deployment was documented as intentionally stopped, although knowledge holdings were retained. Verify current operation independently before presenting it as a live service.

## Further reading

- [Kiwix archive and offline access FAQ](https://get.kiwix.org/en/faq/)
- [Kolibri](https://learningequality.org/kolibri/about-kolibri/)
- [Calibre-Web](https://github.com/janeczku/calibre-web), [Kavita](https://www.kavitareader.com/), [Audiobookshelf](https://www.audiobookshelf.org/), [Project Gutenberg](https://www.gutenberg.org/)
