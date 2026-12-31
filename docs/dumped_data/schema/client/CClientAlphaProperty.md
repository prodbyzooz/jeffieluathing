> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CClientAlphaProperty"
navbar: dynamic
asidebar: hide
---
# CClientAlphaProperty

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `IClientAlphaProperty`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [IClientAlphaProperty](/cs2/dumped_data/schema/client/IClientAlphaProperty) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nDesyncOffset` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "14 (offset not encoded by schema)" |
| `m_bAlphaOverride` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bShadowAlphaOverride` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_nRenderMode` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "3 (offset not encoded by schema)" |
| `m_nRenderFX` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "5 (offset not encoded by schema)" |
| `m_nDistFadeStart` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nDistFadeEnd` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `m_nAlpha` | [number](/cs2/api_reference/lua/base#number) | 23 (0x17) | - | - | - |
| `m_flFadeScale` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flRenderFxStartTime` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flRenderFxDuration` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |

## Inherited Fields From IClientAlphaProperty

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | `m_pClientAlphaProperty` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | client | [CClientAlphaProperty](/deadlock/dumped_data/schema/client/CClientAlphaProperty) | class | differs |

