> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "Explosions"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# Explosions

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `expRandom` | `0` | `0x00` | - |
| `expDirected` | `1` | `0x01` | - |
| `expUsePrecise` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBreakable](/cs2/dumped_data/schema/server/CBreakable) | `m_Explosion` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [Explosions](/deadlock/dumped_data/schema/server/Explosions) | enum | identical |

