> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "WorldNodeOnDiskBufferData_t"
navbar: dynamic
asidebar: hide
---
# WorldNodeOnDiskBufferData\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nElementCount` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nElementSizeInBytes` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_inputLayoutFields` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RenderInputLayoutField\_t](/cs2/dumped_data/schema/rendersystemdx11/RenderInputLayoutField_t)&gt; | 8 (0x08) | - | - | - |
| `m_pData` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [WorldNode\_t](/cs2/dumped_data/schema/worldrenderer/WorldNode_t) | `m_extraVertexStreams` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [WorldNodeOnDiskBufferData\_t](/deadlock/dumped_data/schema/scenesystem/WorldNodeOnDiskBufferData_t) | class | differs |

