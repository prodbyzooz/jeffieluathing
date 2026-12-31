> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCLCMsg_Diagnostic"
navbar: dynamic
asidebar: hide
---
# CCLCMsg\_Diagnostic

Protobuf message in module `netmessages`.

## Summary

- Kind: `message`
- Module: `netmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `system_specs` | [CMsgSource2SystemSpecs](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2SystemSpecs)? | - | - | - | - |
| `vprof_report` | [CMsgSource2VProfLiteReport](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2VProfLiteReport)? | - | - | - | - |
| `downstream_flow` | [CMsgSource2NetworkFlowQuality](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2NetworkFlowQuality)? | - | - | - | - |
| `upstream_flow` | [CMsgSource2NetworkFlowQuality](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2NetworkFlowQuality)? | - | - | - | - |
| `perf_samples` | [CMsgSource2PerfIntervalSample](/cs2/dumped_data/protobuf/source2_steam_stats/CMsgSource2PerfIntervalSample)\[\] | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CCLCMsg\_Diagnostic](/deadlock/dumped_data/protobuf/netmessages/CCLCMsg_Diagnostic) | class | differs |

