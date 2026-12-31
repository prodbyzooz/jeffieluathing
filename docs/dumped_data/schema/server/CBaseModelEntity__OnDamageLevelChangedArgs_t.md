> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBaseModelEntity::OnDamageLevelChangedArgs_t"
navbar: dynamic
asidebar: hide
---
# CBaseModelEntity::OnDamageLevelChangedArgs\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nHitGroup` | [HitGroup\_t](/cs2/dumped_data/schema/server/HitGroup_t) | 0 (0x00) | - | - | - |
| `nDamageLevel` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `nDamageLevelsRemaining` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `nPrevDamageLevel` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CBaseModelEntity::OnDamageLevelChangedArgs\_t](/deadlock/dumped_data/schema/server/CBaseModelEntity::OnDamageLevelChangedArgs_t) | class | differs |

