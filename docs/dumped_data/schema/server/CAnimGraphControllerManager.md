> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimGraphControllerManager"
navbar: dynamic
asidebar: hide
---
# CAnimGraphControllerManager

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `152 (0x98)`
- Size bytes: `152`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_controllers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimGraphControllerBase](/cs2/dumped_data/schema/server/CAnimGraphControllerBase)&gt; | 0 (0x00) | - | - | - |
| `m_bGraphBindingsCreated` | [boolean](/cs2/api_reference/lua/base#boolean) | 144 (0x90) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseAnimGraph](/cs2/dumped_data/schema/client/CBaseAnimGraph) | `m_graphControllerManager` | client | - |
| [CBaseAnimGraph](/cs2/dumped_data/schema/server/CBaseAnimGraph) | `m_graphControllerManager` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CAnimGraphControllerManager](/deadlock/dumped_data/schema/server/CAnimGraphControllerManager) | class | differs |

