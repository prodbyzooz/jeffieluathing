> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFlexOp"
navbar: dynamic
asidebar: hide
---
# CFlexOp

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_OpCode` | [FlexOpCode\_t](/cs2/dumped_data/schema/modellib/FlexOpCode_t) | 0 (0x00) | - | - | - |
| `m_Data` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFlexRule](/cs2/dumped_data/schema/modellib/CFlexRule) | `m_FlexOps` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CFlexOp](/deadlock/dumped_data/schema/modellib/CFlexOp) | class | differs |

