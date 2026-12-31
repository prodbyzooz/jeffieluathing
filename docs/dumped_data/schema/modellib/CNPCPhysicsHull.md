> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNPCPhysicsHull"
navbar: dynamic
asidebar: hide
---
# CNPCPhysicsHull

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MModelGameData`
- `MFgdHelper`: "game\_data\_list\{ key = 'CNPCPhysicsHull' \}"
- `MFgdHelper`: "npcphysicshull\{\}"
- `MCustomFGDMetadata`: "\{ node\_name\_key = 'm\_sName' \}"

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Name"<br />`MPropertySuppressField` |
| `m_eType` | [NPCPhysicsHullType\_t](/cs2/dumped_data/schema/modellib/NPCPhysicsHullType_t) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Type" |
| `m_flCapsuleHeight` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertySuppressExpr`: "m\_eType != eGroundCapsule && m\_eType != eCenteredCapsule && m\_eType != eCenteredCylinder && m\_eType != eGroundCylinder"<br />`MPropertyFriendlyName`: "Height" |
| `m_flCapsuleRadius` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertySuppressExpr`: "m\_eType != eGroundCapsule && m\_eType != eGenericCapsule && m\_eType != eCenteredCapsule && m\_eType != eCenteredCylinder && m\_eType != eGroundCylinder"<br />`MPropertyFriendlyName`: "Radius" |
| `m_vCapsuleCenter1` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 20 (0x14) | - | - | `MPropertySuppressExpr`: "m\_eType != eGenericCapsule"<br />`MPropertyFriendlyName`: "Center 1" |
| `m_vCapsuleCenter2` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 32 (0x20) | - | - | `MPropertySuppressExpr`: "m\_eType != eGenericCapsule"<br />`MPropertyFriendlyName`: "Center 2" |
| `m_flGroundBoxHeight` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | `MPropertySuppressExpr`: "m\_eType != eGroundBox"<br />`MPropertyFriendlyName`: "Height" |
| `m_flGroundBoxWidth` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | `MPropertySuppressExpr`: "m\_eType != eGroundBox"<br />`MPropertyFriendlyName`: "Width" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CNPCPhysicsHull](/deadlock/dumped_data/schema/modellib/CNPCPhysicsHull) | class | differs |

