> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimationSnapshotBase_t"
navbar: dynamic
asidebar: hide
---
# AnimationSnapshotBase\_t

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `272 (0x0110)`
- Size bytes: `272`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flRealTime` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_rootToWorld` | [matrix3x4a\_t](/cs2/api_reference/mathlib/matrix3x4#matrix3x4a_t) | 16 (0x10) | - | - | - |
| `m_bBonesInWorldSpace` | [boolean](/cs2/api_reference/lua/base#boolean) | 64 (0x40) | - | - | - |
| `m_boneSetupMask` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 72 (0x48) | - | - | - |
| `m_boneTransforms` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[matrix3x4a\_t](/cs2/api_reference/mathlib/matrix3x4#matrix3x4a_t)&gt; | 96 (0x60) | - | - | - |
| `m_flexControllers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 120 (0x78) | - | - | - |
| `m_SnapshotType` | [AnimationSnapshotType\_t](/cs2/dumped_data/schema/animationsystem/AnimationSnapshotType_t) | 144 (0x90) | - | - | - |
| `m_bHasDecodeDump` | [boolean](/cs2/api_reference/lua/base#boolean) | 148 (0x94) | - | - | - |
| `m_DecodeDump` | [AnimationDecodeDebugDumpElement\_t](/cs2/dumped_data/schema/animationsystem/AnimationDecodeDebugDumpElement_t) | 152 (0x98) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AnimationSnapshot\_t](/cs2/dumped_data/schema/animationsystem/AnimationSnapshot_t) | - | animationsystem | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [AnimationSnapshotBase\_t](/deadlock/dumped_data/schema/animationsystem/AnimationSnapshotBase_t) | class | differs |

