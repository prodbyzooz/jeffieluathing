> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SolveIKChainAnimNodeDebugSetting"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SolveIKChainAnimNodeDebugSetting

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SOLVEIKCHAINANIMNODEDEBUGSETTING_None` | `0` | `0x00` | `MPropertyFriendlyName`: "None" |
| `SOLVEIKCHAINANIMNODEDEBUGSETTING_X_Axis_Circle` | `1` | `0x01` | `MPropertyFriendlyName`: "Debug X Axis Circle" |
| `SOLVEIKCHAINANIMNODEDEBUGSETTING_Y_Axis_Circle` | `2` | `0x02` | `MPropertyFriendlyName`: "Debug Y Axis Circle" |
| `SOLVEIKCHAINANIMNODEDEBUGSETTING_Z_Axis_Circle` | `3` | `0x03` | `MPropertyFriendlyName`: "Debug Z Axis Circle" |
| `SOLVEIKCHAINANIMNODEDEBUGSETTING_Forward` | `4` | `0x04` | `MPropertyFriendlyName`: "Debug Hold Forward" |
| `SOLVEIKCHAINANIMNODEDEBUGSETTING_Up` | `5` | `0x05` | `MPropertyFriendlyName`: "Debug Hold Up" |
| `SOLVEIKCHAINANIMNODEDEBUGSETTING_Left` | `6` | `0x06` | `MPropertyFriendlyName`: "Debug Hold Left" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ChainToSolveData\_t](/cs2/dumped_data/schema/animgraphlib/ChainToSolveData_t) | `m_DebugSetting` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [SolveIKChainAnimNodeDebugSetting](/deadlock/dumped_data/schema/animgraphlib/SolveIKChainAnimNodeDebugSetting) | enum | identical |

