> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: Indicators
icon: gauge
---

# <ApiPageIcon icon="gauge" />Indicators

<ApiExposes data="[{&#x22;k&#x22;:&#x22;NAMESPACE&#x22;,&#x22;c&#x22;:&#x22;fn&#x22;,&#x22;s&#x22;:&#x22;indicators&#x22;,&#x22;h&#x22;:&#x22;#indicators-1&#x22;},{&#x22;k&#x22;:&#x22;OBJECT&#x22;,&#x22;c&#x22;:&#x22;method&#x22;,&#x22;s&#x22;:&#x22;indicators.Item&#x22;,&#x22;h&#x22;:&#x22;#indicatorsitem&#x22;},{&#x22;k&#x22;:&#x22;OBJECT&#x22;,&#x22;c&#x22;:&#x22;method&#x22;,&#x22;s&#x22;:&#x22;indicators.Text&#x22;,&#x22;h&#x22;:&#x22;#indicatorstext&#x22;},{&#x22;k&#x22;:&#x22;OBJECT&#x22;,&#x22;c&#x22;:&#x22;method&#x22;,&#x22;s&#x22;:&#x22;indicators.Lines&#x22;,&#x22;h&#x22;:&#x22;#indicatorslines&#x22;},{&#x22;k&#x22;:&#x22;OBJECT&#x22;,&#x22;c&#x22;:&#x22;method&#x22;,&#x22;s&#x22;:&#x22;indicators.Spinner&#x22;,&#x22;h&#x22;:&#x22;#indicatorsspinner&#x22;},{&#x22;k&#x22;:&#x22;OBJECT&#x22;,&#x22;c&#x22;:&#x22;method&#x22;,&#x22;s&#x22;:&#x22;indicators.Icon&#x22;,&#x22;h&#x22;:&#x22;#indicatorsicon&#x22;}]" />

<Heading level={2} id="indicators-1">
  indicators

  <ApiTag label="global table" />
</Heading>

Adds indicators of your script to the indicator stack on the screen. The cheat shows its own
status lines in the same stack. Script indicators use the style of the stack, and they fade,
resize and stack in the same way as the built-in indicators.

Script indicators have no menu option. The script decides when they are shown. When the script
is unloaded, all indicators that it created are removed.

The built-in indicators are not available here, but their menu switches are normal options,
for example `ui.Lookup("Common", "Visuals", "World", "Miscellaneous", "Windows", "Indicators", "Double Tap")`.

<ApiMembers>
  <ApiMember kind="prop" name="indicators.position" summary="The position of the top of the indicator stack on the screen. Read only." ret="[[{&#x22;s&#x22;:&#x22;Vector2D&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/vector2#vector2d&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L17" />

  <ApiMember kind="fn" name="indicators.Create" summary="Creates an indicator for the calling script and returns its handle. If the script already has an indicator with this id, that indicator is returned. Throws an error if the id is empty, or if the script already has 64 indicators." args="id" sig="[{&#x22;s&#x22;:&#x22;indicators.Create&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;id&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;indicators.Item&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/indicators#indicatorsitem&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;indicators.Item&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/indicators#indicatorsitem&#x22;}]]" params="[{&#x22;n&#x22;:&#x22;id&#x22;,&#x22;t&#x22;:[{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;}],&#x22;d&#x22;:&#x22;The identifier of the indicator. It is also used as the name that is shown.&#x22;}]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L30">
    <ApiNotes>
      A new indicator is hidden and empty. Add elements with `AddText`, `AddLines`, `AddSpinner` and
      `AddIcon`. The elements are drawn from left to right in the order that they were added. Then set
      `visible` to `true` in any event to show the indicator.
    </ApiNotes>
  </ApiMember>
</ApiMembers>

## indicators.Item<ApiTag label="object type" />

A handle to one indicator that a script created. Read and assign its fields directly. Reading
an unknown field returns `nil`. Assigning an unknown field or a read only field throws an
error.

Two handles are equal with `==` when they point to the same indicator. An indicator exists until
the script is unloaded, so keep the handle if you need it later.

