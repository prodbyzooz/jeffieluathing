> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "HUDPanelDialogVariableString_t"
navbar: dynamic
asidebar: hide
---
# HUDPanelDialogVariableString\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nPanelIdIndex` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nDialogVariableIndex` | [number](/cs2/api_reference/lua/base#number) | 10 (0x0A) | - | - | - |
| `m_sValue` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_bIsSet` | [boolean](/cs2/api_reference/lua/base#boolean) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSCustomHudLayoutState](/cs2/dumped_data/schema/client/CCSCustomHudLayoutState) | `m_vecDialogVariableStrings` | client | - |
| [CCSCustomHudLayoutState](/cs2/dumped_data/schema/server/CCSCustomHudLayoutState) | `m_vecDialogVariableStrings` | server | - |

