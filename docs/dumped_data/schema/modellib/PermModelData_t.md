> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PermModelData_t"
navbar: dynamic
asidebar: hide
---
# PermModelData\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `760 (0x02F8)`
- Size bytes: `760`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_modelInfo` | [PermModelInfo\_t](/cs2/dumped_data/schema/modellib/PermModelInfo_t) | 8 (0x08) | - | - | - |
| `m_ExtParts` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[PermModelExtPart\_t](/cs2/dumped_data/schema/modellib/PermModelExtPart_t)&gt; | 96 (0x60) | - | - | - |
| `m_refMeshes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 120 (0x78) | - | - | - |
| `m_refMeshGroupMasks` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[integer](/cs2/api_reference/lua/base#integer)&gt; | 144 (0x90) | - | - | - |
| `m_refPhysGroupMasks` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[integer](/cs2/api_reference/lua/base#integer)&gt; | 168 (0xA8) | - | - | - |
| `m_refLODGroupMasks` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 192 (0xC0) | - | - | - |
| `m_lodGroupSwitchDistances` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 216 (0xD8) | - | - | - |
| `m_refPhysicsData` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 240 (0xF0) | - | - | - |
| `m_refPhysicsHitboxData` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 264 (0x0108) | - | - | - |
| `m_refAnimGroups` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 288 (0x0120) | - | - | - |
| `m_refSequenceGroups` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 312 (0x0138) | - | - | - |
| `m_meshGroups` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 336 (0x0150) | - | - | - |
| `m_materialGroups` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialGroup\_t](/cs2/dumped_data/schema/modellib/MaterialGroup_t)&gt; | 360 (0x0168) | - | - | - |
| `m_nDefaultMeshGroupMask` | [integer](/cs2/api_reference/lua/base#integer) | 384 (0x0180) | - | - | - |
| `m_modelSkeleton` | [ModelSkeletonData\_t](/cs2/dumped_data/schema/modellib/ModelSkeletonData_t) | 392 (0x0188) | - | - | - |
| `m_remappingTable` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 560 (0x0230) | - | - | - |
| `m_remappingTableStarts` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 584 (0x0248) | - | - | - |
| `m_boneFlexDrivers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ModelBoneFlexDriver\_t](/cs2/dumped_data/schema/modellib/ModelBoneFlexDriver_t)&gt; | 608 (0x0260) | - | - | - |
| `m_pModelConfigList` | [CModelConfigList](/cs2/dumped_data/schema/modellib/CModelConfigList)? | 632 (0x0278) | - | - | - |
| `m_BodyGroupsHiddenInTools` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 640 (0x0280) | - | - | - |
| `m_refAnimIncludeModels` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 664 (0x0298) | - | - | - |
| `m_AnimatedMaterialAttributes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[PermModelDataAnimatedMaterialAttribute\_t](/cs2/dumped_data/schema/modellib/PermModelDataAnimatedMaterialAttribute_t)&gt; | 688 (0x02B0) | - | - | - |
| `m_animGraph2Refs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ModelAnimGraph2Ref\_t](/cs2/dumped_data/schema/modellib/ModelAnimGraph2Ref_t)&gt; | 712 (0x02C8) | - | - | - |
| `m_vecNmSkeletonRefs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 736 (0x02E0) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [PermModelData\_t](/deadlock/dumped_data/schema/modellib/PermModelData_t) | class | differs |

