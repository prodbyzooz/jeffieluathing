> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: Input
icon: keyboard
sidebar_position: 1
---

# <ApiPageIcon icon="keyboard" />Input

<ApiExposes data="[{&#x22;k&#x22;:&#x22;OBJECT&#x22;,&#x22;c&#x22;:&#x22;method&#x22;,&#x22;s&#x22;:&#x22;input.ButtonHandle&#x22;,&#x22;h&#x22;:&#x22;#inputbuttonhandle&#x22;},{&#x22;k&#x22;:&#x22;OBJECT&#x22;,&#x22;c&#x22;:&#x22;method&#x22;,&#x22;s&#x22;:&#x22;input.buttons&#x22;,&#x22;h&#x22;:&#x22;#inputbuttons&#x22;},{&#x22;k&#x22;:&#x22;OBJECT&#x22;,&#x22;c&#x22;:&#x22;method&#x22;,&#x22;s&#x22;:&#x22;input.analog&#x22;,&#x22;h&#x22;:&#x22;#inputanalog&#x22;},{&#x22;k&#x22;:&#x22;NAMESPACE&#x22;,&#x22;c&#x22;:&#x22;fn&#x22;,&#x22;s&#x22;:&#x22;input&#x22;,&#x22;h&#x22;:&#x22;#input-1&#x22;},{&#x22;k&#x22;:&#x22;OBJECT&#x22;,&#x22;c&#x22;:&#x22;method&#x22;,&#x22;s&#x22;:&#x22;input.InputPollContext&#x22;,&#x22;h&#x22;:&#x22;#inputinputpollcontext&#x22;}]" />

## input.ButtonHandle<ApiTag label="object type" />

The state of one physical button on the keyboard, mouse or gamepad. All fields are read-only.

`pressed` and `released` are true only during the input poll in which the change happened.

<ApiMembers>
  <ApiMember kind="prop" name="input.ButtonHandle.binding" summary="The console command that is bound to this button." ret="[[{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L15" />

  <ApiMember kind="prop" name="input.ButtonHandle.down" summary="True while the button is held down." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L10" />

  <ApiMember kind="prop" name="input.ButtonHandle.pressed" summary="True if the button went down in the current input poll." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L11" />

  <ApiMember kind="prop" name="input.ButtonHandle.pressed_tick" summary="The input poll tick of the last press. This is a tick of the input system, so it does not match game ticks or simulation ticks." ret="[[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L13" />

  <ApiMember kind="prop" name="input.ButtonHandle.released" summary="True if the button went up in the current input poll." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L12" />

  <ApiMember kind="prop" name="input.ButtonHandle.released_tick" summary="The input poll tick of the last release. This is a tick of the input system, so it does not match game ticks or simulation ticks." ret="[[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L14" />
</ApiMembers>

## input.buttons<ApiTag label="object type" />

The physical buttons, indexed by their engine names in lowercase, for example `input.buttons.mouse1`.
Names must be written in lowercase. An unknown name returns nil. All entries are read-only.

Read the `pressed` and `released` states inside the `input_poll` event, because they are only true
during the poll in which the change happened.

<ApiMembers>
  <ApiMember kind="prop" name="input.buttons[string]" ret="[[{&#x22;s&#x22;:&#x22;input.ButtonHandle&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/input/input#inputbuttonhandle&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L25" />
</ApiMembers>

## input.analog<ApiTag label="object type" />

The physical axes, indexed by their engine names in lowercase. Names must be written in lowercase.
An unknown name returns nil. All entries are read-only.

The mouse wheel value is a running total. To get the movement since your last reading, subtract
the last reading from the current one. A negative result means the wheel moved down, and a
positive result means it moved up. Several wheel steps can add up between two callbacks.

<ApiMembers>
  <ApiMember kind="prop" name="input.analog[string]" ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L37" />

  <ApiMember kind="prop" name="input.analog.mouse_wheel" summary="The running total of the mouse wheel position. Subtract the last reading to get the movement. Read-only." ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L36" />
</ApiMembers>

<Heading level={2} id="input-1">
  input

  <ApiTag label="global table" />
</Heading>

