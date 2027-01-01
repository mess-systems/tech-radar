# Proxmox Backup Server

| Category | Ring | Kind |
|---|---|---|
| [`infra`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Assess](../README.md#rings) | Product |

## What it is

Open-source backup server (AGPL-3.0) for incremental, deduplicated backups with client-side encryption. It can synchronize data between sites. Official site: [Proxmox Backup Server introduction](https://pbs.proxmox.com/docs/introduction.html).

## Why mess.systems uses it

Candidate for backups of [Proxmox VE](proxmox-ve.md) virtual machines and containers from the middle stage of the backup blueprint. Evaluation only: it is not used in production until it moves to Trial or Adopt. [Cloudflare R2](cloudflare-r2.md) remains an independent locked offsite copy at every stage.

## Assessment conditions

- A protected copy on another PBS is pulled by that server. The sync job keeps `remove-vanished` disabled, so deletions on the remote source are not repeated on the receiving server ([Proxmox Backup Server, managing remotes](https://pbs.proxmox.com/docs/managing-remotes.html)).
- Backup clients use API tokens that have only `Datastore.Backup`. This privilege allows creating backups, but not deleting or altering existing ones. Pruning runs on PBS under a separate account ([Proxmox Backup Server, storage and ransomware protection](https://pbs.proxmox.com/docs/storage.html); [API tokens](https://pbs.proxmox.com/docs/user-management.html)).
- The assessment confirms both conditions with negative tests and restores data from the protected copy.

## Alternatives considered

Continue with Proxmox VE `vzdump` to NAS and offsite copies with [Restic](restic.md). Using Restic for whole virtual machines: native Proxmox restore is more convenient for that case.

## Where it applies

- [Backups and snapshots](https://github.com/mess-systems/naming-standard/blob/main/08-operations-objects.md#3-backups-and-snapshots)
- [Capability codes: `backup`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`backup`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |

## Review trigger

Before moving to the middle stage: verify how PBS backups are transferred to Cloudflare R2 and run a restore drill, then promote to Trial or Adopt or replace it. Also review on a license or maintenance change.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-01 | Assess | Initial entry for the infra-backup blueprint. |
| 2027-01-02 | Assess | Added assessment conditions for pull synchronization and backup-only tokens. |
