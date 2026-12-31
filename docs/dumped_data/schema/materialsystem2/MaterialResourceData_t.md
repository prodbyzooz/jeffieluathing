> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MaterialResourceData_t"
navbar: dynamic
asidebar: hide
---
# MaterialResourceData\_t

Schema class in module `materialsystem2`.

## Summary

- Kind: `class`
- Module: `materialsystem2`
- Size: `304 (0x0130)`
- Size bytes: `304`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_materialName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_shaderName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_intParams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialParamInt\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParamInt_t)&gt; | 16 (0x10) | - | - | - |
| `m_floatParams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialParamFloat\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParamFloat_t)&gt; | 40 (0x28) | - | - | - |
| `m_vectorParams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialParamVector\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParamVector_t)&gt; | 64 (0x40) | - | - | - |
| `m_textureParams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialParamTexture\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParamTexture_t)&gt; | 88 (0x58) | - | - | - |
| `m_dynamicParams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialParamBuffer\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParamBuffer_t)&gt; | 112 (0x70) | - | - | - |
| `m_dynamicTextureParams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialParamBuffer\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParamBuffer_t)&gt; | 136 (0x88) | - | - | - |
| `m_intAttributes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialParamInt\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParamInt_t)&gt; | 160 (0xA0) | - | - | - |
| `m_floatAttributes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialParamFloat\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParamFloat_t)&gt; | 184 (0xB8) | - | - | - |
| `m_vectorAttributes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialParamVector\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParamVector_t)&gt; | 208 (0xD0) | - | - | - |
| `m_textureAttributes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialParamTexture\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParamTexture_t)&gt; | 232 (0xE8) | - | - | - |
| `m_stringAttributes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MaterialParamString\_t](/cs2/dumped_data/schema/materialsystem2/MaterialParamString_t)&gt; | 256 (0x0100) | - | - | - |
| `m_renderAttributesUsed` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 280 (0x0118) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | materialsystem2 | [MaterialResourceData\_t](/deadlock/dumped_data/schema/materialsystem2/MaterialResourceData_t) | class | differs |

