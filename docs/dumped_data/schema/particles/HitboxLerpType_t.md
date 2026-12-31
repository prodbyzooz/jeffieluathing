> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "HitboxLerpType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# HitboxLerpType\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `HITBOX_LERP_LIFETIME` | `0` | `0x00` | `MPropertyFriendlyName`: "Lerp from Start/End Time" |
| `HITBOX_LERP_CONSTANT` | `1` | `0x01` | `MPropertyFriendlyName`: "Constant" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_MoveToHitbox](/cs2/dumped_data/schema/particles/C_OP_MoveToHitbox) | `m_nLerpType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [HitboxLerpType\_t](/deadlock/dumped_data/schema/particles/HitboxLerpType_t) | enum | identical |

