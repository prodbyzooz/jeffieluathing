> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimNodePath"
navbar: dynamic
asidebar: hide
---
# CAnimNodePath

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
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
| `m_path` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[AnimNodeID](/cs2/dumped_data/schema/modellib/AnimNodeID), 11&gt; | 0 (0x00) | - | - | - |
| `m_nCount` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) | `m_nodePath` | animgraphlib | - |
| [CAnimUpdateSharedData](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateSharedData) | `m_rootNodePath` | animgraphlib | - |
| [CRagdollComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CRagdollComponentUpdater) | `m_ragdollNodePaths` | animgraphlib | - |
| [CRagdollComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CRagdollComponentUpdater) | `m_followAttachmentNodePaths` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimNodePath](/deadlock/dumped_data/schema/animgraphlib/CAnimNodePath) | class | differs |

