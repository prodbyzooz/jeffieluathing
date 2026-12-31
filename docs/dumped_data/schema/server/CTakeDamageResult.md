> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CTakeDamageResult"
navbar: dynamic
asidebar: hide
---
# CTakeDamageResult

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pOriginatingInfo` | [CTakeDamageInfo](/cs2/dumped_data/schema/server/CTakeDamageInfo)? | 0 (0x00) | - | - | `MKV3TransferSaveOpsForField`: "GetTakeDamageConstPtrSaveRestoreOps" |
| `m_DestructibleHitGroupRequests` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[DestructiblePartDamageRequest\_t](/cs2/dumped_data/schema/server/DestructiblePartDamageRequest_t)&gt; | 8 (0x08) | - | - | - |
| `m_nHealthLost` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nHealthBefore` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flDamageDealt` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flPreModifiedDamage` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_vDamagePosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 40 (0x28) | - | - | - |
| `m_nTotalledHealthLost` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_flTotalledDamageDealt` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_flTotalledPreModifiedDamage` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_flNewDamageAccumulatorValue` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_nDamageFlags` | [TakeDamageFlags\_t](/cs2/dumped_data/schema/server/TakeDamageFlags_t) | 72 (0x48) | - | - | - |
| `m_bWasDamageSuppressed` | [boolean](/cs2/api_reference/lua/base#boolean) | 80 (0x50) | - | - | - |
| `m_bSuppressFlinch` | [boolean](/cs2/api_reference/lua/base#boolean) | 81 (0x51) | - | - | - |
| `m_nOverrideFlinchHitGroup` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 84 (0x54) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [SummaryTakeDamageInfo\_t](/cs2/dumped_data/schema/server/SummaryTakeDamageInfo_t) | `result` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CTakeDamageResult](/deadlock/dumped_data/schema/server/CTakeDamageResult) | class | differs |

