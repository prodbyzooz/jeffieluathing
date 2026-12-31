> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleControlPointConfiguration_t"
navbar: dynamic
asidebar: hide
---
# ParticleControlPointConfiguration\_t

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_drivers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ParticleControlPointDriver\_t](/cs2/dumped_data/schema/particles/ParticleControlPointDriver_t)&gt; | 8 (0x08) | - | - | - |
| `m_previewState` | [ParticlePreviewState\_t](/cs2/dumped_data/schema/particles/ParticlePreviewState_t) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleSystemDefinition](/cs2/dumped_data/schema/particles/CParticleSystemDefinition) | `m_controlPointConfigurations` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleControlPointConfiguration\_t](/deadlock/dumped_data/schema/particles/ParticleControlPointConfiguration_t) | class | differs |

