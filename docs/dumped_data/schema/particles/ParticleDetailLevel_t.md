> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleDetailLevel_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleDetailLevel\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLEDETAIL_LOW` | `0` | `0x00` | `MPropertyFriendlyName`: "Low" |
| `PARTICLEDETAIL_MEDIUM` | `1` | `0x01` | `MPropertyFriendlyName`: "Medium" |
| `PARTICLEDETAIL_HIGH` | `2` | `0x02` | `MPropertyFriendlyName`: "High" |
| `PARTICLEDETAIL_ULTRA` | `3` | `0x03` | `MPropertyFriendlyName`: "Ultra" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ParticleChildrenInfo\_t](/cs2/dumped_data/schema/particles/ParticleChildrenInfo_t) | `m_nDetailLevel` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleDetailLevel\_t](/deadlock/dumped_data/schema/particles/ParticleDetailLevel_t) | enum | identical |

