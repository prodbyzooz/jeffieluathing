> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBot"
navbar: dynamic
asidebar: hide
---
# CBot

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `256 (0x0100)`
- Size bytes: `256`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pController` | [CCSPlayerController](/cs2/dumped_data/schema/server/CCSPlayerController)? | 16 (0x10) | - | - | - |
| `m_pPlayer` | [CCSPlayerPawn](/cs2/dumped_data/schema/server/CCSPlayerPawn)? | 24 (0x18) | - | - | - |
| `m_bHasSpawned` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | - |
| `m_id` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_isRunning` | [boolean](/cs2/api_reference/lua/base#boolean) | 192 (0xC0) | - | - | - |
| `m_isCrouching` | [boolean](/cs2/api_reference/lua/base#boolean) | 193 (0xC1) | - | - | - |
| `m_forwardSpeed` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_leftSpeed` | [number](/cs2/api_reference/lua/base#number) | 200 (0xC8) | - | - | - |
| `m_verticalSpeed` | [number](/cs2/api_reference/lua/base#number) | 204 (0xCC) | - | - | - |
| `m_buttonFlags` | [integer](/cs2/api_reference/lua/base#integer) | 208 (0xD0) | - | - | - |
| `m_jumpTimestamp` | [number](/cs2/api_reference/lua/base#number) | 216 (0xD8) | - | - | - |
| `m_viewForward` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 220 (0xDC) | - | - | - |
| `m_postureStackIndex` | [number](/cs2/api_reference/lua/base#number) | 248 (0xF8) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | - | server | class |

