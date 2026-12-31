> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CompositeMaterial_t"
navbar: dynamic
asidebar: hide
---
# CompositeMaterial\_t

Schema class in module `compositematerialslib`.

## Summary

- Kind: `class`
- Module: `compositematerialslib`
- Size: `160 (0xA0)`
- Size bytes: `160`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyElementNameFn`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_TargetKVs` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | `MPropertyGroupName`: "Target Material"<br />`MPropertyAttributeEditor`: "CompositeMaterialKVInspector" |
| `m_PreGenerationKVs` | [value.View](/cs2/api_reference/engine/value#valueview) | 24 (0x18) | - | - | `MPropertyGroupName`: "Pre-Generated Output Material"<br />`MPropertyAttributeEditor`: "CompositeMaterialKVInspector" |
| `m_FinalKVs` | [value.View](/cs2/api_reference/engine/value#valueview) | 88 (0x58) | - | - | `MPropertyGroupName`: "Generated Composite Material"<br />`MPropertyAttributeEditor`: "CompositeMaterialKVInspector" |
| `m_vecGeneratedTextures` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[GeneratedTextureHandle\_t](/cs2/dumped_data/schema/compositematerialslib/GeneratedTextureHandle_t)&gt; | 128 (0x80) | - | - | `MPropertyFriendlyName`: "Generated Textures" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CompositeMaterialEditorPoint\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialEditorPoint_t) | `m_vecCompositeMaterials` | compositematerialslib | - |

