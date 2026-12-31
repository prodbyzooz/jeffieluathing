> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimLocalHierarchy"
navbar: dynamic
asidebar: hide
---
# CAnimLocalHierarchy

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sBone` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_sNewParent` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_nStartFrame` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nPeakFrame` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nTailFrame` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_nEndFrame` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimDesc](/cs2/dumped_data/schema/animationsystem/CAnimDesc) | `m_hierarchyArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimLocalHierarchy](/deadlock/dumped_data/schema/animationsystem/CAnimLocalHierarchy) | class | differs |

