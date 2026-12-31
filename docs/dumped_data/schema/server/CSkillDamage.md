> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSkillDamage"
navbar: dynamic
asidebar: hide
---
# CSkillDamage

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flDamage` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 0 (0x00) | - | - | `MPropertyDescription`: "Damage Dealt (in the case of NPC vs NPC damage, medium skill times the NPC damage scalar is used)" |
| `m_flNPCDamageScalarVsNPC` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyDescription`: "Damage Scalar for NPC vs NPC cases" |
| `m_flPhysicsForceDamage` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyDescription`: "If specified, the damage used to compute physics forces. Otherwise normal damage is used (and is not scaled by the NPC damage scalar." |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CSkillDamage](/deadlock/dumped_data/schema/server/CSkillDamage) | class | differs |

