> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmEventRelevance_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CNmEventRelevance\_t

Schema enum in module `animlib`.

## Summary

- Kind: `enum`
- Module: `animlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ClientOnly` | `0` | `0x00` | - |
| `ServerOnly` | `1` | `0x01` | - |
| `ClientAndServer` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmParticleEvent](/cs2/dumped_data/schema/animlib/CNmParticleEvent) | `m_relevance` | animlib | - |
| [CNmSoundEvent](/cs2/dumped_data/schema/animlib/CNmSoundEvent) | `m_relevance` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmEventRelevance\_t](/deadlock/dumped_data/schema/animlib/CNmEventRelevance_t) | enum | identical |

