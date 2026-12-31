> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CModelConfigElement_AttachedModel"
navbar: dynamic
asidebar: hide
---
# CModelConfigElement\_AttachedModel

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `240 (0xF0)`
- Size bytes: `240`
- Parent: `CModelConfigElement`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CModelConfigElement](/cs2/dumped_data/schema/modellib/CModelConfigElement) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_InstanceName` | [string](/cs2/api_reference/lua/base#string) | 72 (0x48) | - | - | - |
| `m_EntityClass` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |
| `m_hModel` | [value.View](/cs2/api_reference/engine/value#valueview) | 88 (0x58) | - | - | - |
| `m_vOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 96 (0x60) | - | - | - |
| `m_aAngOffset` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 108 (0x6C) | - | - | - |
| `m_AttachmentName` | [string](/cs2/api_reference/lua/base#string) | 120 (0x78) | - | - | - |
| `m_LocalAttachmentOffsetName` | [string](/cs2/api_reference/lua/base#string) | 128 (0x80) | - | - | - |
| `m_AttachmentType` | [ModelConfigAttachmentType\_t](/cs2/dumped_data/schema/modellib/ModelConfigAttachmentType_t) | 136 (0x88) | - | - | - |
| `m_bBoneMergeFlex` | [boolean](/cs2/api_reference/lua/base#boolean) | 140 (0x8C) | - | - | - |
| `m_bUserSpecifiedColor` | [boolean](/cs2/api_reference/lua/base#boolean) | 141 (0x8D) | - | - | - |
| `m_bUserSpecifiedMaterialGroup` | [boolean](/cs2/api_reference/lua/base#boolean) | 142 (0x8E) | - | - | - |
| `m_BodygroupOnOtherModels` | [string](/cs2/api_reference/lua/base#string) | 144 (0x90) | - | - | - |
| `m_MaterialGroupOnOtherModels` | [string](/cs2/api_reference/lua/base#string) | 152 (0x98) | - | - | - |
| `m_bCollideWithHierarchy` | [boolean](/cs2/api_reference/lua/base#boolean) | 160 (0xA0) | - | - | - |
| `m_bCollideOutsideHierarchy` | [boolean](/cs2/api_reference/lua/base#boolean) | 161 (0xA1) | - | - | - |

## Inherited Fields From CModelConfigElement

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ElementName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_NestedElements` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CModelConfigElement](/cs2/dumped_data/schema/modellib/CModelConfigElement)&gt; | 16 (0x10) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CModelConfigElement\_AttachedModel](/deadlock/dumped_data/schema/modellib/CModelConfigElement_AttachedModel) | class | differs |

