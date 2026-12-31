> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGameChoreoServices"
navbar: dynamic
asidebar: hide
---
# CGameChoreoServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `IChoreoServices`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [IChoreoServices](/cs2/dumped_data/schema/server/IChoreoServices) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hOwner` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `m_hScriptedSequence` | [value.View](/cs2/api_reference/engine/value#valueview) | 12 (0x0C) | - | - | - |
| `m_scriptState` | [IChoreoServices.ScriptState\_t](/cs2/dumped_data/schema/server/IChoreoServices::ScriptState_t) | 16 (0x10) | - | - | - |
| `m_choreoState` | [IChoreoServices.ChoreoState\_t](/cs2/dumped_data/schema/server/IChoreoServices::ChoreoState_t) | 20 (0x14) | - | - | - |
| `m_flTimeStartedState` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Inherited Fields From IChoreoServices

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CGameChoreoServices](/deadlock/dumped_data/schema/server/CGameChoreoServices) | class | differs |

