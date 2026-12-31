> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMorphSetData"
navbar: dynamic
asidebar: hide
---
# CMorphSetData

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `152 (0x98)`
- Size bytes: `152`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nWidth` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nHeight` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_bundleTypes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MorphBundleType\_t](/cs2/dumped_data/schema/modellib/MorphBundleType_t)&gt; | 24 (0x18) | - | - | - |
| `m_morphDatas` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CMorphData](/cs2/dumped_data/schema/modellib/CMorphData)&gt; | 48 (0x30) | - | - | - |
| `m_pTextureAtlas` | [value.View](/cs2/api_reference/engine/value#valueview) | 72 (0x48) | - | - | - |
| `m_FlexDesc` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CFlexDesc](/cs2/dumped_data/schema/modellib/CFlexDesc)&gt; | 80 (0x50) | - | - | - |
| `m_FlexControllers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CFlexController](/cs2/dumped_data/schema/modellib/CFlexController)&gt; | 104 (0x68) | - | - | - |
| `m_FlexRules` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CFlexRule](/cs2/dumped_data/schema/modellib/CFlexRule)&gt; | 128 (0x80) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CMorphSetData](/deadlock/dumped_data/schema/modellib/CMorphSetData) | class | differs |

