> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ScriptInfo_t"
navbar: dynamic
asidebar: hide
---
# ScriptInfo\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_code` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_paramsModified` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle)&gt; | 8 (0x08) | - | - | - |
| `m_proxyReadParams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 32 (0x20) | - | - | - |
| `m_proxyWriteParams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 56 (0x38) | - | - | - |
| `m_eScriptType` | [AnimScriptType](/cs2/dumped_data/schema/animgraphlib/AnimScriptType) | 80 (0x50) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimScriptManager](/cs2/dumped_data/schema/animgraphlib/CAnimScriptManager) | `m_scriptInfo` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [ScriptInfo\_t](/deadlock/dumped_data/schema/animgraphlib/ScriptInfo_t) | class | differs |

