# Cloudflare R2

| Category | Ring | Kind |
|---|---|---|
| [`infra`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Adopt](../README.md#rings) | Product |

## What it is

Hosted object storage service from Cloudflare. It implements a subset of the [S3 API](s3.md), and [bucket locks](https://developers.cloudflare.com/r2/buckets/bucket-locks/) prevent deletion and overwriting of objects for a set period or indefinitely. Official site: [Cloudflare R2 documentation](https://developers.cloudflare.com/r2/).

## Why mess.systems uses it

Default storage for the offsite copy of the `backup` capability from the first stage. A separate node pulls backups from the NAS and writes them to R2 with [Restic](restic.md), which encrypts the data before sending. Proxmox VE does not write to R2 directly. [RustFS](rustfs.md) remains the local object storage.

Caveats: writing to a bucket with a bucket lock through Restic must be verified on a test stand before relying on it ([restic#5411](https://github.com/restic/restic/issues/5411)). Barman Cloud, used by [CloudNativePG](cloudnative-pg.md), cannot write directly to a locked R2 bucket ([barman#1195](https://github.com/EnterpriseDB/barman/issues/1195), [barman#1253](https://github.com/EnterpriseDB/barman/issues/1253)). An account administrator can remove a bucket lock, so a lock protects against the source's credentials, not against the administrator; keep that role separate, with MFA.

## Alternatives considered

[RustFS](rustfs.md) or another self-hosted S3-compatible store at a second site: needs a second site and its operation. A local NAS alone does not provide a copy at another site. Chosen because it is an independent offsite store with an S3-compatible interface, bucket-scoped tokens and bucket locks.

## Where it applies

- [Backups and snapshots](https://github.com/mess-systems/naming-standard/blob/main/08-operations-objects.md#3-backups-and-snapshots)
- [Capability codes: `backup`, `storage`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`backup`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains), [`storage`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |

## Review trigger

A change to R2 bucket locks, S3 API compatibility or service terms, or the result of the check on how R2 bucket locks work with Restic pruning.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-01 | Adopt | Initial entry for the infra-backup blueprint. |
| 2027-01-02 | Adopt | Added caveats on Restic and Barman Cloud with bucket locks and on who can remove a lock. |
