> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SequenceHistory_t"
navbar: dynamic
asidebar: hide
---
# SequenceHistory\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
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
| `m_hSequence` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flSeqStartTime` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flSeqFixedCycle` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nSeqLoopMode` | [AnimLoopMode\_t](/cs2/dumped_data/schema/server/AnimLoopMode_t) | 12 (0x0C) | - | - | - |
| `m_flPlaybackRate` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flCyclesPerSecond` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [SequenceHistory\_t](/cs2/dumped_data/schema/server/SequenceHistory_t) | class | - |
| Deadlock | client | [SequenceHistory\_t](/deadlock/dumped_data/schema/client/SequenceHistory_t) | class | differs |

