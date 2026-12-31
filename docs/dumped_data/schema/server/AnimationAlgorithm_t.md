> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimationAlgorithm_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AnimationAlgorithm\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eNone` | `0` | `0x00` | - |
| `eSequence` | `1` | `0x01` | - |
| `eAnimGraph2` | `2` | `0x02` | - |
| `eAnimGraph2Secondary` | `3` | `0x03` | - |
| `eCount` | `4` | `0x04` | - |
| `eInvalid` | `-1` | `0xFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseAnimGraphController](/cs2/dumped_data/schema/client/CBaseAnimGraphController) | `m_nAnimationAlgorithm` | client | - |
| [CBaseAnimGraphController](/cs2/dumped_data/schema/client/CBaseAnimGraphController) | `m_nPrevAnimationAlgorithm` | client | - |
| [CBaseAnimGraphController](/cs2/dumped_data/schema/server/CBaseAnimGraphController) | `m_nAnimationAlgorithm` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AnimationAlgorithm\_t](/deadlock/dumped_data/schema/server/AnimationAlgorithm_t) | enum | identical |

