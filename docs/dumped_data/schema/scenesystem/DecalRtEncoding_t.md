> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DecalRtEncoding_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# DecalRtEncoding\_t

Schema enum in module `scenesystem`.

## Summary

- Kind: `enum`
- Module: `scenesystem`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 255

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `kDecalMin` | `0` | `0x00` | `MPropertySuppressEnumerator` |
| `kDecalBlood` | `0` | `0x00` | - |
| `kDecalDefault` | `0` | `0x00` | `MPropertySuppressEnumerator` |
| `kDecalCloak` | `1` | `0x01` | - |
| `kDecalMax` | `2` | `0x02` | `MPropertySuppressEnumerator` |
| `kDecalInvalid` | `255` | `0xFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | `m_nRequiredDecalRtEncoding` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [DecalRtEncoding\_t](/deadlock/dumped_data/schema/scenesystem/DecalRtEncoding_t) | enum | identical |

