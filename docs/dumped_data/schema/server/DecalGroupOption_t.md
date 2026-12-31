> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DecalGroupOption_t"
navbar: dynamic
asidebar: hide
---
# DecalGroupOption\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hMaterial` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_sSequenceName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_flProbability` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_bEnableAngleBetweenNormalAndGravityRange` | [boolean](/cs2/api_reference/lua/base#boolean) | 20 (0x14) | - | - | - |
| `m_flMinAngleBetweenNormalAndGravity` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertySuppressExpr`: "m\_bEnableAngleBetweenNormalAndGravityRange == 0" |
| `m_flMaxAngleBetweenNormalAndGravity` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MPropertySuppressExpr`: "m\_bEnableAngleBetweenNormalAndGravityRange == 0" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDecalGroupVData](/cs2/dumped_data/schema/server/CDecalGroupVData) | `m_vecOptions` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [DecalGroupOption\_t](/deadlock/dumped_data/schema/server/DecalGroupOption_t) | class | differs |

