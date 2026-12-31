> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AmmoTypeInfo_t"
navbar: dynamic
asidebar: hide
---
# AmmoTypeInfo\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nMaxCarry` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nSplashSize` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 28 (0x1C) | - | - | - |
| `m_nFlags` | [AmmoFlags\_t](/cs2/dumped_data/schema/server/AmmoFlags_t) | 36 (0x24) | - | - | - |
| `m_flMass` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flSpeed` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 44 (0x2C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [GameAmmoTypeInfo\_t](/cs2/dumped_data/schema/server/GameAmmoTypeInfo_t) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [AmmoTypeInfo\_t](/deadlock/dumped_data/schema/server/AmmoTypeInfo_t) | class | differs |

