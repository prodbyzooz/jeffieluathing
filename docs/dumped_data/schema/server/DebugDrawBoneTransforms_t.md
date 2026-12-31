> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DebugDrawBoneTransforms_t"
navbar: dynamic
asidebar: hide
---
# DebugDrawBoneTransforms\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `4144 (0x1030)`
- Size bytes: `4144`
- Parent: `DebugSnapshotBaseStructuredData_t`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Bone Transforms"

## Inheritance

- [DebugSnapshotBaseStructuredData\_t](/cs2/dumped_data/schema/server/DebugSnapshotBaseStructuredData_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `vecBones` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransform](/cs2/api_reference/mathlib/transform#ctransform)&gt; | 16 (0x10) | - | - | - |

## Inherited Fields From DebugSnapshotBaseStructuredData\_t

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [DebugDrawBoneTransforms\_t](/deadlock/dumped_data/schema/server/DebugDrawBoneTransforms_t) | class | differs |

