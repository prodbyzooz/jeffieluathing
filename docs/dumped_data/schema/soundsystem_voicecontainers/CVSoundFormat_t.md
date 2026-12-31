> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVSoundFormat_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CVSoundFormat\_t

Schema enum in module `soundsystem_voicecontainers`.

## Summary

- Kind: `enum`
- Module: `soundsystem_voicecontainers`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PCM16` | `0` | `0x00` | - |
| `PCM8` | `1` | `0x01` | - |
| `MP3` | `2` | `0x02` | - |
| `ADPCM` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVSound](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVSound) | `m_nFormat` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CVSoundFormat\_t](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CVSoundFormat_t) | enum | identical |