<ApiMembers>
  <ApiMember kind="prop" name="input.analog" summary="The live values of the physical axes, indexed by their engine names in lowercase. Read-only." ret="[[{&#x22;s&#x22;:&#x22;input.analog&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/input/input#inputanalog&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L41" />

  <ApiMember kind="prop" name="input.buttons" summary="The live state of the physical buttons, indexed by their engine names in lowercase. Read-only." ret="[[{&#x22;s&#x22;:&#x22;input.buttons&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/input/input#inputbuttons&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L40" />

  <ApiMember kind="prop" name="input.poll_tick" summary="The current input poll tick. Compare it with `pressed_tick` and `released_tick` of a button. Read-only." ret="[[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L42" />
</ApiMembers>

## input.InputPollContext<ApiTag label="object type" />

The argument of the `input_poll` event. It holds the live input state of the current poll,
before the game turns it into a user command.

To steer the local player, use `SetViewAngles` and the writable button fields. These change
the input in the same way as the mouse and keyboard. Use them instead of writing to the user
command directly.

Enabled legitbot features run after the callback and can override what it sets. When the
aimbot has a target, it replaces the view angles. Movement features override the same buttons.

Use this object only inside the callback. Using it outside the callback throws an error.
Reading or writing an unknown field also throws an error.

To change the view angles, read them with `GetViewAngles`, edit the returned copy, and pass it
to `SetViewAngles`.

The timing, position and shot fields are read-only. The shot fields are nil while the data
that the game last presented is out of date. The writable button fields are listed below.

