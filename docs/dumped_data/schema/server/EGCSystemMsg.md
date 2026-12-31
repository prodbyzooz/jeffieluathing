> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EGCSystemMsg"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EGCSystemMsg

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 539

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `k_EGCMsgInvalid` | `0` | `0x00` | - |
| `k_EGCMsgMulti` | `1` | `0x01` | - |
| `k_EGCMsgGenericReply` | `10` | `0x0A` | - |
| `k_EGCMsgSystemBase` | `50` | `0x32` | - |
| `k_EGCMsgAchievementAwarded` | `51` | `0x33` | - |
| `k_EGCMsgConCommand` | `52` | `0x34` | - |
| `k_EGCMsgStartPlaying` | `53` | `0x35` | - |
| `k_EGCMsgStopPlaying` | `54` | `0x36` | - |
| `k_EGCMsgStartGameserver` | `55` | `0x37` | - |
| `k_EGCMsgStopGameserver` | `56` | `0x38` | - |
| `k_EGCMsgWGRequest` | `57` | `0x39` | - |
| `k_EGCMsgWGResponse` | `58` | `0x3A` | - |
| `k_EGCMsgGetUserGameStatsSchema` | `59` | `0x3B` | - |
| `k_EGCMsgGetUserGameStatsSchemaResponse` | `60` | `0x3C` | - |
| `k_EGCMsgGetUserStatsDEPRECATED` | `61` | `0x3D` | - |
| `k_EGCMsgGetUserStatsResponse` | `62` | `0x3E` | - |
| `k_EGCMsgAppInfoUpdated` | `63` | `0x3F` | - |
| `k_EGCMsgValidateSession` | `64` | `0x40` | - |
| `k_EGCMsgValidateSessionResponse` | `65` | `0x41` | - |
| `k_EGCMsgLookupAccountFromInput` | `66` | `0x42` | - |
| `k_EGCMsgSendHTTPRequest` | `67` | `0x43` | - |
| `k_EGCMsgSendHTTPRequestResponse` | `68` | `0x44` | - |
| `k_EGCMsgPreTestSetup_DEPRECATED` | `69` | `0x45` | - |
| `k_EGCMsgRecordSupportAction` | `70` | `0x46` | - |
| `k_EGCMsgGetAccountDetails_DEPRECATED` | `71` | `0x47` | - |
| `k_EGCMsgReceiveInterAppMessage` | `73` | `0x49` | - |
| `k_EGCMsgFindAccounts` | `74` | `0x4A` | - |
| `k_EGCMsgPostAlert` | `75` | `0x4B` | - |
| `k_EGCMsgGetLicenses` | `76` | `0x4C` | - |
| `k_EGCMsgGetUserStats` | `77` | `0x4D` | - |
| `k_EGCMsgGetCommands` | `78` | `0x4E` | - |
| `k_EGCMsgGetCommandsResponse` | `79` | `0x4F` | - |
| `k_EGCMsgAddFreeLicense` | `80` | `0x50` | - |
| `k_EGCMsgAddFreeLicenseResponse` | `81` | `0x51` | - |
| `k_EGCMsgGetIPLocation` | `82` | `0x52` | - |
| `k_EGCMsgGetIPLocationResponse` | `83` | `0x53` | - |
| `k_EGCMsgSystemStatsSchema` | `84` | `0x54` | - |
| `k_EGCMsgGetSystemStats` | `85` | `0x55` | - |
| `k_EGCMsgGetSystemStatsResponse` | `86` | `0x56` | - |
| `k_EGCMsgSendEmail` | `87` | `0x57` | - |
| `k_EGCMsgSendEmailResponse` | `88` | `0x58` | - |
| `k_EGCMsgGetEmailTemplate` | `89` | `0x59` | - |
| `k_EGCMsgGetEmailTemplateResponse` | `90` | `0x5A` | - |
| `k_EGCMsgGrantGuestPass` | `91` | `0x5B` | - |
| `k_EGCMsgGrantGuestPassResponse` | `92` | `0x5C` | - |
| `k_EGCMsgGetAccountDetails` | `93` | `0x5D` | - |
| `k_EGCMsgGetAccountDetailsResponse` | `94` | `0x5E` | - |
| `k_EGCMsgGetPersonaNames` | `95` | `0x5F` | - |
| `k_EGCMsgGetPersonaNamesResponse` | `96` | `0x60` | - |
| `k_EGCMsgMultiplexMsg` | `97` | `0x61` | - |
| `k_EGCMsgMultiplexMsgResponse` | `98` | `0x62` | - |
| `k_EGCMsgWebAPIRegisterInterfaces` | `101` | `0x65` | - |
| `k_EGCMsgWebAPIJobRequest` | `102` | `0x66` | - |
| `k_EGCMsgWebAPIJobRequestHttpResponse` | `104` | `0x68` | - |
| `k_EGCMsgWebAPIJobRequestForwardResponse` | `105` | `0x69` | - |
| `k_EGCMsgMemCachedGet` | `200` | `0xC8` | - |
| `k_EGCMsgMemCachedGetResponse` | `201` | `0xC9` | - |
| `k_EGCMsgMemCachedSet` | `202` | `0xCA` | - |
| `k_EGCMsgMemCachedDelete` | `203` | `0xCB` | - |
| `k_EGCMsgMemCachedStats` | `204` | `0xCC` | - |
| `k_EGCMsgMemCachedStatsResponse` | `205` | `0xCD` | - |
| `k_EGCMsgMasterSetDirectory` | `220` | `0xDC` | - |
| `k_EGCMsgMasterSetDirectoryResponse` | `221` | `0xDD` | - |
| `k_EGCMsgMasterSetWebAPIRouting` | `222` | `0xDE` | - |
| `k_EGCMsgMasterSetWebAPIRoutingResponse` | `223` | `0xDF` | - |
| `k_EGCMsgMasterSetClientMsgRouting` | `224` | `0xE0` | - |
| `k_EGCMsgMasterSetClientMsgRoutingResponse` | `225` | `0xE1` | - |
| `k_EGCMsgSetOptions` | `226` | `0xE2` | - |
| `k_EGCMsgSetOptionsResponse` | `227` | `0xE3` | - |
| `k_EGCMsgSystemBase2` | `500` | `0x01F4` | - |
| `k_EGCMsgGetPurchaseTrustStatus` | `501` | `0x01F5` | - |
| `k_EGCMsgGetPurchaseTrustStatusResponse` | `502` | `0x01F6` | - |
| `k_EGCMsgUpdateSession` | `503` | `0x01F7` | - |
| `k_EGCMsgGCAccountVacStatusChange` | `504` | `0x01F8` | - |
| `k_EGCMsgCheckFriendship` | `505` | `0x01F9` | - |
| `k_EGCMsgCheckFriendshipResponse` | `506` | `0x01FA` | - |
| `k_EGCMsgGetPartnerAccountLink` | `507` | `0x01FB` | - |
| `k_EGCMsgGetPartnerAccountLinkResponse` | `508` | `0x01FC` | - |
| `k_EGCMsgDPPartnerMicroTxns` | `512` | `0x0200` | - |
| `k_EGCMsgDPPartnerMicroTxnsResponse` | `513` | `0x0201` | - |
| `k_EGCMsgVacVerificationChange` | `518` | `0x0206` | - |
| `k_EGCMsgAccountPhoneNumberChange` | `519` | `0x0207` | - |
| `k_EGCMsgInviteUserToLobby` | `523` | `0x020B` | - |
| `k_EGCMsgGetGamePersonalDataCategoriesRequest` | `524` | `0x020C` | - |
| `k_EGCMsgGetGamePersonalDataCategoriesResponse` | `525` | `0x020D` | - |
| `k_EGCMsgGetGamePersonalDataEntriesRequest` | `526` | `0x020E` | - |
| `k_EGCMsgGetGamePersonalDataEntriesResponse` | `527` | `0x020F` | - |
| `k_EGCMsgTerminateGamePersonalDataEntriesRequest` | `528` | `0x0210` | - |
| `k_EGCMsgTerminateGamePersonalDataEntriesResponse` | `529` | `0x0211` | - |
| `k_EGCMsgRecurringSubscriptionStatusChange` | `530` | `0x0212` | - |
| `k_EGCMsgDirectServiceMethod` | `531` | `0x0213` | - |
| `k_EGCMsgDirectServiceMethodResponse` | `532` | `0x0214` | - |
| `k_EGCMsgAppCheersReceived` | `533` | `0x0215` | - |
| `k_EGCMsgAppCheersGetAllowedTypes` | `534` | `0x0216` | - |
| `k_EGCMsgAppCheersGetAllowedTypesResponse` | `535` | `0x0217` | - |
| `k_EGCMsgReportMetrics` | `536` | `0x0218` | - |
| `k_EGCMsgReportMetricsResponse` | `537` | `0x0219` | - |
| `k_EGCMsgGetClanDetails` | `538` | `0x021A` | - |
| `k_EGCMsgGetClanDetailsResponse` | `539` | `0x021B` | - |

