> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerModernJump"
navbar: dynamic
asidebar: hide
---
# CCSPlayerModernJump

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nLastActualJumpPressTick` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flLastActualJumpPressFrac` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nLastUsableJumpPressTick` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flLastUsableJumpPressFrac` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_nLastLandedTick` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flLastLandedFrac` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_flLastLandedVelocityX` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flLastLandedVelocityY` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_flLastLandedVelocityZ` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayer\_MovementServices](/cs2/dumped_data/schema/server/CCSPlayer_MovementServices) | `m_ModernJump` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayerModernJump](/cs2/dumped_data/schema/client/CCSPlayerModernJump) | class | - |

