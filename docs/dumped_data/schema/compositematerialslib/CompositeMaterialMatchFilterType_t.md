> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CompositeMaterialMatchFilterType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CompositeMaterialMatchFilterType\_t

Schema enum in module `compositematerialslib`.

## Summary

- Kind: `enum`
- Module: `compositematerialslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `MATCH_FILTER_MATERIAL_ATTRIBUTE_EXISTS` | `0` | `0x00` | `MPropertyFriendlyName`: "Target Material Attribute Exists" |
| `MATCH_FILTER_MATERIAL_SHADER` | `1` | `0x01` | `MPropertyFriendlyName`: "Target Material Shader Name" |
| `MATCH_FILTER_MATERIAL_NAME_SUBSTR` | `2` | `0x02` | `MPropertyFriendlyName`: "Target Material Name SubStr" |
| `MATCH_FILTER_MATERIAL_ATTRIBUTE_EQUALS` | `3` | `0x03` | `MPropertyFriendlyName`: "Target Material Attribute Equals" |
| `MATCH_FILTER_MATERIAL_PROPERTY_EXISTS` | `4` | `0x04` | `MPropertyFriendlyName`: "Target Material Property Exists" |
| `MATCH_FILTER_MATERIAL_PROPERTY_EQUALS` | `5` | `0x05` | `MPropertyFriendlyName`: "Target Material Property Equals" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CompositeMaterialMatchFilter\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialMatchFilter_t) | `m_nCompositeMaterialMatchFilterType` | compositematerialslib | - |

