> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmSkeleton"
navbar: dynamic
asidebar: hide
---
# CNmSkeleton

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `256 (0x0100)`
- Size bytes: `256`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ID` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_boneIDs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 8 (0x08) | - | - | - |
| `m_parentIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 24 (0x18) | - | - | - |
| `m_parentSpaceReferencePose` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 48 (0x30) | - | - | - |
| `m_modelSpaceReferencePose` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 72 (0x48) | - | - | - |
| `m_numBonesToSampleAtLowLOD` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_bIsPropSkeleton` | [boolean](/cs2/api_reference/lua/base#boolean) | 100 (0x64) | - | - | - |
| `m_maskDefinitions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[NmBoneMaskSetDefinition\_t](/cs2/dumped_data/schema/animlib/NmBoneMaskSetDefinition_t)&gt; | 136 (0x88) | - | - | - |
| `m_secondarySkeletons` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmSkeleton.SecondarySkeleton\_t](/cs2/dumped_data/schema/animlib/CNmSkeleton::SecondarySkeleton_t)&gt; | 168 (0xA8) | - | - | - |
| `m_floatChannelSets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmFloatChannelSet\_t](/cs2/dumped_data/schema/animlib/CNmFloatChannelSet_t)&gt; | 184 (0xB8) | - | - | - |
| `m_contactConfigs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmSkeleton.ContactConfig\_t](/cs2/dumped_data/schema/animlib/CNmSkeleton::ContactConfig_t)&gt; | 200 (0xC8) | - | - | - |
| `m_gameplayRelevantBoneIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 224 (0xE0) | - | - | - |
| `m_nSpecialDependencyHash` | [integer](/cs2/api_reference/lua/base#integer) | 248 (0xF8) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmSkeleton](/deadlock/dumped_data/schema/animlib/CNmSkeleton) | class | differs |

