> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAI_Expresser"
navbar: dynamic
asidebar: hide
---
# CAI\_Expresser

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `160 (0xA0)`
- Size bytes: `160`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_conceptCooldowns` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `m_ruleCooldowns` | [value.View](/cs2/api_reference/engine/value#valueview) | 56 (0x38) | - | - | - |
| `m_flStopTalkTime` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_flStopTalkTimeWithoutDelay` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `m_flQueuedSpeechTime` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_flBlockedTalkTime` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_voicePitch` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_flLastTimeAcceptedSpeak` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_bAllowSpeakingInterrupts` | [boolean](/cs2/api_reference/lua/base#boolean) | 120 (0x78) | - | - | - |
| `m_bConsiderSceneInvolvementAsSpeech` | [boolean](/cs2/api_reference/lua/base#boolean) | 121 (0x79) | - | - | - |
| `m_bSceneEntityDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 122 (0x7A) | - | - | - |
| `m_nLastSpokenPriority` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_pOuter` | [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity)? | 152 (0x98) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAI\_ExpresserWithFollowup](/cs2/dumped_data/schema/server/CAI_ExpresserWithFollowup) | - | server | class |
| [CBasePlayerPawn](/cs2/dumped_data/schema/server/CBasePlayerPawn) | `m_pExpresser` | server | - |
| [CHostageExpresserShim](/cs2/dumped_data/schema/server/CHostageExpresserShim) | `m_pExpresser` | server | - |
| [CResponseQueue](/cs2/dumped_data/schema/server/CResponseQueue) | `m_ExpresserTargets` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CAI\_Expresser](/deadlock/dumped_data/schema/server/CAI_Expresser) | class | differs |

