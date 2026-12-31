> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CompMatPropertyMutatorConditionType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CompMatPropertyMutatorConditionType\_t

Schema enum in module `compositematerialslib`.

## Summary

- Kind: `enum`
- Module: `compositematerialslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `COMP_MAT_MUTATOR_CONDITION_INPUT_CONTAINER_EXISTS` | `0` | `0x00` | `MPropertyFriendlyName`: "Input Container Exists" |
| `COMP_MAT_MUTATOR_CONDITION_INPUT_CONTAINER_VALUE_EXISTS` | `1` | `0x01` | `MPropertyFriendlyName`: "Input Container Variable Exists" |
| `COMP_MAT_MUTATOR_CONDITION_INPUT_CONTAINER_VALUE_EQUALS` | `2` | `0x02` | `MPropertyFriendlyName`: "Input Container Variable Exists and Equals" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CompMatMutatorCondition\_t](/cs2/dumped_data/schema/compositematerialslib/CompMatMutatorCondition_t) | `m_nMutatorCondition` | compositematerialslib | - |

