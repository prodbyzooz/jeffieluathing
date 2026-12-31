> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCommentarySystem"
navbar: dynamic
asidebar: hide
---
# CCommentarySystem

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bCommentaryEnabledMidGame` | [boolean](/cs2/api_reference/lua/base#boolean) | 18 (0x12) | - | - | - |
| `m_flNextTeleportTime` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_iTeleportStage` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_bCheatState` | [boolean](/cs2/api_reference/lua/base#boolean) | 28 (0x1C) | - | - | - |
| `m_bIsFirstSpawnGroupToLoad` | [boolean](/cs2/api_reference/lua/base#boolean) | 29 (0x1D) | - | - | - |
| `m_ModifiedConvars` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[modifiedconvars\_t](/cs2/dumped_data/schema/server/modifiedconvars_t)&gt; | 32 (0x20) | - | - | - |
| `m_hCurrentNode` | [value.View](/cs2/api_reference/engine/value#valueview) | 56 (0x38) | - | - | - |
| `m_hActiveCommentaryNode` | [value.View](/cs2/api_reference/engine/value#valueview) | 60 (0x3C) | - | - | - |
| `m_hLastCommentaryNode` | [value.View](/cs2/api_reference/engine/value#valueview) | 64 (0x40) | - | - | - |
| `m_vecNodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 72 (0x48) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CCommentarySystem](/deadlock/dumped_data/schema/server/CCommentarySystem) | class | differs |

