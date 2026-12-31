> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CompMatPropertyMutatorType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CompMatPropertyMutatorType\_t

Schema enum in module `compositematerialslib`.

## Summary

- Kind: `enum`
- Module: `compositematerialslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 9

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `COMP_MAT_PROPERTY_MUTATOR_INIT` | `0` | `0x00` | `MPropertyFriendlyName`: "Init With" |
| `COMP_MAT_PROPERTY_MUTATOR_COPY_MATCHING_KEYS` | `1` | `0x01` | `MPropertyFriendlyName`: "Copy Matching Keys From" |
| `COMP_MAT_PROPERTY_MUTATOR_COPY_KEYS_WITH_SUFFIX` | `2` | `0x02` | `MPropertyFriendlyName`: "Copy Keys with Suffix" |
| `COMP_MAT_PROPERTY_MUTATOR_COPY_PROPERTY` | `3` | `0x03` | `MPropertyFriendlyName`: "Copy Property From" |
| `COMP_MAT_PROPERTY_MUTATOR_SET_VALUE` | `4` | `0x04` | `MPropertyFriendlyName`: "Set Value" |
| `COMP_MAT_PROPERTY_MUTATOR_GENERATE_TEXTURE` | `5` | `0x05` | `MPropertyFriendlyName`: "Generate Texture" |
| `COMP_MAT_PROPERTY_MUTATOR_CONDITIONAL_MUTATORS` | `6` | `0x06` | `MPropertyFriendlyName`: "Mutators" |
| `COMP_MAT_PROPERTY_MUTATOR_POP_INPUT_QUEUE` | `7` | `0x07` | `MPropertyFriendlyName`: "Pop Input Variable Queue" |
| `COMP_MAT_PROPERTY_MUTATOR_DRAW_TEXT` | `8` | `0x08` | `MPropertyFriendlyName`: "Draw Text" |
| `COMP_MAT_PROPERTY_MUTATOR_RANDOM_ROLL_INPUT_VARIABLES` | `9` | `0x09` | `MPropertyFriendlyName`: "Random Roll Input Variables" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CompMatPropertyMutator\_t](/cs2/dumped_data/schema/compositematerialslib/CompMatPropertyMutator_t) | `m_nMutatorCommandType` | compositematerialslib | - |

