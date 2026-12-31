> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EDestructiblePartDamagePassThroughType"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EDestructiblePartDamagePassThroughType

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Normal` | `0` | `0x00` | `MPropertyDescription`: "Damage reduces the part's health pool and the owner entity equally." |
| `Absorb` | `1` | `0x01` | `MPropertyDescription`: "Damage reduces the part's health pool but not the owner entity until destroyed. (i.e., limited armour)" |
| `InvincibleAbsorb` | `2` | `0x02` | `MPropertyDescription`: "Damage is completely ignored - i.e., this part ignores the health value and does not send damage to the owner entity." |
| `InvinciblePassthrough` | `3` | `0x03` | `MPropertyDescription`: "Damage reduces the owner entity but not the part (health is ignored): part can only be destroyed by gibbing or procedurally." |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDestructiblePart\_DamageLevel](/cs2/dumped_data/schema/server/CDestructiblePart_DamageLevel) | `m_nDamagePassthroughType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [EDestructiblePartDamagePassThroughType](/deadlock/dumped_data/schema/server/EDestructiblePartDamagePassThroughType) | enum | identical |

