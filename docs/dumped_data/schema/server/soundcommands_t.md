> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "soundcommands_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# soundcommands\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SOUNDCTRL_CHANGE_VOLUME` | `0` | `0x00` | - |
| `SOUNDCTRL_CHANGE_PITCH` | `1` | `0x01` | - |
| `SOUNDCTRL_STOP` | `2` | `0x02` | - |
| `SOUNDCTRL_DESTROY` | `3` | `0x03` | - |
| `SOUNDCTRL_FADEOUT` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [SoundCommand\_t](/cs2/dumped_data/schema/server/SoundCommand_t) | `m_command` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [soundcommands\_t](/deadlock/dumped_data/schema/server/soundcommands_t) | enum | identical |

