> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimLoopMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AnimLoopMode\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ANIM_LOOP_MODE_NOT_LOOPING` | `0` | `0x00` | - |
| `ANIM_LOOP_MODE_LOOPING` | `1` | `0x01` | - |
| `ANIM_LOOP_MODE_USE_SEQUENCE_SETTINGS` | `2` | `0x02` | - |
| `ANIM_LOOP_MODE_COUNT` | `3` | `0x03` | `MPropertySuppressEnumerator` |
| `ANIM_LOOP_MODE_INVALID` | `-1` | `0xFFFFFFFF` | `MPropertySuppressEnumerator` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSGO\_PreviewModel](/cs2/dumped_data/schema/client/C_CSGO_PreviewModel) | `m_nDefaultAnimLoopMode` | client | - |
| [C\_DynamicProp](/cs2/dumped_data/schema/client/C_DynamicProp) | `m_nIdleAnimLoopMode` | client | - |
| [CBaseAnimGraphController](/cs2/dumped_data/schema/client/CBaseAnimGraphController) | `m_nAnimLoopMode` | client | - |
| [SequenceHistory\_t](/cs2/dumped_data/schema/client/SequenceHistory_t) | `m_nSeqLoopMode` | client | - |
| [CBaseAnimGraphController](/cs2/dumped_data/schema/server/CBaseAnimGraphController) | `m_nAnimLoopMode` | server | - |
| [CDynamicProp](/cs2/dumped_data/schema/server/CDynamicProp) | `m_nIdleAnimLoopMode` | server | - |
| [SequenceHistory\_t](/cs2/dumped_data/schema/server/SequenceHistory_t) | `m_nSeqLoopMode` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AnimLoopMode\_t](/deadlock/dumped_data/schema/server/AnimLoopMode_t) | enum | identical |

