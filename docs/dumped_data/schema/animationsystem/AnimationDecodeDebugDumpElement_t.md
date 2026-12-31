> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimationDecodeDebugDumpElement_t"
navbar: dynamic
asidebar: hide
---
# AnimationDecodeDebugDumpElement\_t

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEntityIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_modelName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_poseParams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 16 (0x10) | - | - | - |
| `m_decodeOps` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 40 (0x28) | - | - | - |
| `m_internalOps` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 64 (0x40) | - | - | - |
| `m_decodedAnims` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 88 (0x58) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AnimationDecodeDebugDump\_t](/cs2/dumped_data/schema/animationsystem/AnimationDecodeDebugDump_t) | `m_elems` | animationsystem | - |
| [AnimationSnapshotBase\_t](/cs2/dumped_data/schema/animationsystem/AnimationSnapshotBase_t) | `m_DecodeDump` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [AnimationDecodeDebugDumpElement\_t](/deadlock/dumped_data/schema/animationsystem/AnimationDecodeDebugDumpElement_t) | class | differs |

