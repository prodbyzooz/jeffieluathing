> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PoseType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PoseType\_t

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 255

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `POSETYPE_STATIC` | `0` | `0x00` | - |
| `POSETYPE_DYNAMIC` | `1` | `0x01` | - |
| `POSETYPE_INVALID` | `255` | `0xFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPoseHandle](/cs2/dumped_data/schema/animgraphlib/CPoseHandle) | `m_eType` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [PoseType\_t](/deadlock/dumped_data/schema/animgraphlib/PoseType_t) | enum | identical |

