> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmSkeleton::ContactConfig_t"
navbar: dynamic
asidebar: hide
---
# CNmSkeleton::ContactConfig\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ID` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_nBoneIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_vBoneLocalProbeDir` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `m_flProbeMaxDist` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_audioInfo` | [NmContactAudioInfo\_t](/cs2/dumped_data/schema/animlib/NmContactAudioInfo_t) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmSkeleton](/cs2/dumped_data/schema/animlib/CNmSkeleton) | `m_contactConfigs` | animlib | - |

