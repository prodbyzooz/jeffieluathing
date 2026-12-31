> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmParticleEvent"
navbar: dynamic
asidebar: hide
---
# CNmParticleEvent

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `CNmEvent`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CNmEvent](/cs2/dumped_data/schema/animlib/CNmEvent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_relevance` | [CNmEventRelevance\_t](/cs2/dumped_data/schema/animlib/CNmEventRelevance_t) | 24 (0x18) | - | - | - |
| `m_type` | [CNmParticleEvent.Type\_t](/cs2/dumped_data/schema/animlib/CNmParticleEvent::Type_t) | 28 (0x1C) | - | - | - |
| `m_target` | [CNmEventTargetEntity\_t](/cs2/dumped_data/schema/animlib/CNmEventTargetEntity_t) | 32 (0x20) | - | - | - |
| `m_hParticleSystem` | [value.View](/cs2/api_reference/engine/value#valueview) | 40 (0x28) | - | - | - |
| `m_tags` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |
| `m_bStopImmediately` | [boolean](/cs2/api_reference/lua/base#boolean) | 56 (0x38) | - | - | - |
| `m_bDetachFromOwner` | [boolean](/cs2/api_reference/lua/base#boolean) | 57 (0x39) | - | - | - |
| `m_bPlayEndCap` | [boolean](/cs2/api_reference/lua/base#boolean) | 58 (0x3A) | - | - | - |
| `m_attachmentPoint0` | [string](/cs2/api_reference/lua/base#string) | 64 (0x40) | - | - | - |
| `m_attachmentType0` | [ParticleAttachment\_t](/cs2/dumped_data/schema/animationsystem/ParticleAttachment_t) | 72 (0x48) | - | - | - |
| `m_attachmentPoint1` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |
| `m_attachmentType1` | [ParticleAttachment\_t](/cs2/dumped_data/schema/animationsystem/ParticleAttachment_t) | 88 (0x58) | - | - | - |
| `m_config` | [string](/cs2/api_reference/lua/base#string) | 96 (0x60) | - | - | - |
| `m_effectForConfig` | [string](/cs2/api_reference/lua/base#string) | 104 (0x68) | - | - | - |

## Inherited Fields From CNmEvent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStartTime` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 8 (0x08) | - | - | - |
| `m_flDuration` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 12 (0x0C) | - | - | - |
| `m_syncID` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmParticleEvent](/deadlock/dumped_data/schema/animlib/CNmParticleEvent) | class | differs |

