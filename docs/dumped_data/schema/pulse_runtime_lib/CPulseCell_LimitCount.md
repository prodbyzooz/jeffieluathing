> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_LimitCount"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_LimitCount

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `CPulseCell_BaseRequirement`
- Inherited fields: `1`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Limit Count"
- `MPropertyDescription`: "Skip this node after the limit. Check Type does not apply, the limit will always be checked."

## Inheritance

- [CPulseCell\_BaseRequirement](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseRequirement) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nLimitCount` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | `MPropertyFlattenIntoParentRow` |

## Inherited Fields From CPulseCell\_Base

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Inherited Fields From CPulseCell\_BaseRequirement

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseCell\_LimitCount](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseCell_LimitCount) | class | differs |

