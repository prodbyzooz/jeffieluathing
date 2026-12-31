> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "World_t"
navbar: dynamic
asidebar: hide
---
# World\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `216 (0xD8)`
- Size bytes: `216`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_builderParams` | [WorldBuilderParams\_t](/cs2/dumped_data/schema/worldrenderer/WorldBuilderParams_t) | 0 (0x00) | - | - | - |
| `m_worldNodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[NodeData\_t](/cs2/dumped_data/schema/worldrenderer/NodeData_t)&gt; | 96 (0x60) | - | - | - |
| `m_worldLightingInfo` | [BakedLightingInfo\_t](/cs2/dumped_data/schema/worldrenderer/BakedLightingInfo_t) | 120 (0x78) | - | - | - |
| `m_entityLumps` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 192 (0xC0) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | worldrenderer | [World\_t](/deadlock/dumped_data/schema/worldrenderer/World_t) | class | differs |

