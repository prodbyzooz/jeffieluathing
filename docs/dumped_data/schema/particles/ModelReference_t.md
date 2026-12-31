> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ModelReference_t"
navbar: dynamic
asidebar: hide
---
# ModelReference\_t

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_model` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "model" |
| `m_flRelativeProbabilityOfSpawn` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Relative probability" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderAsModels](/cs2/dumped_data/schema/particles/C_OP_RenderAsModels) | `m_ModelList` | particles | - |
| [C\_OP\_RenderModels](/cs2/dumped_data/schema/particles/C_OP_RenderModels) | `m_ModelList` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ModelReference\_t](/deadlock/dumped_data/schema/particles/ModelReference_t) | class | differs |

