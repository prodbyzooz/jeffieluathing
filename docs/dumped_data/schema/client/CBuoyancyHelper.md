> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBuoyancyHelper"
navbar: dynamic
asidebar: hide
---
# CBuoyancyHelper

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `280 (0x0118)`
- Size bytes: `280`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pController` | [IPhysicsMotionController](/cs2/dumped_data/schema/vphysics2/IPhysicsMotionController)? | 8 (0x08) | - | - | `MPhysPtr` |
| `m_nFluidType` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 24 (0x18) | - | - | - |
| `m_flFluidDensity` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flNeutrallyBuoyantGravity` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flNeutrallyBuoyantLinearDamping` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_flNeutrallyBuoyantAngularDamping` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_bNeutrallyBuoyant` | [boolean](/cs2/api_reference/lua/base#boolean) | 44 (0x2C) | - | - | - |
| `m_vecFractionOfWheelSubmergedForWheelFriction` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 48 (0x30) | - | - | - |
| `m_vecWheelFrictionScales` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 72 (0x48) | - | - | - |
| `m_vecFractionOfWheelSubmergedForWheelDrag` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 96 (0x60) | - | - | - |
| `m_vecWheelDrag` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 120 (0x78) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_TriggerBuoyancy](/cs2/dumped_data/schema/client/C_TriggerBuoyancy) | `m_BuoyancyHelper` | client | - |
| [CFuncWater](/cs2/dumped_data/schema/client/CFuncWater) | `m_BuoyancyHelper` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CBuoyancyHelper](/cs2/dumped_data/schema/server/CBuoyancyHelper) | class | - |
| Deadlock | client | [CBuoyancyHelper](/deadlock/dumped_data/schema/client/CBuoyancyHelper) | class | differs |

