> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MovementData"
navbar: dynamic
asidebar: hide
---
# MovementData

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `232 (0xE8)`
- Size bytes: `232`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_goalWayPointPos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_vMoveDir` | [value.View](/cs2/api_reference/engine/value#valueview) | 12 (0x0C) | - | - | - |
| `m_vAcceleration` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |
| `m_flCurrentMoveSpeed` | [value.View](/cs2/api_reference/engine/value#valueview) | 52 (0x34) | - | - | - |
| `m_flTargetMoveSpeed` | [value.View](/cs2/api_reference/engine/value#valueview) | 64 (0x40) | - | - | - |
| `m_flGoalDistance` | [value.View](/cs2/api_reference/engine/value#valueview) | 76 (0x4C) | - | - | - |
| `m_flBoundaryRadius` | [value.View](/cs2/api_reference/engine/value#valueview) | 88 (0x58) | - | - | - |
| `m_bGoalChanged` | [boolean](/cs2/api_reference/lua/base#boolean) | 100 (0x64) | - | - | - |
| `m_bHasPath` | [value.View](/cs2/api_reference/engine/value#valueview) | 104 (0x68) | - | - | - |
| `m_flFacingHeading` | [value.View](/cs2/api_reference/engine/value#valueview) | 116 (0x74) | - | - | - |
| `m_vManualFacingDirection` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 128 (0x80) | - | - | - |
| `m_vManualFacingTarget` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 140 (0x8C) | - | - | - |
| `m_nFacingMode` | [value.View](/cs2/api_reference/engine/value#valueview) | 152 (0x98) | - | - | - |
| `m_bForceFacing` | [value.View](/cs2/api_reference/engine/value#valueview) | 164 (0xA4) | - | - | - |
| `m_nActiveMotorIndex` | [value.View](/cs2/api_reference/engine/value#valueview) | 176 (0xB0) | - | - | - |
| `m_bOnGround` | [value.View](/cs2/api_reference/engine/value#valueview) | 188 (0xBC) | - | - | - |
| `m_vFacingPosition` | [value.View](/cs2/api_reference/engine/value#valueview) | 200 (0xC8) | - | - | - |
| `m_vPrevFacingPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 220 (0xDC) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [MovementData](/deadlock/dumped_data/schema/animgraphlib/MovementData) | class | differs |

