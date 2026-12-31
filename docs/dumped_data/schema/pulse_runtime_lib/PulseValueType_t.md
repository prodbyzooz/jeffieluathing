> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseValueType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PulseValueType\_t

Schema enum in module `pulse_runtime_lib`.

## Summary

- Kind: `enum`
- Module: `pulse_runtime_lib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 33

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PVAL_BOOL` | `0` | `0x00` | `MPropertyFriendlyName`: "Boolean" |
| `PVAL_INT` | `1` | `0x01` | `MPropertyFriendlyName`: "Integer" |
| `PVAL_FLOAT` | `2` | `0x02` | `MPropertyFriendlyName`: "Float" |
| `PVAL_STRING` | `3` | `0x03` | `MPropertyFriendlyName`: "String" |
| `PVAL_VEC2` | `4` | `0x04` | `MPropertyFriendlyName`: "Vector2D" |
| `PVAL_VEC3` | `5` | `0x05` | `MPropertyFriendlyName`: "Vector" |
| `PVAL_QANGLE` | `6` | `0x06` | `MPropertyFriendlyName`: "Angle" |
| `PVAL_VEC3_WORLDSPACE` | `7` | `0x07` | `MPropertyFriendlyName`: "World Vector" |
| `PVAL_VEC4` | `8` | `0x08` | `MPropertyFriendlyName`: "Vector4D" |
| `PVAL_TRANSFORM` | `9` | `0x09` | `MPropertyFriendlyName`: "Transform" |
| `PVAL_TRANSFORM_WORLDSPACE` | `10` | `0x0A` | `MPropertyFriendlyName`: "World Transform" |
| `PVAL_COLOR_RGB` | `11` | `0x0B` | `MPropertyFriendlyName`: "Color" |
| `PVAL_GAMETIME` | `12` | `0x0C` | `MPropertyFriendlyName`: "Game Time" |
| `PVAL_EHANDLE` | `13` | `0x0D` | `MPropertyFriendlyName`: "Entity Handle" |
| `PVAL_RESOURCE` | `14` | `0x0E` | `MPropertyFriendlyName`: "Resource" |
| `PVAL_RESOURCE_NAME` | `15` | `0x0F` | `MPropertyFriendlyName`: "Resource Name" |
| `PVAL_SNDEVT_GUID` | `16` | `0x10` | `MPropertyFriendlyName`: "SoundEvent Instance Handle" |
| `PVAL_SNDEVT_NAME` | `17` | `0x11` | `MPropertyFriendlyName`: "SoundEvent" |
| `PVAL_ENTITY_NAME` | `18` | `0x12` | `MPropertyFriendlyName`: "Entity Name" |
| `PVAL_OPAQUE_HANDLE` | `19` | `0x13` | `MPropertyFriendlyName`: "Opaque Handle" |
| `PVAL_TYPESAFE_INT` | `20` | `0x14` | `MPropertyFriendlyName`: "Typesafe Int" |
| `PVAL_MODEL_MATERIAL_GROUP` | `21` | `0x15` | `MPropertyFriendlyName`: "Material Group" |
| `PVAL_CURSOR_FLOW` | `22` | `0x16` | `MPropertySuppressEnumerator` |
| `PVAL_VARIANT` | `23` | `0x17` | `MPropertyFriendlyName`: "Variant"<br />`MPropertySuppressEnumerator` |
| `PVAL_UNKNOWN` | `24` | `0x18` | `MPropertyFriendlyName`: "Unknown"<br />`MPropertySuppressEnumerator` |
| `PVAL_SCHEMA_ENUM` | `25` | `0x19` | `MPropertyFriendlyName`: "Schema Enum" |
| `PVAL_PANORAMA_PANEL_HANDLE` | `26` | `0x1A` | `MPropertyFriendlyName`: "Panorama Panel Handle" |
| `PVAL_TEST_HANDLE` | `27` | `0x1B` | `MPropertyFriendlyName`: "Test Handle" |
| `PVAL_ARRAY` | `28` | `0x1C` | `MPropertyFriendlyName`: "Array" |
| `PVAL_TYPESAFE_INT64` | `29` | `0x1D` | `MPropertyFriendlyName`: "Typesafe Int64" |
| `PVAL_PARTICLE_EHANDLE` | `30` | `0x1E` | `MPropertySuppressEnumerator`<br />`MPropertyFriendlyName`: "Particle Object" |
| `PVAL_ANIM_SEQUENCE` | `31` | `0x1F` | `MPropertyFriendlyName`: "Anim Sequence" |
| `PVAL_VDATA_CHOICE` | `32` | `0x20` | `MPropertyFriendlyName`: "VData Choice" |
| `PVAL_COUNT` | `33` | `0x21` | `MPropertySuppressEnumerator` |
| `PVAL_VOID` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Void" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseValueType\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseValueType_t) | enum | differs |

