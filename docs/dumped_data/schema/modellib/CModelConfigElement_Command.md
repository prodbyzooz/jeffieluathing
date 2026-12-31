> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CModelConfigElement_Command"
navbar: dynamic
asidebar: hide
---
# CModelConfigElement\_Command

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `CModelConfigElement`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CModelConfigElement](/cs2/dumped_data/schema/modellib/CModelConfigElement) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Command` | [string](/cs2/api_reference/lua/base#string) | 72 (0x48) | - | - | - |
| `m_Args` | [value.View](/cs2/api_reference/engine/value#valueview) | 80 (0x50) | - | - | - |

## Inherited Fields From CModelConfigElement

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ElementName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_NestedElements` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CModelConfigElement](/cs2/dumped_data/schema/modellib/CModelConfigElement)&gt; | 16 (0x10) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CModelConfigElement\_Command](/deadlock/dumped_data/schema/modellib/CModelConfigElement_Command) | class | differs |

