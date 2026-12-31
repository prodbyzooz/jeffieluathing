> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimationSnapshotType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AnimationSnapshotType\_t

Schema enum in module `animationsystem`.

## Summary

- Kind: `enum`
- Module: `animationsystem`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ANIMATION_SNAPSHOT_SERVER_SIMULATION` | `0` | `0x00` | - |
| `ANIMATION_SNAPSHOT_CLIENT_SIMULATION` | `1` | `0x01` | - |
| `ANIMATION_SNAPSHOT_CLIENT_PREDICTION` | `2` | `0x02` | - |
| `ANIMATION_SNAPSHOT_CLIENT_INTERPOLATION` | `3` | `0x03` | - |
| `ANIMATION_SNAPSHOT_CLIENT_RENDER` | `4` | `0x04` | - |
| `ANIMATION_SNAPSHOT_FINAL_COMPOSITE` | `5` | `0x05` | - |
| `ANIMATION_SNAPSHOT_MAX` | `6` | `0x06` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AnimationSnapshotBase\_t](/cs2/dumped_data/schema/animationsystem/AnimationSnapshotBase_t) | `m_SnapshotType` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [AnimationSnapshotType\_t](/deadlock/dumped_data/schema/animationsystem/AnimationSnapshotType_t) | enum | identical |

