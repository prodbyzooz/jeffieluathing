> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmContactAudioInfo_t"
navbar: dynamic
asidebar: hide
---
# NmContactAudioInfo\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyAutoExpandSelf`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_audioActionID` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Audio Action"<br />`MPropertyAttributeEditor`: "VDataChoice( scripts/nm\_contact\_audio\_actions.vdata )" |
| `m_audioTypeID` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Audio Type"<br />`MPropertyAttributeEditor`: "VDataChoice( scripts/nm\_contact\_audio\_types.vdata )"<br />`MPropertyAutoRebuildOnChange` |
| `m_soundeventOverrideID` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Audio Soundevent Override"<br />`MPropertyAttrStateCallback` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmContactEvent](/cs2/dumped_data/schema/animlib/CNmContactEvent) | `m_audioInfo` | animlib | - |
| [CNmSkeleton.ContactConfig\_t](/cs2/dumped_data/schema/animlib/CNmSkeleton::ContactConfig_t) | `m_audioInfo` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmContactAudioInfo\_t](/deadlock/dumped_data/schema/animlib/NmContactAudioInfo_t) | class | differs |

