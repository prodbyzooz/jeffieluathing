> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: Events
icon: paperclip
sidebar_position: 1
---

# <ApiPageIcon icon="paperclip" />Events

<ApiExposes data="[{&#x22;k&#x22;:&#x22;NAMESPACE&#x22;,&#x22;c&#x22;:&#x22;fn&#x22;,&#x22;s&#x22;:&#x22;events&#x22;,&#x22;h&#x22;:&#x22;#events-1&#x22;},{&#x22;k&#x22;:&#x22;OBJECT&#x22;,&#x22;c&#x22;:&#x22;method&#x22;,&#x22;s&#x22;:&#x22;events.Event.Traits&#x22;,&#x22;h&#x22;:&#x22;#eventseventtraits&#x22;}]" />

<Heading level={2} id="events-1">
  events

  <ApiTag label="global table" />
</Heading>

Runs your functions when something happens in the cheat or in the game. Index `events` with
the name of an event to get an `events.Event` object for it. Call `events.<name>:Set(fn)` to
add a callback, and call `events.<name>:Unset(fn)` to remove it.

Every name returns an event object. So a misspelled name does not throw an error, but its
callback never runs.

There are three kinds of events.

**Cheat events** come from the cheat itself. Some are about the cheat, such as `render`,
`shutdown`, `config_state` and `mouse_input`. Others come from the game loop, such as
`createmove`, `pre_movement`, `override_view` and `entity_created`. Each event passes its own
arguments. They are listed on [Cheat Events](/cs2/api_reference/events/cheat).

**Game events** are the game events of the engine, under their engine names, such as
`player_death`, `round_start` and `bomb_planted`. The callback receives one table with the
fields of the event. The fields are listed on [Game Events](/cs2/api_reference/events/game).
A player field such as `userid` holds the player entity, or **nil** if the entity is not
available. `userid_raw` always holds the raw value from the engine.

**Custom events** use any other name. Scripts in the same runtime use them to send data to each
other. `events.<name>:Fire(...)` passes its arguments to every callback that is set on that
name.

The example adds a menu toggle that turns a `render` callback on and off. The callback is a
named function that is defined once, because `Unset` removes only the same function that `Set`
added.

```lua luaintelligence=true semantic="lua:cs2:cs2/api_reference/runtime/events:0:1b4a03b2654b"
local font = render.LoadFont(render.EspFont.kRegular)
local watermark = ui.AddTab("Lua"):AddGroup("Example"):AddToggle("Watermark")

local function draw_watermark()
    render.DrawText(Vector2D(16, 16), Color(255, 255, 255), font, nil, "neverlose")
end

watermark:AddCallback(function(toggle)
    if toggle:Get() then
        events.render:Set(draw_watermark)
    else
        events.render:Unset(draw_watermark)
    end
end, true) -- `true` also runs it once now, for the toggle's current value
```

