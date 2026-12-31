> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CJumpHelperUpdateNode"
navbar: dynamic
asidebar: hide
---
# CJumpHelperUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `216 (0xD8)`
- Size bytes: `216`
- Parent: `CSequenceUpdateNode`
- Inherited fields: `9`
- Product: Counter-Strike 2

## Inheritance

- [CSequenceUpdateNode](/cs2/dumped_data/schema/animgraphlib/CSequenceUpdateNode) (class)
- [CSequenceUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CSequenceUpdateNodeBase) (class)
- [CLeafUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLeafUpdateNode) (class)
- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hTargetParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 176 (0xB0) | - | - | - |
| `m_flOriginalJumpMovement` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 180 (0xB4) | - | - | - |
| `m_flOriginalJumpDuration` | [number](/cs2/api_reference/lua/base#number) | 192 (0xC0) | - | - | - |
| `m_flJumpStartCycle` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_flJumpEndCycle` | [number](/cs2/api_reference/lua/base#number) | 200 (0xC8) | - | - | - |
| `m_eCorrectionMethod` | [JumpCorrectionMethod](/cs2/dumped_data/schema/animgraphlib/JumpCorrectionMethod) | 204 (0xCC) | - | - | - |
| `m_bTranslationAxis` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[boolean](/cs2/api_reference/lua/base#boolean), 3&gt; | 208 (0xD0) | - | - | - |
| `m_bScaleSpeed` | [boolean](/cs2/api_reference/lua/base#boolean) | 211 (0xD3) | - | - | - |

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

## Inherited Fields From CSequenceUpdateNode

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hSequence` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_duration` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_paramSpans` | [CParamSpanUpdater](/cs2/dumped_data/schema/animgraphlib/CParamSpanUpdater) | 128 (0x80) | - | - | - |
| `m_tags` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[TagSpan\_t](/cs2/dumped_data/schema/animgraphlib/TagSpan_t)&gt; | 152 (0x98) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CJumpHelperUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CJumpHelperUpdateNode) | class | differs |

