> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CHitBoxSet"
navbar: dynamic
asidebar: hide
---
# CHitBoxSet

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_nNameHash` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_HitBoxes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CHitBox](/cs2/dumped_data/schema/modellib/CHitBox)&gt; | 16 (0x10) | - | - | - |
| `m_SourceFilename` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CHitBoxSetList](/cs2/dumped_data/schema/modellib/CHitBoxSetList) | `m_HitBoxSets` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CHitBoxSet](/deadlock/dumped_data/schema/modellib/CHitBoxSet) | class | differs |