<ApiMembers>
  <ApiMember kind="prop" name="events[string]" ret="[[{&#x22;s&#x22;:&#x22;events.Event&#x22;,&#x22;k&#x22;:&#x22;generic&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/runtime/events#events-Event&#x22;},{&#x22;s&#x22;:&#x22;\u003c&#x22;},{&#x22;s&#x22;:&#x22;fun&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;.&#x22;},{&#x22;s&#x22;:&#x22;.&#x22;},{&#x22;s&#x22;:&#x22;.&#x22;},{&#x22;s&#x22;:&#x22;:&#x22;},{&#x22;s&#x22;:&#x22; &#x22;},{&#x22;s&#x22;:&#x22;any&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;\u003e&#x22;}]]" source="runtime/framework/events.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/runtime/framework/events.lua#L55" />

  <ApiMember kind="type" name="events.Event" summary="The object that `events.<name>` returns for one event name. `T` is the type of the callback of that event. The [Cheat Events](/cs2/api_reference/events/cheat) and [Game Events](/cs2/api_reference/events/game) pages list it for each event. The callback of a custom event receives the values that are passed to `Fire`." ret="[[{&#x22;s&#x22;:&#x22;events.Event.Traits&#x22;,&#x22;k&#x22;:&#x22;generic&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/runtime/events#eventseventtraits&#x22;},{&#x22;s&#x22;:&#x22;\u003c&#x22;},{&#x22;s&#x22;:&#x22;T&#x22;,&#x22;k&#x22;:&#x22;generic&#x22;},{&#x22;s&#x22;:&#x22;\u003e&#x22;},{&#x22;s&#x22;:&#x22;|&#x22;},{&#x22;s&#x22;:&#x22;fun&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;callback&#x22;},{&#x22;s&#x22;:&#x22;:&#x22;},{&#x22;s&#x22;:&#x22; &#x22;},{&#x22;s&#x22;:&#x22;T&#x22;,&#x22;k&#x22;:&#x22;generic&#x22;},{&#x22;s&#x22;:&#x22;,&#x22;},{&#x22;s&#x22;:&#x22; &#x22;},{&#x22;s&#x22;:&#x22;enabled&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;},{&#x22;s&#x22;:&#x22;:&#x22;},{&#x22;s&#x22;:&#x22; &#x22;},{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;}]]" source="runtime/framework/events.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/runtime/framework/events.lua#L78">
    <ApiNotes>
      The object does not store anything. Each time you index `events`, you get a new object, and
      two objects for the same name are equal. Callbacks belong to the script that set them, and
      they are removed when the script is unloaded. If one callback throws an error, the error is
      printed and the other callbacks still run.

      `event:Set(callback)` starts calling `callback` each time the event fires.

      `event:Unset(callback)` stops calling it. You must pass the same function value that you
      passed to `Set`. A new function with the same code is a different function.

      `event:Fire(...)` fires a custom event.

      You can also call the object directly. `event(callback)` and `event(callback, true)` set the
      callback, and `event(callback, false)` removes it.
    </ApiNotes>
  </ApiMember>
</ApiMembers>

## events.Event.Traits<ApiTag label="object type" />

The methods of every `events.Event`.

<ApiMembers>
  <ApiMember kind="method" name="events.Event.Traits:Fire" summary="Fires a custom event. Every callback that scripts in the same runtime set on this name is called with `...`. Returns `true` when the event was fired." args="...?" sig="[{&#x22;s&#x22;:&#x22;events.Event.Traits:Fire&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;[&#x22;},{&#x22;s&#x22;:&#x22;...&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;any&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;},{&#x22;s&#x22;:&#x22;]&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" params="[{&#x22;n&#x22;:&#x22;...&#x22;,&#x22;t&#x22;:[{&#x22;s&#x22;:&#x22;any&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;}],&#x22;o&#x22;:true}]" source="runtime/framework/events.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/runtime/framework/events.lua#L95">
    <ApiNotes>
      If the name belongs to an event that the cheat fires itself, the function does nothing and
      returns `false`. These names include `render`, `mouse_input`, `shutdown`, `config_state` and
      the game events. Use a name of your own for custom events.

      The first time this happens for a name, a warning is also added to the errors of the script.
    </ApiNotes>
  </ApiMember>

  <ApiMember kind="method" name="events.Event.Traits:Set" summary="Adds a callback that runs each time this event fires. If this script already set the same callback, nothing happens." args="callback" sig="[{&#x22;s&#x22;:&#x22;events.Event.Traits:Set&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;callback&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;T&#x22;,&#x22;k&#x22;:&#x22;generic&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;}]" params="[{&#x22;n&#x22;:&#x22;callback&#x22;,&#x22;t&#x22;:[{&#x22;s&#x22;:&#x22;T&#x22;,&#x22;k&#x22;:&#x22;generic&#x22;}]}]" source="runtime/framework/events.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/runtime/framework/events.lua#L84" />

  <ApiMember kind="method" name="events.Event.Traits:Unset" summary="Removes a callback that this script set for this event. Pass the same function that you passed to `Set`." args="callback" sig="[{&#x22;s&#x22;:&#x22;events.Event.Traits:Unset&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;callback&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;T&#x22;,&#x22;k&#x22;:&#x22;generic&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;}]" params="[{&#x22;n&#x22;:&#x22;callback&#x22;,&#x22;t&#x22;:[{&#x22;s&#x22;:&#x22;T&#x22;,&#x22;k&#x22;:&#x22;generic&#x22;}]}]" source="runtime/framework/events.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/runtime/framework/events.lua#L85" />
</ApiMembers>
