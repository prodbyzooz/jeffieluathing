> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ChoiceMethod"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ChoiceMethod

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `WeightedRandom` | `0` | `0x00` | - |
| `WeightedRandomNoRepeat` | `1` | `0x01` | - |
| `Iterate` | `2` | `0x02` | - |
| `IterateRandom` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CChoiceUpdateNode](/cs2/dumped_data/schema/animgraphlib/CChoiceUpdateNode) | `m_choiceMethod` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [ChoiceMethod](/deadlock/dumped_data/schema/animgraphlib/ChoiceMethod) | enum | identical |

