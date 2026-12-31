> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SoundOpvarTraceResult_t"
navbar: dynamic
asidebar: hide
---
# SoundOpvarTraceResult\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `20 (0x14)`
- Size bytes: `20`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `vPos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `bDidHit` | [boolean](/cs2/api_reference/lua/base#boolean) | 12 (0x0C) | - | - | - |
| `flDistSqrToCenter` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSoundOpvarSetAutoRoomEntity](/cs2/dumped_data/schema/server/CSoundOpvarSetAutoRoomEntity) | `m_traceResults` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SoundOpvarTraceResult\_t](/deadlock/dumped_data/schema/server/SoundOpvarTraceResult_t) | class | differs |

