> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "InventoryNodeType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# InventoryNodeType\_t

Schema enum in module `client`.

## Summary

- Kind: `enum`
- Module: `client`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 8

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `NODE_TYPE_INVALID` | `0` | `0x00` | - |
| `VIRTUAL_NODE_SCHEMA_PREFAB` | `1` | `0x01` | - |
| `VIRTUAL_NODE_SCHEMA_ITEMDEF` | `2` | `0x02` | - |
| `VIRTUAL_NODE_SCHEMA_STICKER` | `3` | `0x03` | - |
| `VIRTUAL_NODE_SCHEMA_KEYCHAIN` | `4` | `0x04` | - |
| `CONCRETE_NODE_SCHEMA_PREFAB` | `5` | `0x05` | - |
| `CONCRETE_NODE_SCHEMA_ITEMDEF` | `6` | `0x06` | - |
| `CONCRETE_NODE_SCHEMA_STICKER` | `7` | `0x07` | - |
| `CONCRETE_NODE_SCHEMA_KEYCHAIN` | `8` | `0x08` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CInventoryImageData](/cs2/dumped_data/schema/client/CInventoryImageData) | `m_nNodeType` | client | - |

