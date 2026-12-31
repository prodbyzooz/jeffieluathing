> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPairedSequenceUpdateNode"
navbar: dynamic
asidebar: hide
---
# CPairedSequenceUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `136 (0x88)`
- Size bytes: `136`
- Parent: `CSequenceUpdateNodeBase`
- Inherited fields: `5`
- Product: Counter-Strike 2

## Inheritance

- [CSequenceUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CSequenceUpdateNodeBase) (class)
- [CLeafUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLeafUpdateNode) (class)
- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sPairedSequenceRole` | [string](/cs2/api_reference/lua/base#string) | 120 (0x78) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Inherited Fields From CLeafUpdateNode

No fields.

## Inherited Fields From CSequenceUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_playbackSpeed` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_bLoop` | [boolean](/cs2/api_reference/lua/base#boolean) | 112 (0x70) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CPairedSequenceUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CPairedSequenceUpdateNode) | class | differs |

