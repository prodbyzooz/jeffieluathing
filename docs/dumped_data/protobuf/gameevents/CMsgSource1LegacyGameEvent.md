> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSource1LegacyGameEvent"
navbar: dynamic
asidebar: hide
---
# CMsgSource1LegacyGameEvent

Protobuf message in module `gameevents`.

## Summary

- Kind: `message`
- Module: `gameevents`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `event_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `eventid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `keys` | [CMsgSource1LegacyGameEvent\_key\_t](/cs2/dumped_data/protobuf/gameevents/CMsgSource1LegacyGameEvent_key_t)\[\] | - | - | - | - |
| `server_tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `passthrough` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gameevents | [CMsgSource1LegacyGameEvent](/deadlock/dumped_data/protobuf/gameevents/CMsgSource1LegacyGameEvent) | class | differs |

