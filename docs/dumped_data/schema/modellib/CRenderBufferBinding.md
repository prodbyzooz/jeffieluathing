> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRenderBufferBinding"
navbar: dynamic
asidebar: hide
---
# CRenderBufferBinding

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hBuffer` | [integer](/cs2/api_reference/lua/base#integer) | 0 (0x00) | - | - | - |
| `m_nBindOffsetBytes` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMaterialDrawDescriptor](/cs2/dumped_data/schema/modellib/CMaterialDrawDescriptor) | `m_indexBuffer` | modellib | - |
| [CMaterialDrawDescriptor](/cs2/dumped_data/schema/modellib/CMaterialDrawDescriptor) | `m_meshletPackedIVB` | modellib | - |
| [ExtraVertexStreamOverride\_t](/cs2/dumped_data/schema/worldrenderer/ExtraVertexStreamOverride_t) | `m_extraBufferBinding` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CRenderBufferBinding](/deadlock/dumped_data/schema/modellib/CRenderBufferBinding) | class | differs |

