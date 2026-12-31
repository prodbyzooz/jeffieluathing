> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PhysSoftbodyDesc_t"
navbar: dynamic
asidebar: hide
---
# PhysSoftbodyDesc\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ParticleBoneHash` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 0 (0x00) | - | - | - |
| `m_Particles` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnSoftbodyParticle\_t](/cs2/dumped_data/schema/physicslib/RnSoftbodyParticle_t)&gt; | 24 (0x18) | - | - | - |
| `m_Springs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnSoftbodySpring\_t](/cs2/dumped_data/schema/physicslib/RnSoftbodySpring_t)&gt; | 48 (0x30) | - | - | - |
| `m_Capsules` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RnSoftbodyCapsule\_t](/cs2/dumped_data/schema/physicslib/RnSoftbodyCapsule_t)&gt; | 72 (0x48) | - | - | - |
| `m_InitPose` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 96 (0x60) | - | - | - |
| `m_ParticleBoneName` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 120 (0x78) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [PhysSoftbodyDesc\_t](/deadlock/dumped_data/schema/modellib/PhysSoftbodyDesc_t) | class | differs |

