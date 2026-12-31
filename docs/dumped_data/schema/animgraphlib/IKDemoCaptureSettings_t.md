> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "IKDemoCaptureSettings_t"
navbar: dynamic
asidebar: hide
---
# IKDemoCaptureSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_parentBoneName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Target Parent"<br />`MPropertyAttributeChoiceName`: "Bone" |
| `m_eMode` | [IKChannelMode](/cs2/dumped_data/schema/animgraphlib/IKChannelMode) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Solver Mode"<br />`MPropertyAutoRebuildOnChange` |
| `m_ikChainName` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "IK Chain"<br />`MPropertyAttributeChoiceName`: "IKChain"<br />`MPropertyAttrStateCallback` |
| `m_oneBoneStart` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Start Bone"<br />`MPropertyAttributeChoiceName`: "Bone"<br />`MPropertyAttrStateCallback` |
| `m_oneBoneEnd` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "End Bone"<br />`MPropertyAttributeChoiceName`: "Bone"<br />`MPropertyAttrStateCallback` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimDemoCaptureSettings](/cs2/dumped_data/schema/animgraphlib/CAnimDemoCaptureSettings) | `m_ikChains` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [IKDemoCaptureSettings\_t](/deadlock/dumped_data/schema/animgraphlib/IKDemoCaptureSettings_t) | class | differs |

