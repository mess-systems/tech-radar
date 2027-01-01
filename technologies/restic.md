# Restic

| Category | Ring | Kind |
|---|---|---|
| [`infra`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Trial](../README.md#rings) | Product |

## What it is

Backup program in a single executable that supports many storage types, transfers only changed data, encrypts every part of the repository and allows verifying that data can be restored (BSD-2-Clause). Official site: [restic.net](https://restic.net/).

## Why mess.systems uses it

Backs up workstation state that is not in git, dotfiles or the workstation description, to S3-compatible object storage. Everything else on a workstation is rebuilt rather than restored.

The infra-backup blueprint also uses Restic, within the same Trial ring, for the encrypted offsite copy of server and database backups in [Cloudflare R2](cloudflare-r2.md). A separate node pulls the backups from the NAS. Whole virtual machines are restored with [Proxmox VE](proxmox-ve.md) or, after evaluation, [Proxmox Backup Server](proxmox-backup-server.md). A successful restore check is required before Restic is put into use for infrastructure backups.

Restic with Cloudflare R2 bucket locks still needs verification on a test stand: create, read, restore and clean up backups there. Restic creates and removes temporary lock files in its repository, which complicates storage with retention policies ([Restic issue #5411](https://github.com/restic/restic/issues/5411)).

## Alternatives considered

Full-disk backup: answers "keep the data" rather than "get back to work" and also restores a broken state.

## Where it applies

- [Capability codes: `backup`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`backup`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages), [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |

## Review trigger

One cycle of restore drills: promote to Adopt or replace.

## History

| Date | Ring | Change |
|---|---|---|
| 2026-11-15 | Trial | Initial entry. |
| 2027-01-01 | Trial | Scope extended to offsite infrastructure backups (infra-backup); a successful restore check is required before use. |
| 2027-01-02 | Trial | Added the requirement to verify Restic with Cloudflare R2 bucket locks on a test stand. |
