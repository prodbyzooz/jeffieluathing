> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SummaryTakeDamageInfo_t"
navbar: dynamic
asidebar: hide
---
# SummaryTakeDamageInfo\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `392 (0x0188)`
- Size bytes: `392`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nSummarisedCount` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `info` | [CTakeDamageInfo](/cs2/dumped_data/schema/server/CTakeDamageInfo) | 8 (0x08) | - | - | - |
| `result` | [CTakeDamageResult](/cs2/dumped_data/schema/server/CTakeDamageResult) | 288 (0x0120) | - | - | - |
| `hTarget` | [value.View](/cs2/api_reference/engine/value#valueview) | 384 (0x0180) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CTakeDamageSummaryScopeGuard](/cs2/dumped_data/schema/server/CTakeDamageSummaryScopeGuard) | `m_vecSummaries` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SummaryTakeDamageInfo\_t](/deadlock/dumped_data/schema/server/SummaryTakeDamageInfo_t) | class | differs |

