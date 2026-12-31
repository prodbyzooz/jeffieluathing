> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_SoundEventStart"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_SoundEventStart

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `CPulseCell_BaseFlow`
- Inherited fields: `1`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Start Sound Event"
- `MPropertyDescription`: "Starts a sound event, returns a handle that can be used to stop it. Keywords: create, sound, event, audio"

## Inheritance

- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Type` | [SoundEventStartType\_t](/cs2/dumped_data/schema/server/SoundEventStartType_t) | 72 (0x48) | - | - | - |

## Inherited Fields From CPulseCell\_Base

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Inherited Fields From CPulseCell\_BaseFlow

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CPulseCell\_SoundEventStart](/deadlock/dumped_data/schema/server/CPulseCell_SoundEventStart) | class | differs |

