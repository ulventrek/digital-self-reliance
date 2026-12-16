# A backup is only part of a rollback plan

*No production commands or personal data are included.*

A backup is valuable when it lets you resume the service you depend on. An application upgrade can appear healthy while still silently losing access to part of its data, so a rollback exercise should test more than whether the old executable runs.

## Separate recoverable and irreplaceable state

List the sources needed to rebuild:

- Reinstallable operating-system and application software.
- Reviewed service definitions and configuration.
- Application databases, settings and user state.
- Original documents, media, photographs or other valuable files.
- Credentials and keys maintained in independently protected storage.
- Backup manifest, software compatibility requirements and recovery instructions.

The failure domains are different. A copy on the same disk may help recover from a bad application edit but will not survive a complete disk loss. A database dump without corresponding original files may leave missing references; files without metadata can lose organization and user history. Follow the applicable upstream recovery process and test a representative restore independently.

## Rehearse a canary upgrade

Choose a low-impact instance or a representative disposable clone. Before updating, record application version, baseline data counts, representative items, actual access and a reversible restore point. Verify the recovery material before deployment. Keep a precise rollback trigger and enough capacity to execute it.

The test is not “did the upgraded server start?” It is “does it still meet the same user-facing requirements?”

A documented media-server canary illustrates why. After a full library scan, one collection unexpectedly exposed only a small fraction of its prior episodes. That result was rejected even though the application had started. The operator restored the saved original application state and previous software; the affected collection and baseline counts returned, authenticated catalog checks and read-only media access passed. The cause of the migration defect was not assumed, and the rollback did not establish that a future version would succeed. This was a historical canary under review, not a general claim about the upstream release.

## A fictional acceptance record

| Evidence | Before | After | Decision |
| --- | --- | --- | --- |
| Application healthy | Yes | Yes | Continue |
| Sample collection | 50 items | 7 items | Fail |
| Expected access policies | Verified | Unverified | Fail |
| Restored original state | Not applicable | 50 items after rollback | Recovery passed |

The counts here are synthetic; the real lesson is that a semantic regression can escape low-level health checks. For photo libraries, test original file retrieval as well as thumbnails; for password managers, use encrypted dummy-item recovery; for document systems, confirm body search and export.

## Plan for interruptions

Record what happens when one dependent service or storage path fails, rather than trying to provoke failure on a live essential system without a plan. Make rehearsals on isolated data where possible. Write down the recovery action and the evidence that it worked. Keep ordinary monitoring distinct from destructive drills.

Good recovery records also acknowledge limitations: an application-only restore isn't a full-host restore, a full scan isn't proof of all media playback, and byte-count agreement isn't a cryptographic comparison. This honesty makes the result useful to the next person maintaining the system.
