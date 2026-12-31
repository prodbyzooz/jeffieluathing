> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "Materials"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# Materials

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 11

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `matGlass` | `0` | `0x00` | - |
| `matWood` | `1` | `0x01` | - |
| `matMetal` | `2` | `0x02` | - |
| `matFlesh` | `3` | `0x03` | - |
| `matCinderBlock` | `4` | `0x04` | - |
| `matCeilingTile` | `5` | `0x05` | - |
| `matComputer` | `6` | `0x06` | - |
| `matUnbreakableGlass` | `7` | `0x07` | - |
| `matRocks` | `8` | `0x08` | - |
| `matWeb` | `9` | `0x09` | - |
| `matNone` | `10` | `0x0A` | - |
| `matLastMaterial` | `11` | `0x0B` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBreakable](/cs2/dumped_data/schema/server/CBreakable) | `m_Material` | server | - |
| [CompositeMaterialEditorPoint\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialEditorPoint_t) | `m_vecCompositeMaterials` | compositematerialslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [Materials](/deadlock/dumped_data/schema/server/Materials) | enum | identical |

