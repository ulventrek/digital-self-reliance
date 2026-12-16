# What to test before trusting a self-hosted password manager

*An isolated evaluation case study, not instructions to migrate real credentials.*

A password manager is an unusually important service. Losing access can lock you out of many other accounts. A successful installation should be the beginning of its acceptance testing, not the moment you transfer every password.

[Vaultwarden](https://github.com/dani-garcia/vaultwarden) is an unofficial Bitwarden-compatible server implementation. It is not the official Bitwarden server, and compatibility with a particular client and its newest authentication features should be verified rather than assumed.

## Start with an isolated trial

Create a test account using a supported, authorized enrollment method. Add a single harmless dummy entry such as a made-up reference record. Use the actual client types you intend to rely on; confirm that the account can authenticate, the item can be decrypted, and synchronization does what you expect. Do not record passwords or vault contents in a troubleshooting report.

Establish which network paths should be available and which should not. Restrict administration and registration appropriately for the intended setup. Trusted HTTPS, a reachable health endpoint and a correct login are separate results. Maintain a tested recovery path before relying on restrictive account controls.

## Backups should prove recovery

A documented historical evaluation created a database backup and copied the application state. A separate isolated restore instance started, the database integrity check passed, record counts matched and the owner could log in and decrypt the synthetic item. This is materially better evidence than “the backup file exists.”

It was still a bounded test. The backup was on the same storage failure domain, so it was not independent protection against loss of the host or disk. Off-device recovery, reboot and some client paths remained open in the associated evaluation record, which was still under private review. No real credential migration is established by that result.

Follow the version-specific backup and restore procedure for the server you choose. Keep backups protected as sensitive data. Restore to an isolated test environment, not over a live vault as a way of testing a backup. Inspect whether vital encryption or application state outside the database is covered.

## Test passkeys as a separate feature

Authentication and vault decryption are not necessarily the same operation. A client might authenticate with a passkey yet still need a master credential or another supported method to unlock encrypted vault data. Cryptographic extensions such as PRF, supported flows, browser/client versions and device credential providers matter.

The private evaluation included a separate experimental trial for passkey and PRF behavior, but the recorded trial was not proof of universal native mobile, pattern-only, cross-device or offline unlock support. Treat those as feature-specific acceptance criteria. The [official Bitwarden passkey documentation](https://bitwarden.com/help/login-with-passkeys/) is useful context for its clients, but does not establish support in every Vaultwarden release or client pairing.

## Acceptance before moving real accounts

For your actual platform, establish supported authentication and encrypted-data unlock, device-loss recovery, backup restoration with a dummy item, authorized client compatibility, reliable updates and off-device protection. Keep your existing recovery methods intact until demonstrated alternatives are reliable. Do not treat a feature announcement or an experimental testing release as sufficient for irreversible credential migration.

The objective is not just entering fewer passwords. It is retaining secure access when the first plan fails.
