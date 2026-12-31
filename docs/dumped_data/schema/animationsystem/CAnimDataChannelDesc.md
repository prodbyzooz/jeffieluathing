> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimDataChannelDesc"
navbar: dynamic
asidebar: hide
---
# CAnimDataChannelDesc

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_szChannelClass` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_szVariableName` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nType` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_szGrouping` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |
| `m_szDescription` | [string](/cs2/api_reference/lua/base#string) | 56 (0x38) | - | - | - |
| `m_szElementNameArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 72 (0x48) | - | - | - |
| `m_nElementIndexArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 96 (0x60) | - | - | - |
| `m_nElementMaskArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 120 (0x78) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimKeyData](/cs2/dumped_data/schema/animationsystem/CAnimKeyData) | `m_dataChannelArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimDataChannelDesc](/deadlock/dumped_data/schema/animationsystem/CAnimDataChannelDesc) | class | differs |

