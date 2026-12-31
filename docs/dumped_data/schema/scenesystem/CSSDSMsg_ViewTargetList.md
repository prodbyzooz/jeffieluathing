> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSSDSMsg_ViewTargetList"
navbar: dynamic
asidebar: hide
---
# CSSDSMsg\_ViewTargetList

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
| `m_Targets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSSDSMsg\_ViewTarget](/cs2/dumped_data/schema/scenesystem/CSSDSMsg_ViewTarget)&gt; | 24 (0x18) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [CSSDSMsg\_ViewTargetList](/deadlock/dumped_data/schema/scenesystem/CSSDSMsg_ViewTargetList) | class | differs |

