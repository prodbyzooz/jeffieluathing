> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAddUpdateNode"
navbar: dynamic
asidebar: hide
---
# CAddUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `160 (0xA0)`
- Size bytes: `160`
- Parent: `CBinaryUpdateNode`
- Inherited fields: `9`
- Product: Counter-Strike 2

## Inheritance

- [CBinaryUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBinaryUpdateNode) (class)
- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_footMotionTiming` | [BinaryNodeChildOption](/cs2/dumped_data/schema/animgraphlib/BinaryNodeChildOption) | 148 (0x94) | - | - | - |
| `m_bApplyToFootMotion` | [boolean](/cs2/api_reference/lua/base#boolean) | 152 (0x98) | - | - | - |
| `m_bApplyChannelsSeparately` | [boolean](/cs2/api_reference/lua/base#boolean) | 153 (0x99) | - | - | - |
| `m_bUseModelSpace` | [boolean](/cs2/api_reference/lua/base#boolean) | 154 (0x9A) | - | - | - |
| `m_bApplyScale` | [boolean](/cs2/api_reference/lua/base#boolean) | 155 (0x9B) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Inherited Fields From CBinaryUpdateNode

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pChild1` | [CAnimUpdateNodeRef](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeRef) | 96 (0x60) | - | - | - |
| `m_pChild2` | [CAnimUpdateNodeRef](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeRef) | 112 (0x70) | - | - | - |
| `m_timingBehavior` | [BinaryNodeTiming](/cs2/dumped_data/schema/animgraphlib/BinaryNodeTiming) | 128 (0x80) | - | - | - |
| `m_flTimingBlend` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_bResetChild1` | [boolean](/cs2/api_reference/lua/base#boolean) | 136 (0x88) | - | - | - |
| `m_bResetChild2` | [boolean](/cs2/api_reference/lua/base#boolean) | 137 (0x89) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAddUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CAddUpdateNode) | class | differs |

