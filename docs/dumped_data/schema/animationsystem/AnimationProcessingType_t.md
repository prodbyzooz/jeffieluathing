> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimationProcessingType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AnimationProcessingType\_t

Schema enum in module `animationsystem`.

## Summary

- Kind: `enum`
- Module: `animationsystem`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ANIMATION_PROCESSING_SERVER_SIMULATION` | `0` | `0x00` | - |
| `ANIMATION_PROCESSING_CLIENT_SIMULATION` | `1` | `0x01` | - |
| `ANIMATION_PROCESSING_CLIENT_PREDICTION` | `2` | `0x02` | - |
| `ANIMATION_PROCESSING_CLIENT_INTERPOLATION` | `3` | `0x03` | - |
| `ANIMATION_PROCESSING_CLIENT_RENDER` | `4` | `0x04` | - |
| `ANIMATION_PROCESSING_MAX` | `5` | `0x05` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AnimationDecodeDebugDump\_t](/cs2/dumped_data/schema/animationsystem/AnimationDecodeDebugDump_t) | `m_processingType` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [AnimationProcessingType\_t](/deadlock/dumped_data/schema/animationsystem/AnimationProcessingType_t) | enum | identical |

