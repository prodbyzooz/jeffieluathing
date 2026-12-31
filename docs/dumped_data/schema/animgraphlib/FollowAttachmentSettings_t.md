> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FollowAttachmentSettings_t"
navbar: dynamic
asidebar: hide
---
# FollowAttachmentSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_attachment` | [CAnimAttachment](/cs2/dumped_data/schema/modellib/CAnimAttachment) | 0 (0x00) | - | - | - |
| `m_boneIndex` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_attachmentHandle` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_bMatchTranslation` | [boolean](/cs2/api_reference/lua/base#boolean) | 133 (0x85) | - | - | - |
| `m_bMatchRotation` | [boolean](/cs2/api_reference/lua/base#boolean) | 134 (0x86) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFollowAttachmentUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFollowAttachmentUpdateNode) | `m_opFixedData` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [FollowAttachmentSettings\_t](/deadlock/dumped_data/schema/animgraphlib/FollowAttachmentSettings_t) | class | differs |

