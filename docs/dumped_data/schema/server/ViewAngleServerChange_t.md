> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ViewAngleServerChange_t"
navbar: dynamic
asidebar: hide
---
# ViewAngleServerChange\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nType` | [FixAngleSet\_t](/cs2/dumped_data/schema/server/FixAngleSet_t) | 48 (0x30) | - | - | - |
| `qAngle` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 52 (0x34) | - | - | - |
| `nIndex` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBasePlayerPawn](/cs2/dumped_data/schema/server/CBasePlayerPawn) | `m_ServerViewAngleChanges` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [ViewAngleServerChange\_t](/cs2/dumped_data/schema/client/ViewAngleServerChange_t) | class | - |
| Deadlock | server | [ViewAngleServerChange\_t](/deadlock/dumped_data/schema/server/ViewAngleServerChange_t) | class | differs |

