> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TagSpan_t"
navbar: dynamic
asidebar: hide
---
# TagSpan\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_tagIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_startCycle` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_endCycle` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [BlendItem\_t](/cs2/dumped_data/schema/animgraphlib/BlendItem_t) | `m_tags` | animgraphlib | - |
| [CBlend2DUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlend2DUpdateNode) | `m_tags` | animgraphlib | - |
| [CCycleControlClipUpdateNode](/cs2/dumped_data/schema/animgraphlib/CCycleControlClipUpdateNode) | `m_tags` | animgraphlib | - |
| [CDirectPlaybackTagData](/cs2/dumped_data/schema/animgraphlib/CDirectPlaybackTagData) | `m_tags` | animgraphlib | - |
| [CMotionGraph](/cs2/dumped_data/schema/animgraphlib/CMotionGraph) | `m_tags` | animgraphlib | - |
| [CMotionNodeSequence](/cs2/dumped_data/schema/animgraphlib/CMotionNodeSequence) | `m_tags` | animgraphlib | - |
| [CSequenceTagSpans](/cs2/dumped_data/schema/animgraphlib/CSequenceTagSpans) | `m_tags` | animgraphlib | - |
| [CSequenceUpdateNode](/cs2/dumped_data/schema/animgraphlib/CSequenceUpdateNode) | `m_tags` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [TagSpan\_t](/deadlock/dumped_data/schema/animgraphlib/TagSpan_t) | class | differs |

