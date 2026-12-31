> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CompositeMaterialInputContainerSourceType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CompositeMaterialInputContainerSourceType\_t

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
| `CONTAINER_SOURCE_TYPE_TARGET_MATERIAL` | `0` | `0x00` | `MPropertyFriendlyName`: "Target Material" |
| `CONTAINER_SOURCE_TYPE_MATERIAL_FROM_TARGET_ATTR` | `1` | `0x01` | `MPropertyFriendlyName`: "Material from Target Material Attr" |
| `CONTAINER_SOURCE_TYPE_SPECIFIC_MATERIAL` | `2` | `0x02` | `MPropertyFriendlyName`: "Specified Material" |
| `CONTAINER_SOURCE_TYPE_LOOSE_VARIABLES` | `3` | `0x03` | `MPropertyFriendlyName`: "Loose Variables" |
| `CONTAINER_SOURCE_TYPE_VARIABLE_FROM_TARGET_ATTR` | `4` | `0x04` | `MPropertyFriendlyName`: "Variable from Target Material Attr" |
| `CONTAINER_SOURCE_TYPE_TARGET_INSTANCE_MATERIAL` | `5` | `0x05` | `MPropertyFriendlyName`: "Target Instance Material" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CompositeMaterialInputContainer\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialInputContainer_t) | `m_nCompositeMaterialInputContainerSourceType` | compositematerialslib | - |

