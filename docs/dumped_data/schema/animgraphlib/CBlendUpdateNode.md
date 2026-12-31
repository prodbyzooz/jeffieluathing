> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBlendUpdateNode"
navbar: dynamic
asidebar: hide
---
# CBlendUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `224 (0xE0)`
- Size bytes: `224`
- Parent: `CAnimUpdateNodeBase`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_children` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimUpdateNodeRef](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeRef)&gt; | 96 (0x60) | - | - | - |
| `m_sortedOrder` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 120 (0x78) | - | - | - |
| `m_targetValues` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 144 (0x90) | - | - | - |
| `m_blendValueSource` | [AnimValueSource](/cs2/dumped_data/schema/animgraphlib/AnimValueSource) | 172 (0xAC) | - | - | - |
| `m_eLinearRootMotionBlendMode` | [LinearRootMotionBlendMode\_t](/cs2/dumped_data/schema/animgraphlib/LinearRootMotionBlendMode_t) | 176 (0xB0) | - | - | - |
| `m_paramIndex` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 180 (0xB4) | - | - | - |
| `m_damping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 184 (0xB8) | - | - | - |
| `m_blendKeyType` | [BlendKeyType](/cs2/dumped_data/schema/animgraphlib/BlendKeyType) | 208 (0xD0) | - | - | - |
| `m_bLockBlendOnReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 212 (0xD4) | - | - | - |
| `m_bSyncCycles` | [boolean](/cs2/api_reference/lua/base#boolean) | 213 (0xD5) | - | - | - |
| `m_bLoop` | [boolean](/cs2/api_reference/lua/base#boolean) | 214 (0xD6) | - | - | - |
| `m_bLockWhenWaning` | [boolean](/cs2/api_reference/lua/base#boolean) | 215 (0xD7) | - | - | - |
| `m_bIsAngle` | [boolean](/cs2/api_reference/lua/base#boolean) | 216 (0xD8) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CBlendUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CBlendUpdateNode) | class | differs |

