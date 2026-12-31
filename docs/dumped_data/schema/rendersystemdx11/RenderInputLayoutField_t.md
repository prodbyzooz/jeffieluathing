> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RenderInputLayoutField_t"
navbar: dynamic
asidebar: hide
---
# RenderInputLayoutField\_t

Schema class in module `rendersystemdx11`.

## Summary

- Kind: `class`
- Module: `rendersystemdx11`
- Size: `76 (0x4C)`
- Size bytes: `76`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pSemanticName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_nSemanticIndex` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nOffset` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_nSlot` | [number](/cs2/api_reference/lua/base#number) | 42 (0x2A) | - | - | - |
| `m_nSlotType` | [RenderSlotType\_t](/cs2/dumped_data/schema/rendersystemdx11/RenderSlotType_t) | 43 (0x2B) | - | - | - |
| `m_szShaderSemantic` | [string](/cs2/api_reference/lua/base#string) | 44 (0x2C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ModelMeshBufferData\_t](/cs2/dumped_data/schema/modellib/ModelMeshBufferData_t) | `m_inputLayoutFields` | modellib | - |
| [WorldNodeOnDiskBufferData\_t](/cs2/dumped_data/schema/worldrenderer/WorldNodeOnDiskBufferData_t) | `m_inputLayoutFields` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | rendersystemdx11 | [RenderInputLayoutField\_t](/deadlock/dumped_data/schema/rendersystemdx11/RenderInputLayoutField_t) | class | differs |

