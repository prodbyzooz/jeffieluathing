> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNavPathCost"
navbar: dynamic
asidebar: hide
---
# CNavPathCost

Schema class in module `navlib`.

## Summary

- Kind: `class`
- Module: `navlib`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `INavPathCost`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [INavPathCost](/cs2/dumped_data/schema/navlib/INavPathCost) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bAllowLadders` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_bCanFly` | [boolean](/cs2/api_reference/lua/base#boolean) | 17 (0x11) | - | - | - |
| `m_bCanSwim` | [boolean](/cs2/api_reference/lua/base#boolean) | 18 (0x12) | - | - | - |
| `m_flWaterToGroundMaxHeight` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flGroundToWaterMaxHeight` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flGroundToWaterTransitionDistance` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flWaterToGroundTransitionDistance` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flFlyingTransitionTolerance` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_bOptimizeFlySpacePathfinds` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |
| `m_bStringPullFlySpacePathfinds` | [boolean](/cs2/api_reference/lua/base#boolean) | 41 (0x29) | - | - | - |
| `m_bSupportsTransitions` | [boolean](/cs2/api_reference/lua/base#boolean) | 42 (0x2A) | - | - | - |
| `m_flTransitionPenalty` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |

## Inherited Fields From INavPathCost

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_navHull` | [NavHull\_t](/cs2/dumped_data/schema/navlib/NavHull_t) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ApproachAreaCost](/cs2/dumped_data/schema/server/ApproachAreaCost) | - | server | class |
| [ChickenPathCost](/cs2/dumped_data/schema/server/ChickenPathCost) | - | server | class |
| [CNavPathCostForTests](/cs2/dumped_data/schema/server/CNavPathCostForTests) | - | server | class |
| [HostagePathCost](/cs2/dumped_data/schema/server/HostagePathCost) | - | server | class |
| [PathCost](/cs2/dumped_data/schema/server/PathCost) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | navlib | [CNavPathCost](/deadlock/dumped_data/schema/navlib/CNavPathCost) | class | differs |

