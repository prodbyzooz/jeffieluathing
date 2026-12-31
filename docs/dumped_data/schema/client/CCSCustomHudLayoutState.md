> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSCustomHudLayoutState"
navbar: dynamic
asidebar: hide
---
# CCSCustomHudLayoutState

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `264 (0x0108)`
- Size bytes: `264`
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
| `m_vecDialogVariableStrings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[HUDPanelDialogVariableString\_t](/cs2/dumped_data/schema/server/HUDPanelDialogVariableString_t)&gt; | 80 (0x50) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSCustomHudLayout](/cs2/dumped_data/schema/client/CCSCustomHudLayout) | `m_vecPlayerLayoutStates` | client | - |
| [CCSCustomHudLayout](/cs2/dumped_data/schema/client/CCSCustomHudLayout) | `m_globalLayoutState` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSCustomHudLayoutState](/cs2/dumped_data/schema/server/CCSCustomHudLayoutState) | class | - |