<ApiMembers>
  <ApiMember kind="prop" name="indicators.Item.anim" summary="The progress of the fade animation, from `0` to `1`. You can use it to match your own drawing to the indicator. Read only." ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L42" />

  <ApiMember kind="prop" name="indicators.Item.color" summary="The colour of the accent line. Assign `nil` to use the default colour of the style." ret="[[{&#x22;s&#x22;:&#x22;Color&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/color#color-1&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L44" />

  <ApiMember kind="prop" name="indicators.Item.id" summary="The identifier. Read only." ret="[[{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L40" />

  <ApiMember kind="prop" name="indicators.Item.size" summary="The current size of the indicator window, with the animation applied. Read only." ret="[[{&#x22;s&#x22;:&#x22;Vector2D&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/vector2#vector2d&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L43" />

  <ApiMember kind="prop" name="indicators.Item.visible" summary="Whether the indicator is shown. It fades in and out with the animation of the stack." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L41" />

  <ApiMember kind="method" name="indicators.Item:AddText" summary="Adds a text element and returns its handle." args="text?" sig="[{&#x22;s&#x22;:&#x22;indicators.Item:AddText&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;[&#x22;},{&#x22;s&#x22;:&#x22;text&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;},{&#x22;s&#x22;:&#x22;]&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;indicators.Text&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/indicators#indicatorstext&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;indicators.Text&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/indicators#indicatorstext&#x22;}]]" params="[{&#x22;n&#x22;:&#x22;text&#x22;,&#x22;t&#x22;:[{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;}],&#x22;d&#x22;:&#x22;The starting text. The default is an empty string.&#x22;,&#x22;o&#x22;:true}]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L51" />

  <ApiMember kind="method" name="indicators.Item:AddLines" summary="Adds a block of text lines on top of each other and returns its handle. The block takes the space of one element. The number of lines cannot be changed later, so hide a line instead of removing it. Throws an error if `count` is not between 1 and 8." args="count" sig="[{&#x22;s&#x22;:&#x22;indicators.Item:AddLines&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;count&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;indicators.Lines&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/indicators#indicatorslines&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;indicators.Lines&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/indicators#indicatorslines&#x22;}]]" params="[{&#x22;n&#x22;:&#x22;count&#x22;,&#x22;t&#x22;:[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;}],&#x22;d&#x22;:&#x22;The number of lines, from `1` to `8`.&#x22;}]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L59" />

  <ApiMember kind="method" name="indicators.Item:AddSpinner" summary="Adds a round progress spinner and returns its handle." args="alt_style?" sig="[{&#x22;s&#x22;:&#x22;indicators.Item:AddSpinner&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;[&#x22;},{&#x22;s&#x22;:&#x22;alt_style&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;},{&#x22;s&#x22;:&#x22;]&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;indicators.Spinner&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/indicators#indicatorsspinner&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;indicators.Spinner&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/indicators#indicatorsspinner&#x22;}]]" params="[{&#x22;n&#x22;:&#x22;alt_style&#x22;,&#x22;t&#x22;:[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}],&#x22;d&#x22;:&#x22;Pass `true` to use the symmetric sweep style instead of the arc. The default is `false`.&#x22;,&#x22;o&#x22;:true}]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L65" />

  <ApiMember kind="method" name="indicators.Item:AddIcon" summary="Adds an icon element and returns its handle. The source can be a weapon id as an integer, a Panorama image path as a string, such as `&#x22;panorama/images/icons/ui/bullet.vsvg_c&#x22;`, or an `Image` object that was loaded with the `render` API." args="source, scale?, rotation?, invert?" sig="[{&#x22;s&#x22;:&#x22;indicators.Item:AddIcon&#x22;},{&#x22;s&#x22;:&#x22;(&#x22;},{&#x22;s&#x22;:&#x22;source&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;},{&#x22;s&#x22;:&#x22;|&#x22;},{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;},{&#x22;s&#x22;:&#x22;|&#x22;},{&#x22;s&#x22;:&#x22;Image&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/render#image&#x22;},{&#x22;s&#x22;:&#x22;[, &#x22;},{&#x22;s&#x22;:&#x22;scale&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;},{&#x22;s&#x22;:&#x22;, &#x22;},{&#x22;s&#x22;:&#x22;rotation&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;},{&#x22;s&#x22;:&#x22;, &#x22;},{&#x22;s&#x22;:&#x22;invert&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;},{&#x22;s&#x22;:&#x22;]&#x22;},{&#x22;s&#x22;:&#x22;)&#x22;},{&#x22;s&#x22;:&#x22;: &#x22;},{&#x22;s&#x22;:&#x22;indicators.Icon&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/indicators#indicatorsicon&#x22;}]" ret="[[{&#x22;s&#x22;:&#x22;indicators.Icon&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/indicators#indicatorsicon&#x22;}]]" params="[{&#x22;n&#x22;:&#x22;source&#x22;,&#x22;t&#x22;:[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;},{&#x22;s&#x22;:&#x22;|&#x22;},{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;},{&#x22;s&#x22;:&#x22;|&#x22;},{&#x22;s&#x22;:&#x22;Image&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/render#image&#x22;}],&#x22;d&#x22;:&#x22;The source of the icon.&#x22;},{&#x22;n&#x22;:&#x22;scale&#x22;,&#x22;t&#x22;:[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}],&#x22;d&#x22;:&#x22;The height, relative to the base icon size of the indicator. The default is `1`.&#x22;,&#x22;o&#x22;:true},{&#x22;n&#x22;:&#x22;rotation&#x22;,&#x22;t&#x22;:[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}],&#x22;d&#x22;:&#x22;The rotation in degrees. The default is `0`.&#x22;,&#x22;o&#x22;:true},{&#x22;n&#x22;:&#x22;invert&#x22;,&#x22;t&#x22;:[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}],&#x22;d&#x22;:&#x22;Pass `true` to flip the icon vertically. The default is `false`.&#x22;,&#x22;o&#x22;:true}]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L78">
    <ApiNotes>
      A weapon id or a Panorama path works only if the game resources for it are available.
    </ApiNotes>
  </ApiMember>
