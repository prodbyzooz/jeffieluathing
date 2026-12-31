> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DynamicContinuousContactBehavior_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# DynamicContinuousContactBehavior\_t

Schema enum in module `physicslib`.

## Summary

- Kind: `enum`
- Module: `physicslib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `DYNAMIC_CONTINUOUS_ALLOW_IF_REQUESTED_BY_OTHER_BODY` | `0` | `0x00` | - |
| `DYNAMIC_CONTINUOUS_ALWAYS` | `1` | `0x01` | - |
| `DYNAMIC_CONTINUOUS_NEVER` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPhysicsProp](/cs2/dumped_data/schema/server/CPhysicsProp) | `m_nDynamicContinuousContactBehavior` | server | - |
| [RnBodyDesc\_t](/cs2/dumped_data/schema/physicslib/RnBodyDesc_t) | `m_nDynamicContinuousContactBehavior` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [DynamicContinuousContactBehavior\_t](/deadlock/dumped_data/schema/physicslib/DynamicContinuousContactBehavior_t) | enum | identical |

