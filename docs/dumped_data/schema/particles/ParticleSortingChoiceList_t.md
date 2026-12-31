> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleSortingChoiceList_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleSortingChoiceList\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_SORTING_NEAREST` | `0` | `0x00` | `MPropertyFriendlyName`: "Distance - Nearest" |
| `PARTICLE_SORTING_CREATION_TIME` | `1` | `0x01` | `MPropertyFriendlyName`: "Age - Oldest" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseRendererSource2](/cs2/dumped_data/schema/particles/CBaseRendererSource2) | `m_nSortMethod` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleSortingChoiceList\_t](/deadlock/dumped_data/schema/particles/ParticleSortingChoiceList_t) | enum | identical |

