> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SceneViewId_t"
navbar: dynamic
asidebar: hide
---
# SceneViewId\_t

Schema class in module `scenesystem`.

## Summary

- Kind: `class`
- Module: `scenesystem`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nViewId` | [integer](/cs2/api_reference/lua/base#integer) | 0 (0x00) | - | - | - |
| `m_nFrameCount` | [integer](/cs2/api_reference/lua/base#integer) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSSDSMsg\_LayerBase](/cs2/dumped_data/schema/scenesystem/CSSDSMsg_LayerBase) | `m_viewId` | scenesystem | - |
| [CSSDSMsg\_ViewRender](/cs2/dumped_data/schema/scenesystem/CSSDSMsg_ViewRender) | `m_viewId` | scenesystem | - |
| [CSSDSMsg\_ViewTargetList](/cs2/dumped_data/schema/scenesystem/CSSDSMsg_ViewTargetList) | `m_viewId` | scenesystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [SceneViewId\_t](/deadlock/dumped_data/schema/scenesystem/SceneViewId_t) | class | differs |

