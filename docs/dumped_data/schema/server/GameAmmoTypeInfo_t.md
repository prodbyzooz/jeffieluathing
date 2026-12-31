> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "GameAmmoTypeInfo_t"
navbar: dynamic
asidebar: hide
---
# GameAmmoTypeInfo\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `AmmoTypeInfo_t`
- Inherited fields: `5`
- Product: Counter-Strike 2

## Inheritance

- [AmmoTypeInfo\_t](/cs2/dumped_data/schema/server/AmmoTypeInfo_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nBuySize` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_nCost` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |

## Inherited Fields From AmmoTypeInfo\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nMaxCarry` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nSplashSize` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 28 (0x1C) | - | - | - |
| `m_nFlags` | [AmmoFlags\_t](/cs2/dumped_data/schema/server/AmmoFlags_t) | 36 (0x24) | - | - | - |
| `m_flMass` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flSpeed` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 44 (0x2C) | - | - | - |

