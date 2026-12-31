> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBtActionAim"
navbar: dynamic
asidebar: hide
---
# CBtActionAim

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `248 (0xF8)`
- Size bytes: `248`
- Parent: `CBtNode`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [CBtNode](/cs2/dumped_data/schema/server/CBtNode) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_szSensorInputKey` | [string](/cs2/api_reference/lua/base#string) | 104 (0x68) | - | - | - |
| `m_szAimReadyKey` | [string](/cs2/api_reference/lua/base#string) | 128 (0x80) | - | - | - |
| `m_flZoomCooldownTimestamp` | [number](/cs2/api_reference/lua/base#number) | 136 (0x88) | - | - | - |
| `m_bDoneAiming` | [boolean](/cs2/api_reference/lua/base#boolean) | 140 (0x8C) | - | - | - |
| `m_flLerpStartTime` | [number](/cs2/api_reference/lua/base#number) | 144 (0x90) | - | - | - |
| `m_flNextLookTargetLerpTime` | [number](/cs2/api_reference/lua/base#number) | 148 (0x94) | - | - | - |
| `m_flPenaltyReductionRatio` | [number](/cs2/api_reference/lua/base#number) | 152 (0x98) | - | - | - |
| `m_NextLookTarget` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 156 (0x9C) | - | - | - |
| `m_AimTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 168 (0xA8) | - | - | - |
| `m_SniperHoldTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 192 (0xC0) | - | - | - |
| `m_FocusIntervalTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 216 (0xD8) | - | - | - |
| `m_bAcquired` | [boolean](/cs2/api_reference/lua/base#boolean) | 240 (0xF0) | - | - | - |

## Inherited Fields From CBtNode

No fields.

