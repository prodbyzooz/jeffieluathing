> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "fieldtype_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# fieldtype\_t

Schema enum in module `schemasystem`.

## Summary

- Kind: `enum`
- Module: `schemasystem`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 83

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `FIELD_VOID` | `0` | `0x00` | - |
| `FIELD_FLOAT32` | `1` | `0x01` | - |
| `FIELD_STRING` | `2` | `0x02` | - |
| `FIELD_VECTOR` | `3` | `0x03` | - |
| `FIELD_QUATERNION` | `4` | `0x04` | - |
| `FIELD_INT32` | `5` | `0x05` | - |
| `FIELD_BOOLEAN` | `6` | `0x06` | - |
| `FIELD_INT16` | `7` | `0x07` | - |
| `FIELD_CHARACTER` | `8` | `0x08` | - |
| `FIELD_COLOR32` | `9` | `0x09` | - |
| `FIELD_EMBEDDED` | `10` | `0x0A` | - |
| `FIELD_CUSTOM` | `11` | `0x0B` | - |
| `FIELD_CLASSPTR` | `12` | `0x0C` | - |
| `FIELD_EHANDLE` | `13` | `0x0D` | - |
| `FIELD_POSITION_VECTOR` | `14` | `0x0E` | - |
| `FIELD_TIME` | `15` | `0x0F` | - |
| `FIELD_TICK` | `16` | `0x10` | - |
| `FIELD_SOUNDNAME` | `17` | `0x11` | - |
| `FIELD_INPUT` | `18` | `0x12` | - |
| `FIELD_FUNCTION` | `19` | `0x13` | - |
| `FIELD_VMATRIX` | `20` | `0x14` | - |
| `FIELD_VMATRIX_WORLDSPACE` | `21` | `0x15` | - |
| `FIELD_MATRIX3X4_WORLDSPACE` | `22` | `0x16` | - |
| `FIELD_INTERVAL` | `23` | `0x17` | - |
| `FIELD_UNUSED` | `24` | `0x18` | - |
| `FIELD_VECTOR2D` | `25` | `0x19` | - |
| `FIELD_INT64` | `26` | `0x1A` | - |
| `FIELD_VECTOR4D` | `27` | `0x1B` | - |
| `FIELD_RESOURCE` | `28` | `0x1C` | - |
| `FIELD_TYPEUNKNOWN` | `29` | `0x1D` | - |
| `FIELD_CSTRING` | `30` | `0x1E` | - |
| `FIELD_HSCRIPT` | `31` | `0x1F` | - |
| `FIELD_VARIANT` | `32` | `0x20` | - |
| `FIELD_UINT64` | `33` | `0x21` | - |
| `FIELD_FLOAT64` | `34` | `0x22` | - |
| `FIELD_POSITIVEINTEGER_OR_NULL` | `35` | `0x23` | - |
| `FIELD_HSCRIPT_NEW_INSTANCE` | `36` | `0x24` | - |
| `FIELD_UINT32` | `37` | `0x25` | - |
| `FIELD_UTLSTRINGTOKEN` | `38` | `0x26` | - |
| `FIELD_QANGLE` | `39` | `0x27` | - |
| `FIELD_NETWORK_ORIGIN_CELL_QUANTIZED_VECTOR` | `40` | `0x28` | - |
| `FIELD_HMATERIAL` | `41` | `0x29` | - |
| `FIELD_HMODEL` | `42` | `0x2A` | - |
| `FIELD_NETWORK_QUANTIZED_VECTOR` | `43` | `0x2B` | - |
| `FIELD_NETWORK_QUANTIZED_FLOAT` | `44` | `0x2C` | - |
| `FIELD_DIRECTION_VECTOR_WORLDSPACE` | `45` | `0x2D` | - |
| `FIELD_QANGLE_WORLDSPACE` | `46` | `0x2E` | - |
| `FIELD_QUATERNION_WORLDSPACE` | `47` | `0x2F` | - |
| `FIELD_HSCRIPT_LIGHTBINDING` | `48` | `0x30` | - |
| `FIELD_V8_VALUE` | `49` | `0x31` | - |
| `FIELD_V8_OBJECT` | `50` | `0x32` | - |
| `FIELD_V8_ARRAY` | `51` | `0x33` | - |
| `FIELD_V8_CALLBACK_INFO` | `52` | `0x34` | - |
| `FIELD_UTLSTRING` | `53` | `0x35` | - |
| `FIELD_NETWORK_ORIGIN_CELL_QUANTIZED_POSITION_VECTOR` | `54` | `0x36` | - |
| `FIELD_HRENDERTEXTURE` | `55` | `0x37` | - |
| `FIELD_HPARTICLESYSTEMDEFINITION` | `56` | `0x38` | - |
| `FIELD_UINT8` | `57` | `0x39` | - |
| `FIELD_UINT16` | `58` | `0x3A` | - |
| `FIELD_CTRANSFORM` | `59` | `0x3B` | - |
| `FIELD_CTRANSFORM_WORLDSPACE` | `60` | `0x3C` | - |
| `FIELD_HPOSTPROCESSING` | `61` | `0x3D` | - |
| `FIELD_MATRIX3X4` | `62` | `0x3E` | - |
| `FIELD_SHIM` | `63` | `0x3F` | - |
| `FIELD_CMOTIONTRANSFORM` | `64` | `0x40` | - |
| `FIELD_CMOTIONTRANSFORM_WORLDSPACE` | `65` | `0x41` | - |
| `FIELD_ATTACHMENT_HANDLE` | `66` | `0x42` | - |
| `FIELD_AMMO_INDEX` | `67` | `0x43` | - |
| `FIELD_CONDITION_ID` | `68` | `0x44` | - |
| `DEPRECATED_FIELD_AI_SCHEDULE_BITS` | `69` | `0x45` | - |
| `FIELD_MODIFIER_HANDLE` | `70` | `0x46` | - |
| `FIELD_ROTATION_VECTOR` | `71` | `0x47` | - |
| `FIELD_ROTATION_VECTOR_WORLDSPACE` | `72` | `0x48` | - |
| `FIELD_HVDATA` | `73` | `0x49` | - |
| `FIELD_SCALE32` | `74` | `0x4A` | - |
| `FIELD_STRING_AND_TOKEN` | `75` | `0x4B` | - |
| `FIELD_ENGINE_TIME` | `76` | `0x4C` | - |
| `FIELD_ENGINE_TICK` | `77` | `0x4D` | - |
| `FIELD_WORLD_GROUP_ID` | `78` | `0x4E` | - |
| `FIELD_GLOBALSYMBOL` | `79` | `0x4F` | - |
| `FIELD_HNMGRAPHDEFINITION` | `80` | `0x50` | - |
| `FIELD_NETWORK_QUANTIZED_VECTORWS` | `81` | `0x51` | - |
| `FIELD_NETWORK_ORIGIN_CELL_QUANTIZED_VECTORWS` | `82` | `0x52` | - |
| `FIELD_TYPECOUNT` | `83` | `0x53` | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | schemasystem | [fieldtype\_t](/deadlock/dumped_data/schema/schemasystem/fieldtype_t) | enum | differs |

