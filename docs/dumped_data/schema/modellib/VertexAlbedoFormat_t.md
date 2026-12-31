> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VertexAlbedoFormat_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VertexAlbedoFormat\_t

Schema enum in module `modellib`.

## Summary

- Kind: `enum`
- Module: `modellib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `VERTEX_ALBEDO_NONE` | `0` | `0x00` | - |
| `VERTEX_ALBEDO_8888` | `1` | `0x01` | - |
| `VERTEX_ALBEDO_565` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSceneObjectData.RTProxyDrawDescriptor\_t](/cs2/dumped_data/schema/modellib/CSceneObjectData::RTProxyDrawDescriptor_t) | `m_nVertexAlbedoFormat` | modellib | - |
| [CSceneObjectData.RTProxyDrawDescriptor\_t](/cs2/dumped_data/schema/modellib/CSceneObjectData::RTProxyDrawDescriptor_t) | `m_nVertexEmissiveFormat` | modellib | - |
| [RTProxyBLAS\_t](/cs2/dumped_data/schema/worldrenderer/RTProxyBLAS_t) | `m_albedoFormat` | worldrenderer | - |
| [RTProxyInstanceInfo\_t](/cs2/dumped_data/schema/worldrenderer/RTProxyInstanceInfo_t) | `m_albedoFormat` | worldrenderer | - |
| [RTProxyInstanceInfo\_t](/cs2/dumped_data/schema/worldrenderer/RTProxyInstanceInfo_t) | `m_emissiveFormat` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [VertexAlbedoFormat\_t](/deadlock/dumped_data/schema/modellib/VertexAlbedoFormat_t) | enum | identical |

