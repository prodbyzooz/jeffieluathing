> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBlend2DUpdateNode"
navbar: dynamic
asidebar: hide
---
# CBlend2DUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `248 (0xF8)`
- Size bytes: `248`
- Parent: `CAnimUpdateNodeBase`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_items` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[BlendItem\_t](/cs2/dumped_data/schema/animgraphlib/BlendItem_t)&gt; | 96 (0x60) | - | - | - |
| `m_tags` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[TagSpan\_t](/cs2/dumped_data/schema/animgraphlib/TagSpan_t)&gt; | 120 (0x78) | - | - | - |
| `m_paramSpans` | [CParamSpanUpdater](/cs2/dumped_data/schema/animgraphlib/CParamSpanUpdater) | 144 (0x90) | - | - | - |
| `m_nodeItemIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 168 (0xA8) | - | - | - |
| `m_damping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 192 (0xC0) | - | - | - |
| `m_blendSourceX` | [AnimValueSource](/cs2/dumped_data/schema/animgraphlib/AnimValueSource) | 216 (0xD8) | - | - | - |
| `m_paramX` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 220 (0xDC) | - | - | - |
| `m_blendSourceY` | [AnimValueSource](/cs2/dumped_data/schema/animgraphlib/AnimValueSource) | 224 (0xE0) | - | - | - |
| `m_paramY` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 228 (0xE4) | - | - | - |
| `m_eBlendMode` | [Blend2DMode](/cs2/dumped_data/schema/animgraphlib/Blend2DMode) | 232 (0xE8) | - | - | - |
| `m_playbackSpeed` | [number](/cs2/api_reference/lua/base#number) | 236 (0xEC) | - | - | - |
| `m_bLoop` | [boolean](/cs2/api_reference/lua/base#boolean) | 240 (0xF0) | - | - | - |
| `m_bLockBlendOnReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 241 (0xF1) | - | - | - |
| `m_bLockWhenWaning` | [boolean](/cs2/api_reference/lua/base#boolean) | 242 (0xF2) | - | - | - |
| `m_bAnimEventsAndTagsOnMostWeightedOnly` | [boolean](/cs2/api_reference/lua/base#boolean) | 243 (0xF3) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CBlend2DUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CBlend2DUpdateNode) | class | differs |

