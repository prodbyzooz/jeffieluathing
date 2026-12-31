> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDampedPathAnimMotorUpdater"
navbar: dynamic
asidebar: hide
---
# CDampedPathAnimMotorUpdater

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `CPathAnimMotorUpdaterBase`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CPathAnimMotorUpdaterBase](/cs2/dumped_data/schema/animgraphlib/CPathAnimMotorUpdaterBase) (class)
- [CAnimMotorUpdaterBase](/cs2/dumped_data/schema/animgraphlib/CAnimMotorUpdaterBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flAnticipationTime` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_flMinSpeedScale` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_hAnticipationPosParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 52 (0x34) | - | - | - |
| `m_hAnticipationHeadingParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 54 (0x36) | - | - | - |
| `m_flSpringConstant` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_flMinSpringTension` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_flMaxSpringTension` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |

## Inherited Fields From CAnimMotorUpdaterBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_bDefault` | [boolean](/cs2/api_reference/lua/base#boolean) | 24 (0x18) | - | - | - |

## Inherited Fields From CPathAnimMotorUpdaterBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bLockToPath` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CDampedPathAnimMotorUpdater](/deadlock/dumped_data/schema/animgraphlib/CDampedPathAnimMotorUpdater) | class | differs |

