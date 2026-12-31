> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ModelConfigAttachmentType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ModelConfigAttachmentType\_t

Schema enum in module `modellib`.

## Summary

- Kind: `enum`
- Module: `modellib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `MODEL_CONFIG_ATTACHMENT_BONE_OR_ATTACHMENT` | `0` | `0x00` | - |
| `MODEL_CONFIG_ATTACHMENT_ROOT_RELATIVE` | `1` | `0x01` | - |
| `MODEL_CONFIG_ATTACHMENT_BONEMERGE` | `2` | `0x02` | - |
| `MODEL_CONFIG_ATTACHMENT_COUNT` | `3` | `0x03` | - |
| `MODEL_CONFIG_ATTACHMENT_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CModelConfigElement\_AttachedModel](/cs2/dumped_data/schema/modellib/CModelConfigElement_AttachedModel) | `m_AttachmentType` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [ModelConfigAttachmentType\_t](/deadlock/dumped_data/schema/modellib/ModelConfigAttachmentType_t) | enum | identical |

