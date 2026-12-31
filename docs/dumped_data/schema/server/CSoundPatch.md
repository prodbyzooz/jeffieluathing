> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSoundPatch"
navbar: dynamic
asidebar: hide
---
# CSoundPatch

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `176 (0xB0)`
- Size bytes: `176`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pitch` | [CSoundEnvelope](/cs2/dumped_data/schema/server/CSoundEnvelope) | 8 (0x08) | - | - | - |
| `m_volume` | [CSoundEnvelope](/cs2/dumped_data/schema/server/CSoundEnvelope) | 24 (0x18) | - | - | - |
| `m_shutdownTime` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_flLastTime` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_iszSoundScriptName` | [string](/cs2/api_reference/lua/base#string) | 72 (0x48) | - | - | - |
| `m_hEnt` | [value.View](/cs2/api_reference/engine/value#valueview) | 80 (0x50) | - | - | - |
| `m_soundEntityIndex` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 84 (0x54) | - | - | `MNotSaved` |
| `m_soundOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 88 (0x58) | - | - | `MNotSaved` |
| `m_isPlaying` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `m_Filter` | [CCopyRecipientFilter](/cs2/dumped_data/schema/server/CCopyRecipientFilter) | 104 (0x68) | - | - | - |
| `m_flCloseCaptionDuration` | [number](/cs2/api_reference/lua/base#number) | 160 (0xA0) | - | - | - |
| `m_bUpdatedSoundOrigin` | [boolean](/cs2/api_reference/lua/base#boolean) | 164 (0xA4) | - | - | `MNotSaved` |
| `m_iszClassName` | [string](/cs2/api_reference/lua/base#string) | 168 (0xA8) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_PointCommentaryNode](/cs2/dumped_data/schema/client/C_PointCommentaryNode) | `m_sndCommentary` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CSoundPatch](/deadlock/dumped_data/schema/server/CSoundPatch) | class | differs |

