> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DynamicVolumeDef_t"
navbar: dynamic
asidebar: hide
---
# DynamicVolumeDef\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `m_source` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_target` | [value.View](/cs2/api_reference/engine/value#valueview) | 4 (0x04) | - | - | - |
| `m_nHullIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_vSourceAnchorPos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `m_vTargetAnchorPos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 24 (0x18) | - | - | - |
| `m_nAreaSrc` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nAreaDst` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_bAttached` | [boolean](/cs2/api_reference/lua/base#boolean) | 44 (0x2C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDynamicNavConnectionsVolume](/cs2/dumped_data/schema/server/CDynamicNavConnectionsVolume) | `m_vecConnections` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [DynamicVolumeDef\_t](/deadlock/dumped_data/schema/server/DynamicVolumeDef_t) | class | differs |

