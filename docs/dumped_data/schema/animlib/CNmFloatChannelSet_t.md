> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmFloatChannelSet_t"
navbar: dynamic
asidebar: hide
---
# CNmFloatChannelSet\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ID` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_channelIDs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmSkeleton](/cs2/dumped_data/schema/animlib/CNmSkeleton) | `m_floatChannelSets` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmFloatChannelSet\_t](/deadlock/dumped_data/schema/animlib/CNmFloatChannelSet_t) | class | differs |