<ApiMembers>
  <ApiMember kind="prop" name="input.InputPollContext.aim_punch" summary="The aim punch at the presented player time. It uses the same angle space as `shoot_angles`. The value is nil while the presented data is out of date. Read-only." ret="[[{&#x22;s&#x22;:&#x22;QAngle&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/angle#qangle&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L79" />

  <ApiMember kind="prop" name="input.InputPollContext.eye_position" summary="The eye position of the rendered player, which is the origin plus the view offset. Aim and field of view calculations use this position. A shot does not start from this position. Read-only." ret="[[{&#x22;s&#x22;:&#x22;Vector&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/vector#vector-1&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L75" />

  <ApiMember kind="prop" name="input.InputPollContext.frame_start" summary="True if this is the first poll of the frame. Read-only." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L70" />

  <ApiMember kind="prop" name="input.InputPollContext.in_attack" summary="Primary fire." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L85" />

  <ApiMember kind="prop" name="input.InputPollContext.in_attack2" summary="Secondary fire or scope." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L95" />

  <ApiMember kind="prop" name="input.InputPollContext.in_back" summary="Move backward." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L89" />

  <ApiMember kind="prop" name="input.InputPollContext.in_duck" summary="Duck." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L87" />

  <ApiMember kind="prop" name="input.InputPollContext.in_forward" summary="Move forward." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L88" />

  <ApiMember kind="prop" name="input.InputPollContext.in_joyautosprint" summary="Automatic sprint with a gamepad." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L98" />

  <ApiMember kind="prop" name="input.InputPollContext.in_jump" summary="Jump." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L86" />

  <ApiMember kind="prop" name="input.InputPollContext.in_look_at_weapon" summary="Inspect the weapon." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L102" />

  <ApiMember kind="prop" name="input.InputPollContext.in_moveleft" summary="Move left." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L93" />

  <ApiMember kind="prop" name="input.InputPollContext.in_moveright" summary="Move right." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L94" />

  <ApiMember kind="prop" name="input.InputPollContext.in_reload" summary="Reload." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L96" />

  <ApiMember kind="prop" name="input.InputPollContext.in_score" summary="Show the scoreboard." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L100" />

  <ApiMember kind="prop" name="input.InputPollContext.in_speed" summary="Walk." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L97" />

  <ApiMember kind="prop" name="input.InputPollContext.in_turnleft" summary="Turn left with the keyboard or a gamepad." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L91" />

  <ApiMember kind="prop" name="input.InputPollContext.in_turnright" summary="Turn right with the keyboard or a gamepad." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L92" />

  <ApiMember kind="prop" name="input.InputPollContext.in_use" summary="Use or interact." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L90" />

  <ApiMember kind="prop" name="input.InputPollContext.in_useorreload" summary="The shared button for use and reload." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L99" />

  <ApiMember kind="prop" name="input.InputPollContext.in_zoom" summary="Zoom or toggle the scope." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L101" />

  <ApiMember kind="prop" name="input.InputPollContext.input_fraction" summary="The fraction of the current tick at which this poll happened. Read-only." ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L66" />

  <ApiMember kind="prop" name="input.InputPollContext.input_time" summary="The time at which this poll happened, in seconds. Read-only." ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L68" />

  <ApiMember kind="prop" name="input.InputPollContext.loopback" summary="True if the game is connected to a local server. Read-only." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L72" />

  <ApiMember kind="prop" name="input.InputPollContext.player_fraction" summary="The corrected fraction of the player tick of this poll. Read-only." ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L74" />

  <ApiMember kind="prop" name="input.InputPollContext.player_tick" summary="The corrected player tick of this poll. Read-only." ret="[[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L73" />

  <ApiMember kind="prop" name="input.InputPollContext.pred_fraction" summary="The prediction time fraction of this poll. It is always `0` during the poll. Use `player_tick` and `player_fraction` for the corrected time. Read-only." ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L65" />

  <ApiMember kind="prop" name="input.InputPollContext.shoot_angles" summary="The view angles that a shot fired from this poll uses, without aim punch. Add `aim_punch` to get the real direction of the bullet. The value is nil while the presented data is out of date. Read-only." ret="[[{&#x22;s&#x22;:&#x22;QAngle&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/angle#qangle&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L78" />

  <ApiMember kind="prop" name="input.InputPollContext.shoot_position" summary="The position in world space from which a shot fired in this poll starts. It is different from `eye_position`. The value is nil while the presented data is out of date. Read-only." ret="[[{&#x22;s&#x22;:&#x22;Vector&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/vector#vector-1&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L76" />

  <ApiMember kind="prop" name="input.InputPollContext.shoot_velocity" summary="The speed and direction in which `shoot_position` moves, in units per second. It is the change of `shoot_position` over the one tick before the presented player time. It includes the movement of the view offset when the player ducks or lands, so it is different from `m_vecAbsVelocity` of the pawn. The value is nil while the presented data is out of date. Read-only." ret="[[{&#x22;s&#x22;:&#x22;Vector&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/vector#vector-1&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L77" />

  <ApiMember kind="prop" name="input.InputPollContext.tick_start" summary="True if this is the first poll of the tick. Read-only." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L71" />

  <ApiMember kind="prop" name="input.InputPollContext.tick_start_time" summary="The time at which the current tick started, in seconds. Read-only." ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L69" />

  <ApiMember kind="prop" name="input.InputPollContext.time_delta" summary="The time since the last poll, in seconds. Read-only." ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}]]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L67" />

  <ApiMember kind="method" name="input.InputPollContext:GetViewAngles" summary="Returns a copy of the view angles for this poll. The angles include the mouse input of the user and the angles set by `SetViewAngles` so far. Changing the copy does not change the poll. Pass the copy to `SetViewAngles` to apply it." args="" sig="[{&#x22;s&#x22;:&#x22;input.InputPollContext:GetViewAngles&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;QAngle&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/angle#qangle&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;QAngle&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/angle#qangle&#x22;}]]" nodiscard source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L112">
    <ApiNotes>
      Call this function only inside the `input_poll` event.
    </ApiNotes>
  </ApiMember>

  <ApiMember kind="method" name="input.InputPollContext:SetViewAngles" summary="Turns the view to the given angles in this poll, in the same way as mouse movement. The difference is converted with the mouse sensitivity, and there is no limit on how far the view turns in one poll. Enabled legitbot features run afterwards and can still change the angles." args="angles" sig="[{&#x22;s&#x22;:&#x22;input.InputPollContext:SetViewAngles&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;angles&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;QAngle&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/angle#qangle&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;}]" params="[{&#x22;n&#x22;:&#x22;angles&#x22;,&#x22;t&#x22;:[{&#x22;s&#x22;:&#x22;QAngle&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/angle#qangle&#x22;}],&#x22;d&#x22;:&#x22;The target angles. They are copied into the input of this poll.&#x22;}]" source="input/game/input.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/input/game/input.lua#L123">
    <ApiNotes>
      Call this function only inside the `input_poll` event. The angles must be finite numbers and
      the roll must be zero, otherwise the function throws an error. While the game does not control
      the mouse, for example while the menu is open, the call is ignored.
    </ApiNotes>
  </ApiMember>
</ApiMembers>
