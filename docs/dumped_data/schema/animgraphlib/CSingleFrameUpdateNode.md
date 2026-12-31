> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSingleFrameUpdateNode"
navbar: dynamic
asidebar: hide
---
# CSingleFrameUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `CLeafUpdateNode`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CLeafUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLeafUpdateNode) (class)
- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_actions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 88 (0x58) | - | - | - |
| `m_hPoseCacheHandle` | [CPoseHandle](/cs2/dumped_data/schema/animgraphlib/CPoseHandle) | 112 (0x70) | - | - | - |
| `m_hSequence` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_flCycle` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Inherited Fields From CLeafUpdateNode

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CSingleFrameUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CSingleFrameUpdateNode) | class | differs |

