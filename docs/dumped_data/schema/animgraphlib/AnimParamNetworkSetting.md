> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimParamNetworkSetting"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AnimParamNetworkSetting

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Auto` | `0` | `0x00` | `MPropertyFriendlyName`: "Auto" |
| `AlwaysNetwork` | `1` | `0x01` | `MPropertyFriendlyName`: "Always Network" |
| `NeverNetwork` | `2` | `0x02` | `MPropertyFriendlyName`: "Never Network" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CConcreteAnimParameter](/cs2/dumped_data/schema/animgraphlib/CConcreteAnimParameter) | `m_eNetworkSetting` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [AnimParamNetworkSetting](/deadlock/dumped_data/schema/animgraphlib/AnimParamNetworkSetting) | enum | identical |

