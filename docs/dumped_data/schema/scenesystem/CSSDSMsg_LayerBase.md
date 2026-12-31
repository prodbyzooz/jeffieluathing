> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSSDSMsg_LayerBase"
navbar: dynamic
asidebar: hide
---
# CSSDSMsg\_LayerBase

Schema class in module `scenesystem`.

## Summary

- Kind: `class`
- Module: `scenesystem`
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
| `m_viewId` | [SceneViewId\_t](/cs2/dumped_data/schema/scenesystem/SceneViewId_t) | 0 (0x00) | - | - | - |
| `m_ViewName` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_nLayerId` | [integer](/cs2/api_reference/lua/base#integer) | 24 (0x18) | - | - | - |
| `m_LayerName` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_displayText` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSSDSMsg\_PostLayer](/cs2/dumped_data/schema/scenesystem/CSSDSMsg_PostLayer) | - | scenesystem | class |
| [CSSDSMsg\_PreLayer](/cs2/dumped_data/schema/scenesystem/CSSDSMsg_PreLayer) | - | scenesystem | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [CSSDSMsg\_LayerBase](/deadlock/dumped_data/schema/scenesystem/CSSDSMsg_LayerBase) | class | differs |

