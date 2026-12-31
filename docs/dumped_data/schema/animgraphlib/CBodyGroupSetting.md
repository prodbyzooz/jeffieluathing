> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBodyGroupSetting"
navbar: dynamic
asidebar: hide
---
# CBodyGroupSetting

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Body Group Setting"
- `MPropertyElementNameFn`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_BodyGroupName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "BodyGroup"<br />`MPropertyAttributeChoiceName`: "BodyGroup"<br />`MPropertyAutoRebuildOnChange` |
| `m_nBodyGroupOption` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "BodyGroup Option"<br />`MPropertyAttributeChoiceName`: "BodyGroupOption" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBodyGroupAnimTag](/cs2/dumped_data/schema/animgraphlib/CBodyGroupAnimTag) | `m_bodyGroupSettings` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CBodyGroupSetting](/deadlock/dumped_data/schema/animgraphlib/CBodyGroupSetting) | class | differs |

