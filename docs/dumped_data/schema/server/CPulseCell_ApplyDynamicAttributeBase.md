> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_ApplyDynamicAttributeBase"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_ApplyDynamicAttributeBase

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `216 (0xD8)`
- Size bytes: `216`
- Parent: `CPulseCell_BaseYieldingInflow`
- Inherited fields: `3`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Apply Dynamic Attribute To Entity"
- `MPropertyDescription`: "Applies dynamic attributes onto an entity, as long as the cursor is active on this node"

## Inheritance

- [CPulseCell\_BaseYieldingInflow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseYieldingInflow) (class)
- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From CPulseCell\_Base

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Inherited Fields From CPulseCell\_BaseFlow

No fields.

## Inherited Fields From CPulseCell\_BaseYieldingInflow

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_BaseFlow_OnAfterCancel` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 72 (0x48) | - | - | `MPulseFGDSkipField` |
| `m_BaseFlow_WhileActive` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 144 (0x90) | - | - | `MPulseFGDSkipField` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_ApplyDynamicAttributeEHandle](/cs2/dumped_data/schema/server/CPulseCell_ApplyDynamicAttributeEHandle) | - | server | class |
| [CPulseCell\_ApplyDynamicAttributeInt](/cs2/dumped_data/schema/server/CPulseCell_ApplyDynamicAttributeInt) | - | server | class |
| [CPulseCell\_ApplyDynamicAttributeString](/cs2/dumped_data/schema/server/CPulseCell_ApplyDynamicAttributeString) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CPulseCell\_ApplyDynamicAttributeBase](/deadlock/dumped_data/schema/server/CPulseCell_ApplyDynamicAttributeBase) | class | identical |

