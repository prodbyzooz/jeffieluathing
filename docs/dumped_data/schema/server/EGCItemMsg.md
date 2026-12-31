> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EGCItemMsg"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EGCItemMsg

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 1000
- `Max`: 2536

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `k_EMsgGCBase` | `1000` | `0x03E8` | - |
| `k_EMsgGCSetItemPosition` | `1001` | `0x03E9` | - |
| `k_EMsgGCCraft` | `1002` | `0x03EA` | - |
| `k_EMsgGCCraftResponse` | `1003` | `0x03EB` | - |
| `k_EMsgGCDelete` | `1004` | `0x03EC` | - |
| `k_EMsgGCVerifyCacheSubscription_DEPRECATED` | `1005` | `0x03ED` | - |
| `k_EMsgGCNameItem` | `1006` | `0x03EE` | - |
| `k_EMsgGCUnlockCrate_DEPRECATED` | `1007` | `0x03EF` | - |
| `k_EMsgGCUnlockCrateResponse` | `1008` | `0x03F0` | - |
| `k_EMsgGCPaintItem_DEPRECATED` | `1009` | `0x03F1` | - |
| `k_EMsgGCPaintItemResponse_DEPRECATED` | `1010` | `0x03F2` | - |
| `k_EMsgGCGoldenWrenchBroadcast_DEPRECATED` | `1011` | `0x03F3` | - |
| `k_EMsgGCMOTDRequest_DEPRECATED` | `1012` | `0x03F4` | - |
| `k_EMsgGCMOTDRequestResponse_DEPRECATED` | `1013` | `0x03F5` | - |
| `k_EMsgGCAddItemToSocket_DEPRECATED` | `1014` | `0x03F6` | - |
| `k_EMsgGCAddItemToSocketResponse_DEPRECATED` | `1015` | `0x03F7` | - |
| `k_EMsgGCAddSocketToBaseItem_DEPRECATED` | `1016` | `0x03F8` | - |
| `k_EMsgGCAddSocketToItem_DEPRECATED` | `1017` | `0x03F9` | - |
| `k_EMsgGCAddSocketToItemResponse_DEPRECATED` | `1018` | `0x03FA` | - |
| `k_EMsgGCNameBaseItem` | `1019` | `0x03FB` | - |
| `k_EMsgGCNameBaseItemResponse` | `1020` | `0x03FC` | - |
| `k_EMsgGCRemoveSocketItem_DEPRECATED` | `1021` | `0x03FD` | - |
| `k_EMsgGCRemoveSocketItemResponse_DEPRECATED` | `1022` | `0x03FE` | - |
| `k_EMsgGCCustomizeItemTexture_DEPRECATED` | `1023` | `0x03FF` | - |
| `k_EMsgGCCustomizeItemTextureResponse_DEPRECATED` | `1024` | `0x0400` | - |
| `k_EMsgGCUseItemRequest` | `1025` | `0x0401` | - |
| `k_EMsgGCUseItemResponse` | `1026` | `0x0402` | - |
| `k_EMsgGCGiftedItems_DEPRECATED` | `1027` | `0x0403` | - |
| `k_EMsgGCRemoveItemName` | `1030` | `0x0406` | - |
| `k_EMsgGCRemoveItemPaint_DEPRECATED` | `1031` | `0x0407` | - |
| `k_EMsgGCGiftWrapItem_DEPRECATED` | `1032` | `0x0408` | - |
| `k_EMsgGCGiftWrapItemResponse_DEPRECATED` | `1033` | `0x0409` | - |
| `k_EMsgGCDeliverGift_DEPRECATED` | `1034` | `0x040A` | - |
| `k_EMsgGCDeliverGiftResponseGiver_DEPRECATED` | `1035` | `0x040B` | - |
| `k_EMsgGCDeliverGiftResponseReceiver_DEPRECATED` | `1036` | `0x040C` | - |
| `k_EMsgGCUnwrapGiftRequest_DEPRECATED` | `1037` | `0x040D` | - |
| `k_EMsgGCUnwrapGiftResponse_DEPRECATED` | `1038` | `0x040E` | - |
| `k_EMsgGCSetItemStyle_DEPRECATED` | `1039` | `0x040F` | - |
| `k_EMsgGCUsedClaimCodeItem_DEPRECATED` | `1040` | `0x0410` | - |
| `k_EMsgGCSortItems` | `1041` | `0x0411` | - |
| `k_EMsgGC_RevolvingLootList_DEPRECATED` | `1042` | `0x0412` | - |
| `k_EMsgGCLookupAccount_DEPRECATED` | `1043` | `0x0413` | - |
| `k_EMsgGCLookupAccountResponse_DEPRECATED` | `1044` | `0x0414` | - |
| `k_EMsgGCLookupAccountName_DEPRECATED` | `1045` | `0x0415` | - |
| `k_EMsgGCLookupAccountNameResponse_DEPRECATED` | `1046` | `0x0416` | - |
| `k_EMsgGCUpdateItemSchema` | `1049` | `0x0419` | - |
| `k_EMsgGCRemoveCustomTexture_DEPRECATED` | `1051` | `0x041B` | - |
| `k_EMsgGCRemoveCustomTextureResponse_DEPRECATED` | `1052` | `0x041C` | - |
| `k_EMsgGCRemoveMakersMark_DEPRECATED` | `1053` | `0x041D` | - |
| `k_EMsgGCRemoveMakersMarkResponse_DEPRECATED` | `1054` | `0x041E` | - |
| `k_EMsgGCRemoveUniqueCraftIndex_DEPRECATED` | `1055` | `0x041F` | - |
| `k_EMsgGCRemoveUniqueCraftIndexResponse_DEPRECATED` | `1056` | `0x0420` | - |
| `k_EMsgGCSaxxyBroadcast` | `1057` | `0x0421` | - |
| `k_EMsgGCBackpackSortFinished` | `1058` | `0x0422` | - |
| `k_EMsgGCCollectItem_DEPRECATED` | `1061` | `0x0425` | - |
| `k_EMsgGCItemAcknowledged__DEPRECATED` | `1062` | `0x0426` | - |
| `k_EMsgGC_ReportAbuse` | `1065` | `0x0429` | - |
| `k_EMsgGC_ReportAbuseResponse` | `1066` | `0x042A` | - |
| `k_EMsgGCNameItemNotification` | `1068` | `0x042C` | - |
| `k_EMsgGCApplyConsumableEffects_DEPRECATED` | `1069` | `0x042D` | - |
| `k_EMsgGCConsumableExhausted` | `1070` | `0x042E` | - |
| `k_EMsgGCShowItemsPickedUp` | `1071` | `0x042F` | - |
| `k_EMsgGCClientDisplayNotification_DEPRECATED` | `1072` | `0x0430` | - |
| `k_EMsgGCApplyStrangePart_DEPRECATED` | `1073` | `0x0431` | - |
| `k_EMsgGC_IncrementKillCountAttribute` | `1074` | `0x0432` | - |
| `k_EMsgGC_IncrementKillCountResponse` | `1075` | `0x0433` | - |
| `k_EMsgGCApplyPennantUpgrade_DEPRECATED` | `1076` | `0x0434` | - |
| `k_EMsgGCSetItemPositions` | `1077` | `0x0435` | - |
| `k_EMsgGCApplyEggEssence_DEPRECATED` | `1078` | `0x0436` | - |
| `k_EMsgGCNameEggEssenceResponse_DEPRECATED` | `1079` | `0x0437` | - |
| `k_EMsgGCPaintKitItem_DEPRECATED` | `1080` | `0x0438` | - |
| `k_EMsgGCPaintKitBaseItem_DEPRECATED` | `1081` | `0x0439` | - |
| `k_EMsgGCPaintKitItemResponse_DEPRECATED` | `1082` | `0x043A` | - |
| `k_EMsgGCGiftedItems` | `1083` | `0x043B` | - |
| `k_EMsgGCUnlockItemStyle_DEPRECATED` | `1084` | `0x043C` | - |
| `k_EMsgGCUnlockItemStyleResponse_DEPRECATED` | `1085` | `0x043D` | - |
| `k_EMsgGCApplySticker` | `1086` | `0x043E` | - |
| `k_EMsgGCItemAcknowledged` | `1087` | `0x043F` | - |
| `k_EMsgGCStatTrakSwap` | `1088` | `0x0440` | - |
| `k_EMsgGCUserTrackTimePlayedConsecutively` | `1089` | `0x0441` | - |
| `k_EMsgGCItemCustomizationNotification` | `1090` | `0x0442` | - |
| `k_EMsgGCModifyItemAttribute` | `1091` | `0x0443` | - |
| `k_EMsgGCCasketItemAdd` | `1092` | `0x0444` | - |
| `k_EMsgGCCasketItemExtract` | `1093` | `0x0445` | - |
| `k_EMsgGCCasketItemLoadContents` | `1094` | `0x0446` | - |
| `k_EMsgGCServerBrowser_FavoriteServer_DEPRECATED` | `1601` | `0x0641` | - |
| `k_EMsgGCServerBrowser_BlacklistServer_DEPRECATED` | `1602` | `0x0642` | - |
| `k_EMsgGCServerRentalsBase_DEPRECATED` | `1700` | `0x06A4` | - |
| `k_EMsgGCItemPreviewCheckStatus_DEPRECATED` | `1701` | `0x06A5` | - |
| `k_EMsgGCItemPreviewStatusResponse_DEPRECATED` | `1702` | `0x06A6` | - |
| `k_EMsgGCItemPreviewRequest_DEPRECATED` | `1703` | `0x06A7` | - |
| `k_EMsgGCItemPreviewRequestResponse_DEPRECATED` | `1704` | `0x06A8` | - |
| `k_EMsgGCItemPreviewExpire_DEPRECATED` | `1705` | `0x06A9` | - |
| `k_EMsgGCItemPreviewExpireNotification_DEPRECATED` | `1706` | `0x06AA` | - |
| `k_EMsgGCItemPreviewItemBoughtNotification_DEPRECATED` | `1707` | `0x06AB` | - |
| `k_EMsgGCDev_NewItemRequest` | `2001` | `0x07D1` | - |
| `k_EMsgGCDev_NewItemRequestResponse` | `2002` | `0x07D2` | - |
| `k_EMsgGCDev_PaintKitDropItem_DEPRECATED` | `2003` | `0x07D3` | - |
| `k_EMsgGCDev_SchemaReservationRequest` | `2004` | `0x07D4` | - |
| `k_EMsgGCStoreGetUserData` | `2500` | `0x09C4` | - |
| `k_EMsgGCStoreGetUserDataResponse` | `2501` | `0x09C5` | - |
| `k_EMsgGCStorePurchaseInit_DEPRECATED` | `2502` | `0x09C6` | - |
| `k_EMsgGCStorePurchaseInitResponse_DEPRECATED` | `2503` | `0x09C7` | - |
| `k_EMsgGCStorePurchaseFinalize` | `2504` | `0x09C8` | - |
| `k_EMsgGCStorePurchaseFinalizeResponse` | `2505` | `0x09C9` | - |
| `k_EMsgGCStorePurchaseCancel` | `2506` | `0x09CA` | - |
| `k_EMsgGCStorePurchaseCancelResponse` | `2507` | `0x09CB` | - |
| `k_EMsgGCStorePurchaseQueryTxn_DEPRECATED` | `2508` | `0x09CC` | - |
| `k_EMsgGCStorePurchaseQueryTxnResponse_DEPRECATED` | `2509` | `0x09CD` | - |
| `k_EMsgGCStorePurchaseInit` | `2510` | `0x09CE` | - |
| `k_EMsgGCStorePurchaseInitResponse` | `2511` | `0x09CF` | - |
| `k_EMsgGCBannedWordListRequest` | `2512` | `0x09D0` | - |
| `k_EMsgGCBannedWordListResponse` | `2513` | `0x09D1` | - |
| `k_EMsgGCToGCBannedWordListBroadcast` | `2514` | `0x09D2` | - |
| `k_EMsgGCToGCBannedWordListUpdated` | `2515` | `0x09D3` | - |
| `k_EMsgGCToGCDirtySDOCache` | `2516` | `0x09D4` | - |
| `k_EMsgGCToGCDirtyMultipleSDOCache` | `2517` | `0x09D5` | - |
| `k_EMsgGCToGCUpdateSQLKeyValue` | `2518` | `0x09D6` | - |
| `k_EMsgGCToGCIsTrustedServer` | `2519` | `0x09D7` | - |
| `k_EMsgGCToGCIsTrustedServerResponse` | `2520` | `0x09D8` | - |
| `k_EMsgGCToGCBroadcastConsoleCommand` | `2521` | `0x09D9` | - |
| `k_EMsgGCServerVersionUpdated` | `2522` | `0x09DA` | - |
| `k_EMsgGCToGCWebAPIAccountChanged` | `2524` | `0x09DC` | - |
| `k_EMsgGCRequestAnnouncements` | `2525` | `0x09DD` | - |
| `k_EMsgGCRequestAnnouncementsResponse` | `2526` | `0x09DE` | - |
| `k_EMsgGCRequestPassportItemGrant` | `2527` | `0x09DF` | - |
| `k_EMsgGCClientVersionUpdated` | `2528` | `0x09E0` | - |
| `k_EMsgGCRecurringSubscriptionStatus` | `2530` | `0x09E2` | - |
| `k_EMsgGCAdjustEquipSlotsManual` | `2531` | `0x09E3` | - |
| `k_EMsgGCAdjustEquipSlotsShuffle` | `2532` | `0x09E4` | - |
| `k_EMsgGCOpenCrate` | `2534` | `0x09E6` | - |
| `k_EMsgGCAcknowledgeRentalExpiration` | `2535` | `0x09E7` | - |
| `k_EMsgGCVolatileItemLoadContents` | `2536` | `0x09E8` | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [EGCItemMsg](/deadlock/dumped_data/schema/server/EGCItemMsg) | enum | differs |

