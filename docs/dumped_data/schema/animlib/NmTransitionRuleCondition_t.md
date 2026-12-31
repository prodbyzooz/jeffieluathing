> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmTransitionRuleCondition_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NmTransitionRuleCondition\_t

Schema enum in module `animlib`.

## Summary

- Kind: `enum`
- Module: `animlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `AnyAllowed` | `0` | `0x00` | `MPropertyFriendlyName`: "Any Allowed" |
| `FullyAllowed` | `1` | `0x01` | `MPropertyFriendlyName`: "Fully Allowed" |
| `ConditionallyAllowed` | `2` | `0x02` | `MPropertyFriendlyName`: "Conditionally Allowed" |
| `Blocked` | `3` | `0x03` | `MPropertyFriendlyName`: "Blocked" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmTransitionEventConditionNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmTransitionEventConditionNode::CDefinition) | `m_ruleCondition` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmTransitionRuleCondition\_t](/deadlock/dumped_data/schema/animlib/NmTransitionRuleCondition_t) | enum | identical |

