# Zstandard

| Category | Ring | Kind |
|---|---|---|
| [`infra`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Adopt](../README.md#rings) | Product |

## What it is

Lossless compression algorithm with a reference implementation: a library and the `zstd` command-line utility, dual-licensed under BSD or GPLv2. The format is specified in [RFC 8878](https://www.rfc-editor.org/rfc/rfc8878.html). Official site: [facebook/zstd](https://github.com/facebook/zstd).

## Why mess.systems uses it

Compresses [Proxmox VE](proxmox-ve.md) `vzdump` archives for the `backup` capability. The separate node runs `zstd -t` to check each archive before copying it to the offsite repository.

## Alternatives considered

gzip, LZO and uncompressed archives. The backup blueprint uses zstd for both creating and checking `vzdump` archives.

## Where it applies

- [Backups and snapshots](https://github.com/mess-systems/naming-standard/blob/main/08-operations-objects.md#3-backups-and-snapshots)
- [Capability codes: `backup`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`backup`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |

## Review trigger

A license change, a security issue in the decompressor, or a change to the compression formats supported by Proxmox VE.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-01 | Adopt | Initial entry for the infra-backup blueprint. |
