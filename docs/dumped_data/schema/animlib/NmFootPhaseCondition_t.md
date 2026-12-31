> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmFootPhaseCondition_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NmFootPhaseCondition\_t

Schema enum in module `animlib`.

## Summary

- Kind: `enum`
- Module: `animlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `LeftFootDown` | `0` | `0x00` | - |
| `LeftFootPassing` | `1` | `0x01` | - |
| `RightFootDown` | `2` | `0x02` | - |
| `RightFootPassing` | `3` | `0x03` | - |
| `LeftPhase` | `4` | `0x04` | - |
| `RightPhase` | `5` | `0x05` | - |
| `None` | `6` | `0x06` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmFootEventConditionNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmFootEventConditionNode::CDefinition) | `m_phaseCondition` | animlib | - |
| [CNmFootstepEventPercentageThroughNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmFootstepEventPercentageThroughNode::CDefinition) | `m_phaseCondition` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmFootPhaseCondition\_t](/deadlock/dumped_data/schema/animlib/NmFootPhaseCondition_t) | enum | identical |

