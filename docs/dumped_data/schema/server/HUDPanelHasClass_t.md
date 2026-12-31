> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "HUDPanelHasClass_t"
navbar: dynamic
asidebar: hide
---
# HUDPanelHasClass\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nPanelIdIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nClassNameIndex` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_eClassStatus` | [EHudPanelClassStatus\_t](/cs2/dumped_data/schema/server/EHudPanelClassStatus_t) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSCustomHudLayoutState](/cs2/dumped_data/schema/client/CCSCustomHudLayoutState) | `m_vecHasClasses` | client | - |
| [CCSCustomHudLayoutState](/cs2/dumped_data/schema/server/CCSCustomHudLayoutState) | `m_vecHasClasses` | server | - |

