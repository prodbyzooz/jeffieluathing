> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NoiseStreamType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NoiseStreamType\_t

Schema enum in module `mathlib_extended`.

## Summary

- Kind: `enum`
- Module: `mathlib_extended`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `NOISE_STREAM_TYPE_PERLIN` | `0` | `0x00` | `MPropertyFriendlyName`: "Perlin" |
| `NOISE_STREAM_TYPE_SIMPLEX` | `1` | `0x01` | `MPropertyFriendlyName`: "Simplex" |
| `NOISE_STREAM_TYPE_WORLEY` | `2` | `0x02` | `MPropertyFriendlyName`: "Worley" |
| `NOISE_STREAM_TYPE_CURL` | `3` | `0x03` | `MPropertyFriendlyName`: "Curl" |
| `NOISE_STREAM_TYPE_NONE` | `4` | `0x04` | `MPropertyFriendlyName`: "None" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [NoiseStreamDef\_t](/cs2/dumped_data/schema/mathlib_extended/NoiseStreamDef_t) | `m_nType` | mathlib\_extended | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | mathlib\_extended | [NoiseStreamType\_t](/deadlock/dumped_data/schema/mathlib_extended/NoiseStreamType_t) | enum | identical |

