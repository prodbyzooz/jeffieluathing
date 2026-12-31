> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CTurnHelperUpdateNode"
navbar: dynamic
asidebar: hide
---
# CTurnHelperUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `CUnaryUpdateNode`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CUnaryUpdateNode](/cs2/dumped_data/schema/animgraphlib/CUnaryUpdateNode) (class)
- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_facingTarget` | [AnimValueSource](/cs2/dumped_data/schema/animgraphlib/AnimValueSource) | 116 (0x74) | - | - | - |
| `m_turnStartTimeOffset` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_turnDuration` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_bMatchChildDuration` | [boolean](/cs2/api_reference/lua/base#boolean) | 128 (0x80) | - | - | - |
| `m_manualTurnOffset` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_bUseManualTurnOffset` | [boolean](/cs2/api_reference/lua/base#boolean) | 136 (0x88) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Inherited Fields From CUnaryUpdateNode

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pChildNode` | [CAnimUpdateNodeRef](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeRef) | 96 (0x60) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CTurnHelperUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CTurnHelperUpdateNode) | class | differs |

