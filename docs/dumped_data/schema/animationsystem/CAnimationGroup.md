> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimationGroup"
navbar: dynamic
asidebar: hide
---
# CAnimationGroup

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `328 (0x0148)`
- Size bytes: `328`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_localHAnimArray_Handle` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 96 (0x60) | - | - | `MKV3TransferName`: "m\_localHAnimArray" |
| `m_includedGroupArray_Handle` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 120 (0x78) | - | - | `MKV3TransferName`: "m\_includedGroupArray" |
| `m_directHSeqGroup_Handle` | [value.View](/cs2/api_reference/engine/value#valueview) | 144 (0x90) | - | - | `MKV3TransferName`: "m\_directHSeqGroup" |
| `m_decodeKey` | [CAnimKeyData](/cs2/dumped_data/schema/animationsystem/CAnimKeyData) | 152 (0x98) | - | - | - |
| `m_szScripts` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 272 (0x0110) | - | - | - |
| `m_AdditionalExtRefs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 296 (0x0128) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimationGroup](/deadlock/dumped_data/schema/animationsystem/CAnimationGroup) | class | differs |

