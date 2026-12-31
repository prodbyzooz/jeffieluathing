> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "BakedLightingInfo_t::BakedShadowAssignment_t"
navbar: dynamic
asidebar: hide
---
# BakedLightingInfo\_t::BakedShadowAssignment\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nLightHash` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nMapHash` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nShadowChannel` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [BakedLightingInfo\_t](/cs2/dumped_data/schema/worldrenderer/BakedLightingInfo_t) | `m_bakedShadows` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [BakedLightingInfo\_t::BakedShadowAssignment\_t](/deadlock/dumped_data/schema/scenesystem/BakedLightingInfo_t::BakedShadowAssignment_t) | class | differs |

