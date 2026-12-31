> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSSDSEndFrameViewInfo"
navbar: dynamic
asidebar: hide
---
# CSSDSEndFrameViewInfo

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
| `m_ViewName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSSDSMsg\_EndFrame](/cs2/dumped_data/schema/scenesystem/CSSDSMsg_EndFrame) | `m_Views` | scenesystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [CSSDSEndFrameViewInfo](/deadlock/dumped_data/schema/scenesystem/CSSDSEndFrameViewInfo) | class | differs |

