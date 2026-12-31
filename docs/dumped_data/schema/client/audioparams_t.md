> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "audioparams_t"
navbar: dynamic
asidebar: hide
---
# audioparams\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `localSound` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1), 8&gt; | 8 (0x08) | - | - | - |
| `soundscapeIndex` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `localBits` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `soundscapeEntityListIndex` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `soundEventHash` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPlayer\_CameraServices](/cs2/dumped_data/schema/client/CPlayer_CameraServices) | `m_audio` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [audioparams\_t](/cs2/dumped_data/schema/server/audioparams_t) | class | - |
| Deadlock | client | [audioparams\_t](/deadlock/dumped_data/schema/client/audioparams_t) | class | differs |

