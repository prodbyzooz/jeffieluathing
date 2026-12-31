> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBoneMaskUpdateNode"
navbar: dynamic
asidebar: hide
---
# CBoneMaskUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `176 (0xB0)`
- Size bytes: `176`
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
| `m_nWeightListIndex` | [number](/cs2/api_reference/lua/base#number) | 148 (0x94) | - | - | - |
| `m_flRootMotionBlend` | [number](/cs2/api_reference/lua/base#number) | 152 (0x98) | - | - | - |
| `m_blendSpace` | [BoneMaskBlendSpace](/cs2/dumped_data/schema/animgraphlib/BoneMaskBlendSpace) | 156 (0x9C) | - | - | - |
| `m_footMotionTiming` | [BinaryNodeChildOption](/cs2/dumped_data/schema/animgraphlib/BinaryNodeChildOption) | 160 (0xA0) | - | - | - |
| `m_bUseBlendScale` | [boolean](/cs2/api_reference/lua/base#boolean) | 164 (0xA4) | - | - | - |
| `m_blendValueSource` | [AnimValueSource](/cs2/dumped_data/schema/animgraphlib/AnimValueSource) | 168 (0xA8) | - | - | - |
| `m_hBlendParameter` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 172 (0xAC) | - | - | - |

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
| Deadlock | animgraphlib | [CBoneMaskUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CBoneMaskUpdateNode) | class | differs |

