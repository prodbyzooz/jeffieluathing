> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmFloatChannelData"
navbar: dynamic
asidebar: hide
---
# CNmFloatChannelData

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_skeleton` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_setID` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_channelSettings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmFloatChannelData.ChannelSettings\_t](/cs2/dumped_data/schema/animlib/CNmFloatChannelData::ChannelSettings_t)&gt; | 16 (0x10) | - | - | - |
| `m_compressedData` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 40 (0x28) | - | - | - |
| `m_compressedOffsets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmClip](/cs2/dumped_data/schema/animlib/CNmClip) | `m_floatChannelData` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmFloatChannelData](/deadlock/dumped_data/schema/animlib/CNmFloatChannelData) | class | differs |

