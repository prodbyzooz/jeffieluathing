> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CompositeMaterialMatchFilter_t"
navbar: dynamic
asidebar: hide
---
# CompositeMaterialMatchFilter\_t

Schema class in module `compositematerialslib`.

## Summary

- Kind: `class`
- Module: `compositematerialslib`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyElementNameFn`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nCompositeMaterialMatchFilterType` | [CompositeMaterialMatchFilterType\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialMatchFilterType_t) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Match Type" |
| `m_strMatchFilter` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Name" |
| `m_strMatchValue` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Value"<br />`MPropertyAttrStateCallback` |
| `m_bPassWhenTrue` | [boolean](/cs2/api_reference/lua/base#boolean) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Pass when True" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CompositeMaterialAssemblyProcedure\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialAssemblyProcedure_t) | `m_vecMatchFilters` | compositematerialslib | - |

