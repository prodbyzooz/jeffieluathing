> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_SingleplayRules"
navbar: dynamic
asidebar: hide
---
# C\_SingleplayRules

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `C_GameRules`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [C\_GameRules](/cs2/dumped_data/schema/client/C_GameRules) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From C\_GameRules

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_nTotalPausedTicks` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_nPauseStartTick` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_bGamePaused` | [boolean](/cs2/api_reference/lua/base#boolean) | 56 (0x38) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CSingleplayRules](/cs2/dumped_data/schema/server/CSingleplayRules) | class | - |
| Deadlock | client | [C\_SingleplayRules](/deadlock/dumped_data/schema/client/C_SingleplayRules) | class | identical |

