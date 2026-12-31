> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "sndopvarlatchdata_t"
navbar: dynamic
asidebar: hide
---
# sndopvarlatchdata\_t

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
| `m_iszStack` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_iszOperator` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_iszOpvar` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_flVal` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_vPos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 36 (0x24) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBasePlayerPawn](/cs2/dumped_data/schema/server/CBasePlayerPawn) | `m_sndOpvarLatchData` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [sndopvarlatchdata\_t](/deadlock/dumped_data/schema/server/sndopvarlatchdata_t) | class | differs |

