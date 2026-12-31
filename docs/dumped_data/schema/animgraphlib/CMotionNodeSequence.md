> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMotionNodeSequence"
navbar: dynamic
asidebar: hide
---
# CMotionNodeSequence

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `CMotionNode`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CMotionNode](/cs2/dumped_data/schema/animgraphlib/CMotionNode) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_tags` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[TagSpan\_t](/cs2/dumped_data/schema/animgraphlib/TagSpan_t)&gt; | 40 (0x28) | - | - | - |
| `m_hSequence` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_flPlaybackSpeed` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |

## Inherited Fields From CMotionNode

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_id` | [AnimNodeID](/cs2/dumped_data/schema/modellib/AnimNodeID) | 32 (0x20) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CMotionNodeSequence](/deadlock/dumped_data/schema/animgraphlib/CMotionNodeSequence) | class | differs |

