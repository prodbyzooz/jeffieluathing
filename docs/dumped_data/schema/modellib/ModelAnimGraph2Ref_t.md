> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ModelAnimGraph2Ref_t"
navbar: dynamic
asidebar: hide
---
# ModelAnimGraph2Ref\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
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
| `m_sIdentifier` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_hGraph` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PermModelData\_t](/cs2/dumped_data/schema/modellib/PermModelData_t) | `m_animGraph2Refs` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [ModelAnimGraph2Ref\_t](/deadlock/dumped_data/schema/modellib/ModelAnimGraph2Ref_t) | class | differs |

