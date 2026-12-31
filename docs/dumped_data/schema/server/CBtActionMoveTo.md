> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBtActionMoveTo"
navbar: dynamic
asidebar: hide
---
# CBtActionMoveTo

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `232 (0xE8)`
- Size bytes: `232`
- Parent: `CBtNode`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [CBtNode](/cs2/dumped_data/schema/server/CBtNode) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_szDestinationInputKey` | [string](/cs2/api_reference/lua/base#string) | 96 (0x60) | - | - | - |
| `m_szHidingSpotInputKey` | [string](/cs2/api_reference/lua/base#string) | 104 (0x68) | - | - | - |
| `m_szThreatInputKey` | [string](/cs2/api_reference/lua/base#string) | 112 (0x70) | - | - | - |
| `m_vecDestination` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 120 (0x78) | - | - | - |
| `m_bAutoLookAdjust` | [boolean](/cs2/api_reference/lua/base#boolean) | 132 (0x84) | - | - | - |
| `m_bComputePath` | [boolean](/cs2/api_reference/lua/base#boolean) | 133 (0x85) | - | - | - |
| `m_flDamagingAreasPenaltyCost` | [number](/cs2/api_reference/lua/base#number) | 136 (0x88) | - | - | - |
| `m_CheckApproximateCornersTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 144 (0x90) | - | - | - |
| `m_CheckHighPriorityItem` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 168 (0xA8) | - | - | - |
| `m_RepathTimer` | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | 192 (0xC0) | - | - | - |
| `m_flArrivalEpsilon` | [number](/cs2/api_reference/lua/base#number) | 216 (0xD8) | - | - | - |
| `m_flAdditionalArrivalEpsilon2D` | [number](/cs2/api_reference/lua/base#number) | 220 (0xDC) | - | - | - |
| `m_flHidingSpotCheckDistanceThreshold` | [number](/cs2/api_reference/lua/base#number) | 224 (0xE0) | - | - | - |
| `m_flNearestAreaDistanceThreshold` | [number](/cs2/api_reference/lua/base#number) | 228 (0xE4) | - | - | - |

## Inherited Fields From CBtNode

No fields.

