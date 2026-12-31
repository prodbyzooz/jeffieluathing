> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPlayerInputAnimMotorUpdater"
navbar: dynamic
asidebar: hide
---
# CPlayerInputAnimMotorUpdater

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `CAnimMotorUpdaterBase`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CAnimMotorUpdaterBase](/cs2/dumped_data/schema/animgraphlib/CAnimMotorUpdaterBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sampleTimes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 32 (0x20) | - | - | - |
| `m_flSpringConstant` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_flAnticipationDistance` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_hAnticipationPosParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 68 (0x44) | - | - | - |
| `m_hAnticipationHeadingParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 70 (0x46) | - | - | - |
| `m_bUseAcceleration` | [boolean](/cs2/api_reference/lua/base#boolean) | 72 (0x48) | - | - | - |

## Inherited Fields From CAnimMotorUpdaterBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_bDefault` | [boolean](/cs2/api_reference/lua/base#boolean) | 24 (0x18) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CPlayerInputAnimMotorUpdater](/deadlock/dumped_data/schema/animgraphlib/CPlayerInputAnimMotorUpdater) | class | differs |

