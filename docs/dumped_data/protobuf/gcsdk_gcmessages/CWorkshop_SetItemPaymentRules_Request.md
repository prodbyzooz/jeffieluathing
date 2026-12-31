> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CWorkshop_SetItemPaymentRules_Request"
navbar: dynamic
asidebar: hide
---
# CWorkshop\_SetItemPaymentRules\_Request

Protobuf message in module `gcsdk_gcmessages`.

## Summary

- Kind: `message`
- Module: `gcsdk_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `appid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `gameitemid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `associated_workshop_files` | [CWorkshop\_SetItemPaymentRules\_Request\_WorkshopItemPaymentRule](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CWorkshop_SetItemPaymentRules_Request_WorkshopItemPaymentRule)\[\] | - | - | - | - |
| `partner_accounts` | [CWorkshop\_SetItemPaymentRules\_Request\_PartnerItemPaymentRule](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CWorkshop_SetItemPaymentRules_Request_PartnerItemPaymentRule)\[\] | - | - | - | - |
| `validate_only` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `make_workshop_files_subscribable` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `associated_workshop_file_for_direct_payments` | [CWorkshop\_SetItemPaymentRules\_Request\_WorkshopDirectPaymentRule](/cs2/dumped_data/protobuf/gcsdk_gcmessages/CWorkshop_SetItemPaymentRules_Request_WorkshopDirectPaymentRule)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gcsdk\_gcmessages | [CWorkshop\_SetItemPaymentRules\_Request](/deadlock/dumped_data/protobuf/gcsdk_gcmessages/CWorkshop_SetItemPaymentRules_Request) | class | differs |

