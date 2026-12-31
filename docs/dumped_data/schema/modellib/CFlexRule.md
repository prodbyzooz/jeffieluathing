> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFlexRule"
navbar: dynamic
asidebar: hide
---
# CFlexRule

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
| `m_nFlex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_FlexOps` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CFlexOp](/cs2/dumped_data/schema/modellib/CFlexOp)&gt; | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMorphSetData](/cs2/dumped_data/schema/modellib/CMorphSetData) | `m_FlexRules` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CFlexRule](/deadlock/dumped_data/schema/modellib/CFlexRule) | class | differs |

