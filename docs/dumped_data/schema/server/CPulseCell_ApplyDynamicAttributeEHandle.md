> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_ApplyDynamicAttributeEHandle"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_ApplyDynamicAttributeEHandle

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `216 (0xD8)`
- Size bytes: `216`
- Parent: `CPulseCell_ApplyDynamicAttributeBase`
- Inherited fields: `3`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Apply an Entity Handle attribute value on the entity"
- `MPropertyDescription`: "Applies an Entity Handle attribute value, as long as the cursor is active on this node. Removes the attribute automatically when finished"

## Inheritance

- [CPulseCell\_ApplyDynamicAttributeBase](/cs2/dumped_data/schema/server/CPulseCell_ApplyDynamicAttributeBase) (class)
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

## Inherited Fields From CPulseCell\_ApplyDynamicAttributeBase

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CPulseCell\_ApplyDynamicAttributeEHandle](/deadlock/dumped_data/schema/server/CPulseCell_ApplyDynamicAttributeEHandle) | class | identical |

