> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SnapshotIndexType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SnapshotIndexType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SNAPSHOT_INDEX_INCREMENT` | `0` | `0x00` | `MPropertyFriendlyName`: "Increment Index" |
| `SNAPSHOT_INDEX_DIRECT` | `1` | `0x01` | `MPropertyFriendlyName`: "Direct Set of Index" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_InitSkinnedPositionFromCPSnapshot](/cs2/dumped_data/schema/particles/C_INIT_InitSkinnedPositionFromCPSnapshot) | `m_nIndexType` | particles | - |
| [C\_OP\_MovementSkinnedPositionFromCPSnapshot](/cs2/dumped_data/schema/particles/C_OP_MovementSkinnedPositionFromCPSnapshot) | `m_nIndexType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [SnapshotIndexType\_t](/deadlock/dumped_data/schema/particles/SnapshotIndexType_t) | enum | identical |

