> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "WorldBuilderParams_t"
navbar: dynamic
asidebar: hide
---
# WorldBuilderParams\_t

Schema class in module `worldrenderer`.

## Summary

- Kind: `class`
- Module: `worldrenderer`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flMinDrawVolumeSize` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_bBuildBakedLighting` | [boolean](/cs2/api_reference/lua/base#boolean) | 4 (0x04) | - | - | - |
| `m_bAggregateInstanceStreams` | [boolean](/cs2/api_reference/lua/base#boolean) | 5 (0x05) | - | - | - |
| `m_bakedLightingInfo` | [BakedLightingInfo\_t](/cs2/dumped_data/schema/worldrenderer/BakedLightingInfo_t) | 8 (0x08) | - | - | - |
| `m_nCompileTimestamp` | [integer](/cs2/api_reference/lua/base#integer) | 80 (0x50) | - | - | - |
| `m_nCompileFingerprint` | [integer](/cs2/api_reference/lua/base#integer) | 88 (0x58) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [World\_t](/cs2/dumped_data/schema/worldrenderer/World_t) | `m_builderParams` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | worldrenderer | [WorldBuilderParams\_t](/deadlock/dumped_data/schema/worldrenderer/WorldBuilderParams_t) | class | differs |

