> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "IkTargetType"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# IkTargetType

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `IkTarget_Attachment` | `0` | `0x00` | `MPropertyFriendlyName`: "Attachment" |
| `IkTarget_Bone` | `1` | `0x01` | `MPropertyFriendlyName`: "Bone" |
| `IkTarget_Parameter_ModelSpace` | `2` | `0x02` | `MPropertyFriendlyName`: "Parameter (Model Space)" |
| `IkTarget_Parameter_WorldSpace` | `3` | `0x03` | `MPropertyFriendlyName`: "Parameter (World Space)" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [TwoBoneIKSettings\_t](/cs2/dumped_data/schema/animgraphlib/TwoBoneIKSettings_t) | `m_targetType` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [IkTargetType](/deadlock/dumped_data/schema/animgraphlib/IkTargetType) | enum | identical |

