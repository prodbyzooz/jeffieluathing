> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MaterialOverride_t"
navbar: dynamic
asidebar: hide
---
# MaterialOverride\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `BaseSceneObjectOverride_t`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [BaseSceneObjectOverride\_t](/cs2/dumped_data/schema/worldrenderer/BaseSceneObjectOverride_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nSubSceneObject` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nDrawCallIndex` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_pMaterial` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `m_vLinearTintColor` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 24 (0x18) | - | - | - |

## Inherited Fields From BaseSceneObjectOverride\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nSceneObjectIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [WorldNode\_t](/cs2/dumped_data/schema/worldrenderer/WorldNode_t) | `m_materialOverrides` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [MaterialOverride\_t](/deadlock/dumped_data/schema/scenesystem/MaterialOverride_t) | class | differs |

