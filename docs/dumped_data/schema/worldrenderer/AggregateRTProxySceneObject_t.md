> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AggregateRTProxySceneObject_t"
navbar: dynamic
asidebar: hide
---
# AggregateRTProxySceneObject\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nLayer` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_BLASes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RTProxyBLAS\_t](/cs2/dumped_data/schema/worldrenderer/RTProxyBLAS_t)&gt; | 8 (0x08) | - | - | - |
| `m_Instances` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RTProxyInstanceInfo\_t](/cs2/dumped_data/schema/worldrenderer/RTProxyInstanceInfo_t)&gt; | 32 (0x20) | - | - | - |
| `m_VBData` | [value.View](/cs2/api_reference/engine/value#valueview) | 56 (0x38) | - | - | - |
| `m_IBData` | [value.View](/cs2/api_reference/engine/value#valueview) | 72 (0x48) | - | - | - |
| `m_InstanceAlbedoData` | [value.View](/cs2/api_reference/engine/value#valueview) | 88 (0x58) | - | - | - |
| `m_InstanceEmissiveData` | [value.View](/cs2/api_reference/engine/value#valueview) | 104 (0x68) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [WorldNode\_t](/cs2/dumped_data/schema/worldrenderer/WorldNode_t) | `m_rtProxies` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [AggregateRTProxySceneObject\_t](/deadlock/dumped_data/schema/scenesystem/AggregateRTProxySceneObject_t) | class | differs |

