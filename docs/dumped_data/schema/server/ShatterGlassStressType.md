> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ShatterGlassStressType"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ShatterGlassStressType

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SHATTERGLASS_BLUNT` | `0` | `0x00` | - |
| `SHATTERGLASS_BALLISTIC` | `1` | `0x01` | - |
| `SHATTERGLASS_PULSE` | `2` | `0x02` | - |
| `SHATTERGLASS_EXPLOSIVE` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CShatterGlassShard](/cs2/dumped_data/schema/server/CShatterGlassShard) | `m_ShatterStressType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ShatterGlassStressType](/deadlock/dumped_data/schema/server/ShatterGlassStressType) | enum | identical |

