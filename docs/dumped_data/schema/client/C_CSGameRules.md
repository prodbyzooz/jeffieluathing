> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_CSGameRules"
navbar: dynamic
asidebar: hide
---
# C\_CSGameRules

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `20328 (0x4F68)`
- Size bytes: `20328`
- Parent: `C_TeamplayRules`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [C\_TeamplayRules](/cs2/dumped_data/schema/client/C_TeamplayRules) (class)
- [C\_MultiplayRules](/cs2/dumped_data/schema/client/C_MultiplayRules) (class)
- [C\_GameRules](/cs2/dumped_data/schema/client/C_GameRules) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bFreezePeriod` | [boolean](/cs2/api_reference/lua/base#boolean) | 64 (0x40) | - | - | - |
| `m_bWarmupPeriod` | [boolean](/cs2/api_reference/lua/base#boolean) | 65 (0x41) | - | - | - |
| `m_fWarmupPeriodEnd` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_fWarmupPeriodStart` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_bTerroristTimeOutActive` | [boolean](/cs2/api_reference/lua/base#boolean) | 76 (0x4C) | - | - | - |
| `m_bCTTimeOutActive` | [boolean](/cs2/api_reference/lua/base#boolean) | 77 (0x4D) | - | - | - |
| `m_flTerroristTimeOutRemaining` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_flCTTimeOutRemaining` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_nTerroristTimeOuts` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_nCTTimeOuts` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_bTechnicalTimeOut` | [boolean](/cs2/api_reference/lua/base#boolean) | 96 (0x60) | - | - | - |
| `m_bMatchWaitingForResume` | [boolean](/cs2/api_reference/lua/base#boolean) | 97 (0x61) | - | - | - |
| `m_iFreezeTime` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `m_iRoundTime` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_fMatchStartTime` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_fRoundStartTime` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_flRestartRoundTime` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_bGameRestart` | [boolean](/cs2/api_reference/lua/base#boolean) | 120 (0x78) | - | - | - |
| `m_flGameStartTime` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_timeUntilNextPhaseStarts` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_gamePhase` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_totalRoundsPlayed` | [number](/cs2/api_reference/lua/base#number) | 136 (0x88) | - | - | - |
| `m_nRoundsPlayedThisPhase` | [number](/cs2/api_reference/lua/base#number) | 140 (0x8C) | - | - | - |
| `m_nOvertimePlaying` | [number](/cs2/api_reference/lua/base#number) | 144 (0x90) | - | - | - |
| `m_iHostagesRemaining` | [number](/cs2/api_reference/lua/base#number) | 148 (0x94) | - | - | - |
| `m_bAnyHostageReached` | [boolean](/cs2/api_reference/lua/base#boolean) | 152 (0x98) | - | - | - |
| `m_bMapHasBombTarget` | [boolean](/cs2/api_reference/lua/base#boolean) | 153 (0x99) | - | - | - |
| `m_bMapHasRescueZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 154 (0x9A) | - | - | - |
| `m_bMapHasBuyZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 155 (0x9B) | - | - | - |
| `m_bIsQueuedMatchmaking` | [boolean](/cs2/api_reference/lua/base#boolean) | 156 (0x9C) | - | - | - |
| `m_nQueuedMatchmakingMode` | [number](/cs2/api_reference/lua/base#number) | 160 (0xA0) | - | - | - |
| `m_bIsValveDS` | [boolean](/cs2/api_reference/lua/base#boolean) | 164 (0xA4) | - | - | - |
| `m_bLogoMap` | [boolean](/cs2/api_reference/lua/base#boolean) | 165 (0xA5) | - | - | - |
| `m_bPlayAllStepSoundsOnServer` | [boolean](/cs2/api_reference/lua/base#boolean) | 166 (0xA6) | - | - | - |
| `m_iSpectatorSlotCount` | [number](/cs2/api_reference/lua/base#number) | 168 (0xA8) | - | - | - |
| `m_MatchDevice` | [number](/cs2/api_reference/lua/base#number) | 172 (0xAC) | - | - | - |
| `m_bHasMatchStarted` | [boolean](/cs2/api_reference/lua/base#boolean) | 176 (0xB0) | - | - | - |
| `m_nNextMapInMapgroup` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_szTournamentEventName` | [string](/cs2/api_reference/lua/base#string) | 184 (0xB8) | - | - | - |
| `m_szTournamentEventStage` | [string](/cs2/api_reference/lua/base#string) | 696 (0x02B8) | - | - | - |
| `m_szMatchStatTxt` | [string](/cs2/api_reference/lua/base#string) | 1208 (0x04B8) | - | - | - |
| `m_szTournamentPredictionsTxt` | [string](/cs2/api_reference/lua/base#string) | 1720 (0x06B8) | - | - | - |
| `m_nTournamentPredictionsPct` | [number](/cs2/api_reference/lua/base#number) | 2232 (0x08B8) | - | - | - |
| `m_flCMMItemDropRevealStartTime` | [number](/cs2/api_reference/lua/base#number) | 2236 (0x08BC) | - | - | - |
| `m_flCMMItemDropRevealEndTime` | [number](/cs2/api_reference/lua/base#number) | 2240 (0x08C0) | - | - | - |
| `m_bIsDroppingItems` | [boolean](/cs2/api_reference/lua/base#boolean) | 2244 (0x08C4) | - | - | - |
| `m_bIsQuestEligible` | [boolean](/cs2/api_reference/lua/base#boolean) | 2245 (0x08C5) | - | - | - |
| `m_bIsHltvActive` | [boolean](/cs2/api_reference/lua/base#boolean) | 2246 (0x08C6) | - | - | - |
| `m_bBombPlanted` | [boolean](/cs2/api_reference/lua/base#boolean) | 2247 (0x08C7) | - | - | - |
| `m_arrProhibitedItemIndices` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 100&gt; | 2248 (0x08C8) | - | - | - |
| `m_arrTournamentActiveCasterAccounts` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 2448 (0x0990) | - | - | - |
| `m_numBestOfMaps` | [number](/cs2/api_reference/lua/base#number) | 2464 (0x09A0) | - | - | - |
| `m_nHalloweenMaskListSeed` | [number](/cs2/api_reference/lua/base#number) | 2468 (0x09A4) | - | - | - |
| `m_bBombDropped` | [boolean](/cs2/api_reference/lua/base#boolean) | 2472 (0x09A8) | - | - | - |
| `m_iRoundWinStatus` | [number](/cs2/api_reference/lua/base#number) | 2476 (0x09AC) | - | - | - |
| `m_eRoundWinReason` | [number](/cs2/api_reference/lua/base#number) | 2480 (0x09B0) | - | - | - |
| `m_bTCantBuy` | [boolean](/cs2/api_reference/lua/base#boolean) | 2484 (0x09B4) | - | - | - |
| `m_bCTCantBuy` | [boolean](/cs2/api_reference/lua/base#boolean) | 2485 (0x09B5) | - | - | - |
| `m_iMatchStats_RoundResults` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 30&gt; | 2488 (0x09B8) | - | - | - |
| `m_iMatchStats_PlayersAlive_CT` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 30&gt; | 2608 (0x0A30) | - | - | - |
| `m_iMatchStats_PlayersAlive_T` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 30&gt; | 2728 (0x0AA8) | - | - | - |
| `m_TeamRespawnWaveTimes` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 32&gt; | 2848 (0x0B20) | - | - | - |
| `m_nActiveMutators` | [number](/cs2/api_reference/lua/base#number) | 2976 (0x0BA0) | - | - | - |
| `m_flNextRespawnWave` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 32&gt; | 2980 (0x0BA4) | - | - | - |
| `m_vMinimapMins` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 3108 (0x0C24) | - | - | - |
| `m_vMinimapMaxs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 3120 (0x0C30) | - | - | - |
| `m_MinimapVerticalSectionHeights` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 8&gt; | 3132 (0x0C3C) | - | - | - |
| `m_ullLocalMatchID` | [integer](/cs2/api_reference/lua/base#integer) | 3168 (0x0C60) | - | - | - |
| `m_nEndMatchMapGroupVoteTypes` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 10&gt; | 3176 (0x0C68) | - | - | - |
| `m_nEndMatchMapGroupVoteOptions` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 10&gt; | 3216 (0x0C90) | - | - | - |
| `m_nEndMatchMapVoteWinner` | [number](/cs2/api_reference/lua/base#number) | 3256 (0x0CB8) | - | - | - |
| `m_iNumConsecutiveCTLoses` | [number](/cs2/api_reference/lua/base#number) | 3260 (0x0CBC) | - | - | - |
| `m_iNumConsecutiveTerroristLoses` | [number](/cs2/api_reference/lua/base#number) | 3264 (0x0CC0) | - | - | - |
| `m_nMatchAbortedEarlyReason` | [number](/cs2/api_reference/lua/base#number) | 3456 (0x0D80) | - | - | - |
| `m_bHasTriggeredRoundStartMusic` | [boolean](/cs2/api_reference/lua/base#boolean) | 3460 (0x0D84) | - | - | - |
| `m_bSwitchingTeamsAtRoundReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 3461 (0x0D85) | - | - | - |
| `m_pGameModeRules` | [CCSGameModeRules](/cs2/dumped_data/schema/client/CCSGameModeRules)? | 3488 (0x0DA0) | - | - | - |
| `m_RetakeRules` | [C\_RetakeGameRules](/cs2/dumped_data/schema/client/C_RetakeGameRules) | 3496 (0x0DA8) | - | - | - |
| `m_nMatchEndCount` | [number](/cs2/api_reference/lua/base#number) | 3840 (0x0F00) | - | - | - |
| `m_nTTeamIntroVariant` | [number](/cs2/api_reference/lua/base#number) | 3844 (0x0F04) | - | - | - |
| `m_nCTTeamIntroVariant` | [number](/cs2/api_reference/lua/base#number) | 3848 (0x0F08) | - | - | - |
| `m_bTeamIntroPeriod` | [boolean](/cs2/api_reference/lua/base#boolean) | 3852 (0x0F0C) | - | - | - |
| `m_iRoundEndWinnerTeam` | [number](/cs2/api_reference/lua/base#number) | 3856 (0x0F10) | - | - | - |
| `m_eRoundEndReason` | [number](/cs2/api_reference/lua/base#number) | 3860 (0x0F14) | - | - | - |
| `m_bRoundEndShowTimerDefend` | [boolean](/cs2/api_reference/lua/base#boolean) | 3864 (0x0F18) | - | - | - |
| `m_iRoundEndTimerTime` | [number](/cs2/api_reference/lua/base#number) | 3868 (0x0F1C) | - | - | - |
| `m_sRoundEndFunFactToken` | [string](/cs2/api_reference/lua/base#string) | 3872 (0x0F20) | - | - | - |
| `m_iRoundEndFunFactPlayerSlot` | [value.View](/cs2/api_reference/engine/value#valueview) | 3880 (0x0F28) | - | - | - |
| `m_iRoundEndFunFactData1` | [number](/cs2/api_reference/lua/base#number) | 3884 (0x0F2C) | - | - | - |
| `m_iRoundEndFunFactData2` | [number](/cs2/api_reference/lua/base#number) | 3888 (0x0F30) | - | - | - |
| `m_iRoundEndFunFactData3` | [number](/cs2/api_reference/lua/base#number) | 3892 (0x0F34) | - | - | - |
| `m_sRoundEndMessage` | [string](/cs2/api_reference/lua/base#string) | 3896 (0x0F38) | - | - | - |
| `m_iRoundEndPlayerCount` | [number](/cs2/api_reference/lua/base#number) | 3904 (0x0F40) | - | - | - |
| `m_bRoundEndNoMusic` | [boolean](/cs2/api_reference/lua/base#boolean) | 3908 (0x0F44) | - | - | - |
| `m_iRoundEndLegacy` | [number](/cs2/api_reference/lua/base#number) | 3912 (0x0F48) | - | - | - |
| `m_nRoundEndCount` | [number](/cs2/api_reference/lua/base#number) | 3916 (0x0F4C) | - | - | - |
| `m_iRoundStartRoundNumber` | [number](/cs2/api_reference/lua/base#number) | 3920 (0x0F50) | - | - | - |
| `m_nRoundStartCount` | [number](/cs2/api_reference/lua/base#number) | 3924 (0x0F54) | - | - | - |
| `m_flLastPerfSampleTime` | [number](/cs2/api_reference/lua/base#number) | 20320 (0x4F60) | - | - | - |

## Inherited Fields From C\_GameRules

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_nTotalPausedTicks` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_nPauseStartTick` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_bGamePaused` | [boolean](/cs2/api_reference/lua/base#boolean) | 56 (0x38) | - | - | - |

## Inherited Fields From C\_MultiplayRules

No fields.

## Inherited Fields From C\_TeamplayRules

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSGameRulesProxy](/cs2/dumped_data/schema/client/C_CSGameRulesProxy) | `m_pGameRules` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSGameRules](/cs2/dumped_data/schema/server/CCSGameRules) | class | - |

