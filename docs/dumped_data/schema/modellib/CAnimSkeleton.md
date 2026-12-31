> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimSkeleton"
navbar: dynamic
asidebar: hide
---
# CAnimSkeleton

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `208 (0xD0)`
- Size bytes: `208`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_localSpaceTransforms` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 16 (0x10) | - | - | - |
| `m_modelSpaceTransforms` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 40 (0x28) | - | - | - |
| `m_boneNames` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 64 (0x40) | - | - | - |
| `m_children` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&gt; | 88 (0x58) | - | - | - |
| `m_parents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 112 (0x70) | - | - | - |
| `m_feet` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimFoot](/cs2/dumped_data/schema/modellib/CAnimFoot)&gt; | 136 (0x88) | - | - | - |
| `m_morphNames` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 160 (0xA0) | - | - | - |
| `m_lodBoneCounts` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 184 (0xB8) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CAnimSkeleton](/deadlock/dumped_data/schema/modellib/CAnimSkeleton) | class | differs |

