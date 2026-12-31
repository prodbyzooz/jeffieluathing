> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CHintMessageQueue"
navbar: dynamic
asidebar: hide
---
# CHintMessageQueue

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_tmMessageEnd` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_messages` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CHintMessage](/cs2/dumped_data/schema/server/CHintMessage)&gt; | 8 (0x08) | - | - | - |
| `m_pPlayerController` | [CBasePlayerController](/cs2/dumped_data/schema/server/CBasePlayerController)? | 32 (0x20) | - | - | - |

