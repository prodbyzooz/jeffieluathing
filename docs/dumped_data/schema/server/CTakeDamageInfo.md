> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CTakeDamageInfo"
navbar: dynamic
asidebar: hide
---
# CTakeDamageInfo

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `280 (0x0118)`
- Size bytes: `280`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vecDamageForce` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 8 (0x08) | - | - | - |
| `m_vecDamagePosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 20 (0x14) | - | - | - |
| `m_vecReportedPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 32 (0x20) | - | - | - |
| `m_vecDamageDirection` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 44 (0x2C) | - | - | - |
| `m_hInflictor` | [value.View](/cs2/api_reference/engine/value#valueview) | 56 (0x38) | - | - | - |
| `m_hAttacker` | [value.View](/cs2/api_reference/engine/value#valueview) | 60 (0x3C) | - | - | - |
| `m_hAbility` | [value.View](/cs2/api_reference/engine/value#valueview) | 64 (0x40) | - | - | - |
| `m_flDamage` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_flTotalledDamage` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_bitsDamageType` | [DamageTypes\_t](/cs2/dumped_data/schema/server/DamageTypes_t) | 76 (0x4C) | - | - | - |
| `m_iDamageCustom` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_iAmmoType` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_flOriginalDamage` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_bShouldBleed` | [boolean](/cs2/api_reference/lua/base#boolean) | 100 (0x64) | - | - | - |
| `m_bShouldSpark` | [boolean](/cs2/api_reference/lua/base#boolean) | 101 (0x65) | - | - | - |
| `m_nDamageFlags` | [TakeDamageFlags\_t](/cs2/dumped_data/schema/server/TakeDamageFlags_t) | 112 (0x70) | - | - | - |
| `m_iHitGroupId` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 120 (0x78) | - | - | - |
| `m_nNumObjectsPenetrated` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_flFriendlyFireDamageReductionRatio` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_bStoppedBullet` | [boolean](/cs2/api_reference/lua/base#boolean) | 132 (0x84) | - | - | - |
| `m_DestructibleHitGroupRequests` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[DestructiblePartDamageRequest\_t](/cs2/dumped_data/schema/server/DestructiblePartDamageRequest_t)&gt; | 256 (0x0100) | - | - | - |
| `m_bInTakeDamageFlow` | [boolean](/cs2/api_reference/lua/base#boolean) | 272 (0x0110) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CTakeDamageResult](/cs2/dumped_data/schema/server/CTakeDamageResult) | `m_pOriginatingInfo` | server | - |
| [SummaryTakeDamageInfo\_t](/cs2/dumped_data/schema/server/SummaryTakeDamageInfo_t) | `info` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CTakeDamageInfo](/deadlock/dumped_data/schema/server/CTakeDamageInfo) | class | differs |

