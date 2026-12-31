> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimEncodeDifference"
navbar: dynamic
asidebar: hide
---
# CAnimEncodeDifference

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `168 (0xA8)`
- Size bytes: `168`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_boneArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimBoneDifference](/cs2/dumped_data/schema/animationsystem/CAnimBoneDifference)&gt; | 0 (0x00) | - | - | - |
| `m_morphArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimMorphDifference](/cs2/dumped_data/schema/animationsystem/CAnimMorphDifference)&gt; | 24 (0x18) | - | - | - |
| `m_userArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimUserDifference](/cs2/dumped_data/schema/animationsystem/CAnimUserDifference)&gt; | 48 (0x30) | - | - | - |
| `m_bHasRotationBitArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 72 (0x48) | - | - | - |
| `m_bHasMovementBitArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 96 (0x60) | - | - | - |
| `m_bHasMorphBitArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 120 (0x78) | - | - | - |
| `m_bHasUserBitArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 144 (0x90) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimEncodedFrames](/cs2/dumped_data/schema/animationsystem/CAnimEncodedFrames) | `m_usageDifferences` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimEncodeDifference](/deadlock/dumped_data/schema/animationsystem/CAnimEncodeDifference) | class | differs |

