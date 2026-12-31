> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSceneEventInfo"
navbar: dynamic
asidebar: hide
---
# CSceneEventInfo

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_iLayer` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_iPriority` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_hSequence` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flWeight` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flLastAccumulatedTime` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flLastJumpFromTime` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flLastJumpToTime` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flLastCycle` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_hAnimClip` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |
| `m_sAnimClipSlot` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |
| `m_sAnimClipSlotWeight` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |
| `m_bHasArrived` | [boolean](/cs2/api_reference/lua/base#boolean) | 56 (0x38) | - | - | - |
| `m_nType` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_flNext` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_bIsGesture` | [boolean](/cs2/api_reference/lua/base#boolean) | 68 (0x44) | - | - | - |
| `m_bShouldRemove` | [boolean](/cs2/api_reference/lua/base#boolean) | 69 (0x45) | - | - | - |
| `m_hTarget` | [value.View](/cs2/api_reference/engine/value#valueview) | 108 (0x6C) | - | - | - |
| `m_nSceneEventId` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_bClientSide` | [boolean](/cs2/api_reference/lua/base#boolean) | 116 (0x74) | - | - | - |
| `m_bStarted` | [boolean](/cs2/api_reference/lua/base#boolean) | 117 (0x75) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CSceneEventInfo](/deadlock/dumped_data/schema/server/CSceneEventInfo) | class | differs |

