> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PlayBackMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PlayBackMode\_t

Schema enum in module `soundsystem_voicecontainers`.

## Summary

- Kind: `enum`
- Module: `soundsystem_voicecontainers`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Random` | `0` | `0x00` | `MPropertyFriendlyName`: "Random" |
| `RandomNoRepeats` | `1` | `0x01` | `MPropertyFriendlyName`: "Random No Repeats" |
| `RandomAvoidLast` | `2` | `0x02` | `MPropertyFriendlyName`: "Random Avoid Last" |
| `Sequential` | `3` | `0x03` | `MPropertyFriendlyName`: "Sequential" |
| `RandomWeights` | `4` | `0x04` | `MPropertyFriendlyName`: "Random With Weights" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoiceContainerSelector](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVoiceContainerSelector) | `m_mode` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [PlayBackMode\_t](/deadlock/dumped_data/schema/soundsystem_voicecontainers/PlayBackMode_t) | enum | identical |

