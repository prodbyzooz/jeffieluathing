> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSCustomHudLayoutState"
navbar: dynamic
asidebar: hide
---
# CCSCustomHudLayoutState

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `408 (0x0198)`
- Size bytes: `408`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_playerSlot` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |
| `m_bInputCaptureEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 52 (0x34) | - | - | - |
| `m_vecHasClasses` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[HUDPanelHasClass\_t](/cs2/dumped_data/schema/server/HUDPanelHasClass_t)&gt; | 56 (0x38) | - | - | - |
| `m_vecDialogVariableStrings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[HUDPanelDialogVariableString\_t](/cs2/dumped_data/schema/server/HUDPanelDialogVariableString_t)&gt; | 152 (0x98) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSCustomHudLayout](/cs2/dumped_data/schema/server/CCSCustomHudLayout) | `m_vecPlayerLayoutStates` | server | - |
| [CCSCustomHudLayout](/cs2/dumped_data/schema/server/CCSCustomHudLayout) | `m_globalLayoutState` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSCustomHudLayoutState](/cs2/dumped_data/schema/client/CCSCustomHudLayoutState) | class | - |

