> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleChildrenInfo_t"
navbar: dynamic
asidebar: hide
---
# ParticleChildrenInfo\_t

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ChildRef` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | `MPropertySuppressField` |
| `m_flDelay` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "delay" |
| `m_bEndCap` | [boolean](/cs2/api_reference/lua/base#boolean) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "end cap effect" |
| `m_bDisableChild` | [boolean](/cs2/api_reference/lua/base#boolean) | 13 (0x0D) | - | - | `MPropertySuppressField` |
| `m_nDetailLevel` | [ParticleDetailLevel\_t](/cs2/dumped_data/schema/particles/ParticleDetailLevel_t) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "disable at detail levels below" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleSystemDefinition](/cs2/dumped_data/schema/particles/CParticleSystemDefinition) | `m_Children` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleChildrenInfo\_t](/deadlock/dumped_data/schema/particles/ParticleChildrenInfo_t) | class | differs |

