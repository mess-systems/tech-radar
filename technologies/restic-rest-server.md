# Restic rest-server

| Category | Ring | Kind |
|---|---|---|
| [`infra`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

HTTP server for the REST backend of [Restic](restic.md) (BSD 2-Clause). With `--append-only`, clients can create new backups but cannot delete or modify existing backups. Official repository: [restic/rest-server](https://github.com/restic/rest-server).

## Why mess.systems uses it

Candidate for append-only storage of file backups and database dumps for the `backup` capability. Evaluation only.

Clients would write through a server started with `--append-only`. A separate, secured client would run cleanup, using `restic forget --keep-within`, as recommended in [Restic, removing backup snapshots](https://restic.readthedocs.io/en/stable/060_forget.html).

## Alternatives considered

- A separate node that pulls backups from primary backup storage and writes them with Restic to [Cloudflare R2](cloudflare-r2.md): the current design of the infra-backup blueprint.
- [Proxmox Backup Server](proxmox-backup-server.md): separates backup and deletion permissions and is designed for virtual machine backups.

## Where it applies

- [Backups and snapshots](https://github.com/mess-systems/naming-standard/blob/main/08-operations-objects.md#3-backups-and-snapshots)
- [Capability codes: `backup`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`backup`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |

## Review trigger

After a test of append-only backups, cleanup and restore, promote to Trial or drop the entry. Also review on a license or maintenance change.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-02 | Assess | Initial entry as an optional append-only backend for Restic. |
