> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSosSoundEventGroupSchema"
navbar: dynamic
asidebar: hide
---
# CSosSoundEventGroupSchema

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MVDataRoot`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nGroupType` | [SosGroupType\_t](/cs2/dumped_data/schema/soundsystem/SosGroupType_t) | 8 (0x08) | - | - | `MPropertyAttributeEditor`: "Radio" |
| `m_bBlocksEvents` | [boolean](/cs2/api_reference/lua/base#boolean) | 12 (0x0C) | - | - | `MPropertyStartGroup`: "+Block Events" |
| `m_nBlockMaxCount` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyReadonlyExpr`: "!m\_bBlocksEvents" |
| `m_flMemberLifespanTime` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyStartGroup` |
| `m_bInvertMatch` | [boolean](/cs2/api_reference/lua/base#boolean) | 24 (0x18) | - | - | - |
| `m_Behavior_EventName` | [SosGroupFieldBehavior\_t](/cs2/dumped_data/schema/soundsystem/SosGroupFieldBehavior_t) | 28 (0x1C) | - | - | `MPropertyStartGroup`: "+Event Name"<br />`MPropertyAttributeEditor`: "Radio"<br />`MPropertyReadonlyExpr`: "m\_bMatchEventSubString" |
| `m_matchSoundEventName` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | `MPropertyReadonlyExpr`: "m\_Behavior\_EventName != kMatch \|\| m\_bMatchEventSubString" |
| `m_bMatchEventSubString` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | `MPropertyStartGroup`: "+Event SubString" |
| `m_matchSoundEventSubString` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | `MPropertyReadonlyExpr`: "!m\_bMatchEventSubString" |
| `m_Behavior_EntIndex` | [SosGroupFieldBehavior\_t](/cs2/dumped_data/schema/soundsystem/SosGroupFieldBehavior_t) | 56 (0x38) | - | - | `MPropertyStartGroup`: "+Ent Index"<br />`MPropertyAttributeEditor`: "Radio" |
| `m_flEntIndex` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | `MPropertyReadonlyExpr`: "m\_Behavior\_EntIndex != kMatch" |
| `m_Behavior_Opvar` | [SosGroupFieldBehavior\_t](/cs2/dumped_data/schema/soundsystem/SosGroupFieldBehavior_t) | 64 (0x40) | - | - | `MPropertyStartGroup`: "+OpVar Float"<br />`MPropertySuppressExpr`: "m\_nGroupType == SOS\_GROUPTYPE\_STATIC"<br />`MPropertyAttributeEditor`: "Radio" |
| `m_flOpvar` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | `MPropertyReadonlyExpr`: "m\_Behavior\_Opvar != kMatch"<br />`MPropertySuppressExpr`: "m\_nGroupType == SOS\_GROUPTYPE\_STATIC" |
| `m_Behavior_String` | [SosGroupFieldBehavior\_t](/cs2/dumped_data/schema/soundsystem/SosGroupFieldBehavior_t) | 72 (0x48) | - | - | `MPropertyStartGroup`: "+OpVar String"<br />`MPropertySuppressExpr`: "m\_nGroupType == SOS\_GROUPTYPE\_STATIC"<br />`MPropertyAttributeEditor`: "Radio" |
| `m_opvarString` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | `MPropertyReadonlyExpr`: "m\_Behavior\_String != kMatch"<br />`MPropertySuppressExpr`: "m\_nGroupType == SOS\_GROUPTYPE\_STATIC" |
| `m_vActions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSosGroupActionSchema](/cs2/dumped_data/schema/soundsystem/CSosGroupActionSchema)&gt; | 88 (0x58) | - | - | `MPropertyStartGroup`<br />`MPropertyAutoExpandSelf` |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSosSoundEventGroupSchema](/deadlock/dumped_data/schema/soundsystem/CSosSoundEventGroupSchema) | class | differs |

