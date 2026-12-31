> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerLegacyJump"
navbar: dynamic
asidebar: hide
---
# CCSPlayerLegacyJump

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bOldJumpPressed` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_flJumpPressedTime` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayer\_MovementServices](/cs2/dumped_data/schema/server/CCSPlayer_MovementServices) | `m_LegacyJump` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayerLegacyJump](/cs2/dumped_data/schema/client/CCSPlayerLegacyJump) | class | - |

