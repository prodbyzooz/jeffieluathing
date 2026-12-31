> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CollisionDetailLayerInfo_t"
navbar: dynamic
asidebar: hide
---
# CollisionDetailLayerInfo\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MVDataRoot`
- `MVDataOutlinerLeafNameFn`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sDescription` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Description"<br />`MPropertyDescription`: "How the detail layer is meant to be used" |
| `m_sFriendlyName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Friendly Name"<br />`MPropertyDescription`: "How name is displayed in tools" |
| `m_bIsQueryOnly` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | `MPropertyDescription`: "Only query can use this layer, not collision" |
| `m_sParentDetailLayer` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | `MPropertyDescription`: "Parent detail layers automatically include the child layer" |
| `m_vecSubtreeDetailLayers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CollisionDetailLayerInfo\_t.Name\_t](/cs2/dumped_data/schema/physicslib/CollisionDetailLayerInfo_t::Name_t)&gt; | 32 (0x20) | - | - | `MPropertySuppressField` |
| `m_bNotPickable` | [boolean](/cs2/api_reference/lua/base#boolean) | 56 (0x38) | - | - | `MPropertySuppressField` |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [CollisionDetailLayerInfo\_t](/deadlock/dumped_data/schema/physicslib/CollisionDetailLayerInfo_t) | class | differs |

