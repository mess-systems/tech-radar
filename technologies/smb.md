# SMB 3

| Category | Ring | Kind |
|---|---|---|
| [`infra`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) | [Adopt](../README.md#rings) | Specification |

## What it is

Server Message Block (SMB) protocol for sharing files and printer resources between machines. SMB versions 2 and 3 extend the original SMB protocol. The backup blueprint uses SMB 3 and requires the NAS to enforce SMB 3 encryption, for example through the [Samba server smb encrypt setting](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html). Official site: [Microsoft MS-SMB2 specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/5606ad47-5ee0-437a-817e-70c366052962).

## Why mess.systems uses it

Default way for [Proxmox VE](proxmox-ve.md) to write `vzdump` archives to the local NAS, and for the separate node to read them with a read-only account. The blueprint does not choose a NAS vendor; any NAS used for this must provide an encrypted volume and require encrypted SMB 3. Samba is an example implementation, not a required product.

## Alternatives considered

NFS file shares and the [S3 API](s3.md) on [RustFS](rustfs.md). RustFS remains an alternative local store for file backups. SMB 3 is the interface the backup blueprint defines for the local NAS.

## Where it applies

- [Backups and snapshots](https://github.com/mess-systems/naming-standard/blob/main/08-operations-objects.md#3-backups-and-snapshots)
- [Capability codes: `backup`, `storage`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains)

## Capabilities and blueprints

| Capabilities | Blueprints |
|---|---|
| [`backup`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains), [`storage`](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |

## Review trigger

A change to SMB support in Proxmox VE or the Linux CIFS client, a security issue with SMB 3 encryption, or the result of checking the `seal` mount option with Proxmox VE.

## History

| Date | Ring | Change |
|---|---|---|
| 2027-01-01 | Adopt | Initial entry for the infra-backup blueprint. |
