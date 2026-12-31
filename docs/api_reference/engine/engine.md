> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: Engine
icon: monitor
sidebar_position: 1
---

# <ApiPageIcon icon="monitor" />Engine

<ApiExposes data="[{&#x22;k&#x22;:&#x22;NAMESPACE&#x22;,&#x22;c&#x22;:&#x22;fn&#x22;,&#x22;s&#x22;:&#x22;engine&#x22;,&#x22;h&#x22;:&#x22;#engine-1&#x22;},{&#x22;k&#x22;:&#x22;OBJECT&#x22;,&#x22;c&#x22;:&#x22;method&#x22;,&#x22;s&#x22;:&#x22;engine.DisplayMode&#x22;,&#x22;h&#x22;:&#x22;#enginedisplaymode&#x22;}]" />

<Heading level={2} id="engine-1">
  engine

  <ApiTag label="global table" />
</Heading>

Returns information about the state of the engine.

<ApiMembers>
  <ApiMember kind="fn" name="engine.GetScreenSize" summary="Returns the current render width and height in pixels as a new `Vector2D`. Changing the returned vector does not change the engine state. The render size can be different from the size of the game window. Returns **nil** if the engine state is not available." args="" sig="[{&#x22;s&#x22;:&#x22;engine.GetScreenSize&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;Vector2D&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/vector2#vector2d&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;Vector2D&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/vector2#vector2d&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" nodiscard source="engine/engine/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/engine/engine.lua#L16" />

  <ApiMember kind="fn" name="engine.GetViewAngles" summary="Returns a copy of the current view angles of the engine." args="" sig="[{&#x22;s&#x22;:&#x22;engine.GetViewAngles&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;QAngle&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/angle#qangle&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;QAngle&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/angle#qangle&#x22;}]]" nodiscard source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L15">
    <ApiNotes>
      Changing this copy does not move the camera. To change the view angles, use
      `input.InputPollContext:GetViewAngles` and `input.InputPollContext:SetViewAngles` in the
      `events.input_poll` event. The value from `input.InputPollContext:GetViewAngles` includes
      input changes that are not applied yet. This function returns the angles that the engine
      has now.
    </ApiNotes>
  </ApiMember>

  <ApiMember kind="fn" name="engine.GetLevelName" summary="Returns the full name of the map that is loaded now. Returns nil if there is no network game client." args="" sig="[{&#x22;s&#x22;:&#x22;engine.GetLevelName&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" nodiscard source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L22" />

  <ApiMember kind="fn" name="engine.GetLevelNameShort" summary="Returns the short name of the map that is loaded now. Returns nil if there is no network game client." args="" sig="[{&#x22;s&#x22;:&#x22;engine.GetLevelNameShort&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" nodiscard source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L29" />

  <ApiMember kind="fn" name="engine.GetClientTick" summary="Returns the current client tick. Returns nil if there is no network game client." args="" sig="[{&#x22;s&#x22;:&#x22;engine.GetClientTick&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" nodiscard source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L35" />

  <ApiMember kind="fn" name="engine.GetServerTick" summary="Returns the current server tick. Returns nil if there is no network game client." args="" sig="[{&#x22;s&#x22;:&#x22;engine.GetServerTick&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" nodiscard source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L41" />

  <ApiMember kind="fn" name="engine.GetDisplayMode" summary="Returns the current display mode of the engine swap chain. Returns nil if the engine has no display mode." args="" sig="[{&#x22;s&#x22;:&#x22;engine.GetDisplayMode&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;engine.DisplayMode&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/engine/engine#enginedisplaymode&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;engine.DisplayMode&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/engine/engine#enginedisplaymode&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" nodiscard source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L64">
    <ApiNotes>
      Inside the `display_mode_changed` event, this function already returns the new mode.
    </ApiNotes>
  </ApiMember>
</ApiMembers>

## engine.DisplayMode<ApiTag label="object type" />

A display mode copied from the engine. The object stays valid after the function or callback
that created it returns. All fields are read-only.

<ApiMembers>
  <ApiMember kind="prop" name="engine.DisplayMode.back_buffer_count" summary="The number of back buffers." ret="[[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;}]]" source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L54" />

  <ApiMember kind="prop" name="engine.DisplayMode.height" summary="The height of the mode in pixels." ret="[[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;}]]" source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L49" />

  <ApiMember kind="prop" name="engine.DisplayMode.high_dpi" summary="Whether the mode is marked as high DPI." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L52" />

  <ApiMember kind="prop" name="engine.DisplayMode.multisample" summary="The MSAA sample count. The value is 0 when multisampling is off." ret="[[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;}]]" source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L55" />

  <ApiMember kind="prop" name="engine.DisplayMode.refresh_rate" summary="The refresh rate in Hz in fullscreen. The value is 0 when the mode uses the default rate, for example in a window." ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}]]" source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L50" />

  <ApiMember kind="prop" name="engine.DisplayMode.vsync" summary="Whether the game waits for vertical sync before it shows a frame." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L53" />

  <ApiMember kind="prop" name="engine.DisplayMode.width" summary="The width of the mode in pixels." ret="[[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;}]]" source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L48" />

  <ApiMember kind="prop" name="engine.DisplayMode.window_mode" summary="How the game window is shown." ret="[[{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;}]]" expand="[{&#x22;n&#x22;:&#x22;&#x22;,&#x22;values&#x22;:[[&#x22;\&#x22;exclusive_fullscreen\&#x22;&#x22;,&#x22;&#x22;,&#x22;&#x22;],[&#x22;\&#x22;fullscreen\&#x22;&#x22;,&#x22;&#x22;,&#x22;&#x22;],[&#x22;\&#x22;borderless\&#x22;&#x22;,&#x22;&#x22;,&#x22;&#x22;],[&#x22;\&#x22;windowed\&#x22;&#x22;,&#x22;&#x22;,&#x22;&#x22;],[&#x22;\&#x22;unknown\&#x22;&#x22;,&#x22;&#x22;,&#x22;&#x22;]]}]" source="engine/game/engine.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/engine/game/engine.lua#L51" />
</ApiMembers>
