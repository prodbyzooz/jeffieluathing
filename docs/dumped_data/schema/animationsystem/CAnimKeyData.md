> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimKeyData"
navbar: dynamic
asidebar: hide
---
# CAnimKeyData

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_boneArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimBone](/cs2/dumped_data/schema/animationsystem/CAnimBone)&gt; | 16 (0x10) | - | - | - |
| `m_userArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimUser](/cs2/dumped_data/schema/animationsystem/CAnimUser)&gt; | 40 (0x28) | - | - | - |
| `m_morphArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 64 (0x40) | - | - | - |
| `m_nChannelElements` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_dataChannelArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimDataChannelDesc](/cs2/dumped_data/schema/animationsystem/CAnimDataChannelDesc)&gt; | 96 (0x60) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimationGroup](/cs2/dumped_data/schema/animationsystem/CAnimationGroup) | `m_decodeKey` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimKeyData](/deadlock/dumped_data/schema/animationsystem/CAnimKeyData) | class | differs |

