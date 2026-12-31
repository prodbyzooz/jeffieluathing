> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CTimeline"
navbar: dynamic
asidebar: hide
---
# CTimeline

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `552 (0x0228)`
- Size bytes: `552`
- Parent: `IntervalTimer`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [IntervalTimer](/cs2/dumped_data/schema/server/IntervalTimer) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flValues` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 64&gt; | 16 (0x10) | - | - | - |
| `m_nValueCounts` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 64&gt; | 272 (0x0110) | - | - | - |
| `m_nBucketCount` | [number](/cs2/api_reference/lua/base#number) | 528 (0x0210) | - | - | - |
| `m_flInterval` | [number](/cs2/api_reference/lua/base#number) | 532 (0x0214) | - | - | - |
| `m_flFinalValue` | [number](/cs2/api_reference/lua/base#number) | 536 (0x0218) | - | - | - |
| `m_nCompressionType` | [TimelineCompression\_t](/cs2/dumped_data/schema/server/TimelineCompression_t) | 540 (0x021C) | - | - | - |
| `m_bStopped` | [boolean](/cs2/api_reference/lua/base#boolean) | 544 (0x0220) | - | - | - |

## Inherited Fields From IntervalTimer

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_timestamp` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nWorldGroupId` | [value.View](/cs2/api_reference/engine/value#valueview) | 12 (0x0C) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CTimeline](/cs2/dumped_data/schema/client/CTimeline) | class | - |
| Deadlock | server | [CTimeline](/deadlock/dumped_data/schema/server/CTimeline) | class | differs |

