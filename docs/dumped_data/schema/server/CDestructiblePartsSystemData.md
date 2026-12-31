> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDestructiblePartsSystemData"
navbar: dynamic
asidebar: hide
---
# CDestructiblePartsSystemData

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MModelGameData`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_PartsDataByHitGroup` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | `MPropertyDescription`: "Destructible Parts" |
| `m_nMinMaxNumberHitGroupsToDestroyWhenGibbing` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 40 (0x28) | - | - | `MPropertyDescription`: "Min/Max number parts to destroy when gibbing" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CDestructiblePartsSystemData](/deadlock/dumped_data/schema/server/CDestructiblePartsSystemData) | class | differs |