</ApiMembers>

## indicators.Text<ApiTag label="object type" />

A text element of an indicator.

<ApiMembers>
  <ApiMember kind="prop" name="indicators.Text.color" summary="The colour of the text. Assign `nil` to use the default colour of the style." ret="[[{&#x22;s&#x22;:&#x22;Color&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/color#color-1&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L86" />

  <ApiMember kind="prop" name="indicators.Text.text" summary="The text that is shown. Assigning it also makes the element visible." ret="[[{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L84" />

  <ApiMember kind="prop" name="indicators.Text.visible" summary="Whether the element is drawn." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L85" />
</ApiMembers>

## indicators.Lines<ApiTag label="object type" />

A block of text lines on top of each other. Use `lines[1]` to `lines[count]` to get each line as
an `indicators.Text` handle. An index outside this range throws an error.

<ApiMembers>
  <ApiMember kind="prop" name="indicators.Lines[integer]" summary="The handle of a line. The first line has the index 1." ret="[[{&#x22;s&#x22;:&#x22;indicators.Text&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/indicators#indicatorstext&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L94" />

  <ApiMember kind="prop" name="indicators.Lines.count" summary="The number of lines. Read only." ret="[[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L92" />

  <ApiMember kind="prop" name="indicators.Lines.visible" summary="Whether the whole block is drawn." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L93" />
</ApiMembers>

## indicators.Spinner<ApiTag label="object type" />

A round progress spinner element.

<ApiMembers>
  <ApiMember kind="prop" name="indicators.Spinner.color" summary="The colour of the spinner. Assign `nil` to use the default colour of the style." ret="[[{&#x22;s&#x22;:&#x22;Color&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/color#color-1&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L101" />

  <ApiMember kind="prop" name="indicators.Spinner.percent" summary="The progress, from `0` to `1`. A value outside this range is changed to the nearest end of the range." ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L99" />

  <ApiMember kind="prop" name="indicators.Spinner.visible" summary="Whether the element is drawn." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L100" />
</ApiMembers>

## indicators.Icon<ApiTag label="object type" />

An icon element.

<ApiMembers>
  <ApiMember kind="prop" name="indicators.Icon.color" summary="The tint colour. Assign `nil` to use the default colour of the style." ret="[[{&#x22;s&#x22;:&#x22;Color&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/mathlib/color#color-1&#x22;},{&#x22;s&#x22;:&#x22;?&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L111" />

  <ApiMember kind="prop" name="indicators.Icon.invert" summary="Whether the icon is flipped vertically." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L109" />

  <ApiMember kind="prop" name="indicators.Icon.rotation" summary="The rotation in degrees." ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L108" />

  <ApiMember kind="prop" name="indicators.Icon.scale" summary="The height, relative to the base icon size of the indicator." ret="[[{&#x22;s&#x22;:&#x22;number&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#number&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L107" />

  <ApiMember kind="prop" name="indicators.Icon.source" summary="The source of the icon. It is a weapon id, a Panorama path or an `Image` object." ret="[[{&#x22;s&#x22;:&#x22;integer&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#integer&#x22;},{&#x22;s&#x22;:&#x22;|&#x22;},{&#x22;s&#x22;:&#x22;string&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#string&#x22;},{&#x22;s&#x22;:&#x22;|&#x22;},{&#x22;s&#x22;:&#x22;Image&#x22;,&#x22;k&#x22;:&#x22;class&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/rendering/render#image&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L106" />

  <ApiMember kind="prop" name="indicators.Icon.visible" summary="Whether the element is drawn." ret="[[{&#x22;s&#x22;:&#x22;boolean&#x22;,&#x22;k&#x22;:&#x22;prim&#x22;,&#x22;h&#x22;:&#x22;/cs2/api_reference/lua/base#boolean&#x22;}]]" source="rendering/framework/indicators.lua" sourceHref="https://gitlab.com/neverlose/LuaLS-CS2/-/edit/master/library/api/rendering/framework/indicators.lua#L110" />
</ApiMembers>
