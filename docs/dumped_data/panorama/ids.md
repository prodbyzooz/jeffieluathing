> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: Panel ids
icon: list
---

# <ApiPageIcon icon="list" />Panel ids

## panorama.ids<ApiTag label="object type" />

Panels that own a JavaScript context, by id, as the game had them when the docs were dumped: 231
ids. `panorama.ids.<Id>` returns the panel's object, typed by its panel type, whose page lists the
members, or nil while no panel has the id. An id names one panel and a type a class of panels; where an
id spells a type's name without being a panel of that type, its note says which id is. Panels the client
creates itself and ids minted per instance are left out, and any other live panel's id resolves at
runtime too, untyped.

<ApiMembers>
  <ApiMember kind="prop" name="panorama.ids.AAModeDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.AOProxyDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.AspectRatioEnumDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.AudioSettings" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.AutoBuyBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.Avatar" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.BombBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.BoostBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.BotDifficultyDropdownDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.BuyMenu" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOBuyMenu&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOBuyMenu#panoramapanelscsgobuymenu&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.BuyMenuBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.BuyMenuMoney" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOMoneyPanel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOMoneyPanel#panoramapanelscsgomoneypanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.CSGOCustomHuds" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.CSGOGlobalPanels" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.CSGOHud" summary="not a `CSGOHud` panel, that type is at `panorama.ids.Hud`" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.CSGOLoadingScreen" summary="not a `CSGOLoadingScreen` panel, that type is at `panorama.ids.LoadingScreen`" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.CSGOMainMenu" summary="not a `CSGOMainMenu` panel, that type is at `panorama.ids.MainMenu`" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.CSGOPopups" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.CSMQualityLevelDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ChatInputIMEControls" summary="paneltype `TextEntryIMEControls` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ChatMessageBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ChatTextEntryBoxIMEControls" summary="paneltype `TextEntryIMEControls` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ChatwheelBinder1" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ChatwheelBinder2" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ChatwheelBinder3" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ClutchKey" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.CmdRadioBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.CommonRadioBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ConsoleBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ConsoleInputIMEControls" summary="paneltype `TextEntryIMEControls` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.Contents" summary="paneltype `TooltipContents` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.CrosshairEditorPreview" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOCrosshairPreview&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOCrosshairPreview#panoramapanelscsgocrosshairpreview&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.CrosshairSettings" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.CycleGrenadesBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.DatacenterPingThresholdSlider" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.DecGrenadeBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.DeviceConfigurationEnumDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.DisplayEnumDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.DisplayModeEnumDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.DropWeaponBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.DuckBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.DynamicShadowsDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.EmbeddedHudWeaponSelection" summary="paneltype `CSGOHudWeaponSelection` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.EndOfMatch" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOEndOfMatch&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOEndOfMatch#panoramapanelscsgoendofmatch&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.EngineConsole" summary="paneltype `EngineConsole` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.FPSMax" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.FPSMaxUI" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.FSRDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.FilteringModeDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.FireBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.FlashBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.FriendLeaderboards" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.GSyncDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.GameModeAlert" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.GameSettings" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.GlobalPopups" summary="paneltype `CSGOGlobalPopups` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.GraffitiBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HDRDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HEGrenadeBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HeadphoneEQEnumDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.Hud" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOHud&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOHud#panoramapanelscsgohud&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudAlerts" summary="paneltype `CSGOHudAlerts` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudAutoDisconnect" summary="paneltype `CSGOHudAutoDisconnect` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudChat" summary="paneltype `CSGOHudChat` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudCompass" summary="paneltype `CSGOCompassPanel` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudDMBonusPanel" summary="paneltype `CSGOHudDMBonusPanel` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudDamageIndicator" summary="paneltype `CSGOHudDamageIndicator` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudDeathNotice" summary="paneltype `CSGOHudDeathNotice` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudDeathPanel" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOHudDeathPanel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOHudDeathPanel#panoramapanelscsgohuddeathpanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudDemoController" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOHudDemoController&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOHudDemoController#panoramapanelscsgohuddemocontroller&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudGameIcons" summary="paneltype `CSGOHudGameIcons` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudHealthBars" summary="paneltype `CSGOHudHealthBars` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudHighlightClip" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Movie&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Movie#panoramapanelsmovie&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudInstructor" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOHudInstructor&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOHudInstructor#panoramapanelscsgohudinstructor&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudMissionPanel" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudMoney" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOMoneyPanel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOMoneyPanel#panoramapanelscsgomoneypanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudMutatorsPanel" summary="paneltype `CSGOHudMutatorsPanel` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudProgressBar" summary="paneltype `CSGOHudProgressBar` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudRadar" summary="paneltype `CSGOHudRadar` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudRadio" summary="paneltype `CSGOHudRadio` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudRetake" summary="paneltype `CSGORetakePanel` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudReticle" summary="paneltype `CSGOHudReticle` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudRosettaSelector" summary="paneltype `CSGOHudRosettaSelector` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudTeamCounter" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOHudTeamCounter&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOHudTeamCounter#panoramapanelscsgohudteamcounter&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudVanityLoadout" summary="paneltype `VanityLoadoutPanel` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudVote" summary="paneltype `CSGOHudVote` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudWeaponSelection" summary="paneltype `CSGOHudWeaponSelection` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.HudWinPanel" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOHudWinPanel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOHudWinPanel#panoramapanelscsgohudwinpanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.InputDeviceConfigurationEnumDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.InspectWeaponBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.IntroMovie" summary="paneltype `CSGOIntroMovie` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.IntroMoviePlayer" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Movie&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Movie#panoramapanelsmovie&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.InvDispBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.InvSortDropdownDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.JoinPanelParent" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.JsFriendsList" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.JsHudLegendPanel" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.JsLeftColumn" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.JsPlay" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.JsRightColumn" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.JsSettings" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.JumpBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.KeybdMouseSettings" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.KnifeBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.LastWeaponUsedBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.LoadingScreen" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOLoadingScreen&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOLoadingScreen#panoramapanelscsgoloadingscreen&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MagModeDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MagnificationSlider" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MainMenu" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOMainMenu&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOMainMenu#panoramapanelscsgomainmenu&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MainMenuInvAlert" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MainMenuPlayAlert" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MainMenuSettingsAlert" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MainMenuStoreAlert" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MainMenuWatchAlert" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MapDraft" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MapOverview" summary="paneltype `CSGOMapOverview` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MatchStakes" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MatchStatusContainer" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MatchmakingReconnectPanel" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ModelTextureDetailDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MolotovBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MovBkBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MovFwdBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MovLeftBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.MovRightBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.PanoramaEngineConsole" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ParallaxDetailDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ParticleDetailDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.PartyChat" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOChat&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOChat#panoramapanelscsgochat&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.PermissionsSettings" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.PlayerContrastDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.PlayerPingBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.PopupManager" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOPopupManager&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOPopupManager#panoramapanelscsgopopupmanager&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.PresetsDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.PrimWpnBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.QuickBuyGear" summary="paneltype `CCSGOQuickBuyRadial` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.QuickBuyGrenades" summary="paneltype `CCSGOQuickBuyRadial` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.QuickBuyMidTier" summary="paneltype `CCSGOQuickBuyRadial` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.QuickBuyPistols" summary="paneltype `CCSGOQuickBuyRadial` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.QuickBuyRifles" summary="paneltype `CCSGOQuickBuyRadial` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.QuickGrenadesRadial" summary="paneltype `CCSGOQuickGrenadesRadial` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.QuickInventory" summary="paneltype `CSGOQuickInventory` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.QuickUtilityItemRadial" summary="paneltype `CCSGOQuickUtilityItemRadial` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.RadialRadio" summary="paneltype `CSGORadialRadio` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.RadialRadioSettingsSearchTextIMEControls" summary="paneltype `TextEntryIMEControls` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.RadialWepMenuBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.RebuyBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ReflexDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.RefreshEnumDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ReloadBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ReportRadioMessageBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ResolutionEnumDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.RetakeLoadout" summary="paneltype `CSGORetakeLoadout` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ScoreBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ScoreboardOwner" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOScoreboardOwner&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOScoreboardOwner#panoramapanelscsgoscoreboardowner&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ScoreboardPanel" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOScoreboard&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOScoreboard#panoramapanelscsgoscoreboard&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.SecFireBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.SecWpnBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.SelLastWeaponBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.SelPrevWeaponBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ShaderDetailDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ShowTeamEquipmentBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.SmkGrenadeBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.Status" summary="paneltype `CSGOHudVoiceStatus` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.StdRadioBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.SwitchHandednessBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.TabNewAlert" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.TeamBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.TeamIntroMenu" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOTeamIntroMenu&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOTeamIntroMenu#panoramapanelscsgoteamintromenu&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.TeamMessageBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.TeamSelectMenu" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOTeamSelectMenu&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOTeamSelectMenu#panoramapanelscsgoteamselectmenu&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.TextTooltip" summary="paneltype `TooltipText` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ToggleOpenMic" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ToggleRadarScale" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.TournamentStageDropdownDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.TournamentTeamDropdownDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.UseBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.UtilityBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.VSyncDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ValueIMEControls" summary="paneltype `TextEntryIMEControls` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.VanityHighlightClip" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Movie&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Movie#panoramapanelsmovie&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.VideoSettings" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.VoiceBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.VoiceEnableDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.VoteBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.WalkBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.WorkshopSearchTextEntryIMEControls" summary="paneltype `TextEntryIMEControls` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairClassicSplitDist" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairClassicSplitInnerAlpha" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairClassicSplitOuterAlpha" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairClassicSplitRatio" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairGrenadeDecoy" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairGrenadeExplosive" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairGrenadeFire" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairGrenadeFlash" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairGrenadeSmoke" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairIronsightScale" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairSniperThickness" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairStaticQuadSplitRatio" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.XhairStyleDropdownDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.ZeusBinder" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsKeyBinder&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsKeyBinder#panoramapanelscsgosettingskeybinder&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;action-binding-glyph&#x22;]" summary="paneltype `CCSGOSteamInputAction` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;action-binding-glyph-slots&#x22;]" summary="paneltype `CCSGOSteamInputAction` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;buymenu-info-money&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOMoneyPanel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOMoneyPanel#panoramapanelscsgomoneypanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-friendslist-broadcast-toggle&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-friendslist-counter&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-friendslist-section-broadcast-icon&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-mainmenu-license-panel&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-mainmenu-major-tile-panel&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-mainmenu-mini-store-panel&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-mainmenu-mission-panel&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-mainmenu-rush-tile-panel&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-mainmenu-stream-panel&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-mainmenu-xpshop-tile-panel&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-pausemenu-mission-panel&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-play-menu-pausemenu-annotations-dropdownDropDownMenu&#x22;]" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-play-menu-practicesettings-annotations&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-play-menu-practicesettings-annotations-dropdownDropDownMenu&#x22;]" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-play-menu-practicesettings-grenades&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-play-menu-practicesettings-infammo&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-play-menu-practicesettings-infwarmup&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-player-vanity-info-0&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Button&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Button#panoramapanelsbutton&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-playmenu-mission-panel&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids[&#x22;id-vanityloadout-inspect&#x22;]" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.brightness" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.enableconsoledropdownDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.enableconsoledropdowncmdlineDropDownMenu" summary="paneltype `DropDownMenu` (not registered for JavaScript, typed as `Panel`)" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Panel&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Panel#panoramapanelspanel&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.jsHonorIcon" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOHonorIcon&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOHonorIcon#panoramapanelscsgohonoricon&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.jsHudHealthArmorAmmoMore" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOHudHealthAmmoCenter&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOHudHealthAmmoCenter#panoramapanelscsgohudhealthammocenter&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.jsRatingEmblem" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.Frame&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/Frame#panoramapanelsframe&#x22;}]]" />

  <ApiMember kind="prop" name="panorama.ids.mousesensitivity" ret="[[{&#x22;s&#x22;:&#x22;panorama.panels.CSGOSettingsSlider&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/dumped_data/panorama/panels/CSGOSettingsSlider#panoramapanelscsgosettingsslider&#x22;}]]" />
</ApiMembers>
