> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PlayerConnectedState"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PlayerConnectedState

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Connected` | `0` | `0x00` | - |
| `Connecting` | `1` | `0x01` | - |
| `Reconnecting` | `2` | `0x02` | - |
| `Disconnecting` | `3` | `0x03` | - |
| `Disconnected` | `4` | `0x04` | - |
| `Reserved` | `5` | `0x05` | - |
| `NeverConnected` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBasePlayerController](/cs2/dumped_data/schema/client/CBasePlayerController) | `m_iConnected` | client | - |
| [CBasePlayerController](/cs2/dumped_data/schema/client/CBasePlayerController) | `m_iMostConnected` | client | - |
| [CBasePlayerController](/cs2/dumped_data/schema/server/CBasePlayerController) | `m_iConnected` | server | - |
| [CBasePlayerController](/cs2/dumped_data/schema/server/CBasePlayerController) | `m_iMostConnected` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PlayerConnectedState](/deadlock/dumped_data/schema/server/PlayerConnectedState) | enum | identical |

