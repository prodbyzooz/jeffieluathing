> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRagdollComponentUpdater"
navbar: dynamic
asidebar: hide
---
# CRagdollComponentUpdater

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `216 (0xD8)`
- Size bytes: `216`
- Parent: `CAnimComponentUpdater`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CAnimComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CAnimComponentUpdater) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ragdollNodePaths` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath)&gt; | 48 (0x30) | - | - | - |
| `m_followAttachmentNodePaths` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath)&gt; | 72 (0x48) | - | - | - |
| `m_boneIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 96 (0x60) | - | - | - |
| `m_boneNames` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 120 (0x78) | - | - | - |
| `m_weightLists` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[WeightList](/cs2/dumped_data/schema/animgraphlib/WeightList)&gt; | 144 (0x90) | - | - | - |
| `m_boneToWeightIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 168 (0xA8) | - | - | - |
| `m_flSpringFrequencyMin` | [number](/cs2/api_reference/lua/base#number) | 192 (0xC0) | - | - | - |
| `m_flSpringFrequencyMax` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_flMaxStretch` | [number](/cs2/api_reference/lua/base#number) | 200 (0xC8) | - | - | - |
| `m_bSolidCollisionAtZeroWeight` | [boolean](/cs2/api_reference/lua/base#boolean) | 204 (0xCC) | - | - | - |

## Inherited Fields From CAnimComponentUpdater

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_id` | [AnimComponentID](/cs2/dumped_data/schema/modellib/AnimComponentID) | 32 (0x20) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 36 (0x24) | - | - | - |
| `m_bStartEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CRagdollComponentUpdater](/deadlock/dumped_data/schema/animgraphlib/CRagdollComponentUpdater) | class | differs |

