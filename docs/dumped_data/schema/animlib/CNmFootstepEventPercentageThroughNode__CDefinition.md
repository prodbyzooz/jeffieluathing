> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmFootstepEventPercentageThroughNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmFootstepEventPercentageThroughNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `CNmFloatValueNode.CDefinition`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CNmFloatValueNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmFloatValueNode::CDefinition) (class)
- [CNmValueNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmValueNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nSourceStateNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_phaseCondition` | [NmFootPhaseCondition\_t](/cs2/dumped_data/schema/animlib/NmFootPhaseCondition_t) | 18 (0x12) | - | - | - |
| `m_eventConditionRules` | [CNmBitFlags](/cs2/dumped_data/schema/animlib/CNmBitFlags) | 20 (0x14) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmValueNode.CDefinition

No fields.

## Inherited Fields From CNmFloatValueNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmFootstepEventPercentageThroughNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmFootstepEventPercentageThroughNode::CDefinition) | class | differs |

