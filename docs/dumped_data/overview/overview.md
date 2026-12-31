> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: Overview
icon: compass
sidebar_position: 1
---

# Dumped Data

Dumped Data is the searchable Source 2 map behind many Lua values. Use it when
you know the API object you have, but need the exact game field, schema class,
enum value, convar, or command name.

<Columns cols={2}>
  <Card title="Schema" icon="network" href="/cs2/dumped_data/schema/client/C_BaseEntity" arrow>
    Classes, fields, field types, offsets, inheritance, metadata, and enum values from Source 2.
  </Card>

  <Card title="Convars" icon="sliders" href="/cs2/dumped_data/console/variables" arrow>
    Console variables with names, defaults, flags, value types, ranges, and help text.
  </Card>
</Columns>

## How scripts use this section

Most scripts reach Dumped Data through one of three Lua namespaces:

<CardGroup cols={3}>
  <Card title="entity" icon="users" href="/cs2/api_reference/engine/entity">
    Returns live game objects. Helpers such as `:GetActiveWeapon()` are documented in API Reference, while raw fields come from Schema.
  </Card>

  <Card title="schema" icon="list-tree" href="/cs2/api_reference/engine/schema">
    Lets a script inspect reflected classes, fields, offsets, field types, and enum tables at runtime.
  </Card>

  <Card title="console" icon="terminal" href="/cs2/api_reference/engine/console">
    Looks up convars and console commands by name and exposes them as Lua objects.
  </Card>
</CardGroup>

```lua luaintelligence=true lines=false semantic="lua:cs2:cs2/dumped_data/overview/overview:0:c66f4d3a9fb1"
local pawn = entity.GetLocalPlayerPawn()

if pawn and pawn:IsValid() and not pawn:IsDormant() then
    print(pawn:GetActiveWeapon())  -- entity helper
    print(pawn.m_iHealth) -- Schema field
end
```

## Typical workflow

<Steps>
  <Step title="Find the object" icon="mouse-pointer-square">
    Start from Lua: `entity.GetLocalPawn()`, `entity.IteratePlayers(...)`, `entity.ListByClassName("C_PlantedC4")`, or a game event payload.
  </Step>

  <Step title="Identify its class" icon="tag">
    Use `:GetClassName()` and open the matching Schema page, such as `C_CSPlayerPawn`.
  </Step>

  <Step title="Choose helper or field" icon="split">
    If API Reference has a helper, use it. If not, read the raw schema field by its exact name.
  </Step>

  <Step title="Validate in Lua" icon="check-circle">
    Guard live entities with `:IsValid()` and `:IsDormant()` before reading fields that can disappear or stop updating.
  </Step>
</Steps>

## API helpers and raw fields

<Columns cols={2}>
  <Column>
    **Helper methods**

    ```lua luaintelligence=true lines=false semantic="lua:cs2:cs2/dumped_data/overview/overview:1:f87bd9161860"
    local pawn = entity.GetLocalPlayerPawn()
    if pawn and pawn:IsValid() then
        print(pawn:GetHealth())
        print(pawn:GetAbsOrigin())
        print(pawn:GetActiveWeapon())
    end
    ```
  </Column>

  <Column>
    **Raw Schema fields**

    ```lua luaintelligence=true lines=false semantic="lua:cs2:cs2/dumped_data/overview/overview:2:e3a7729788e9"
    local pawn = entity.GetLocalPlayerPawn()
    if pawn and pawn:IsValid() then
        print(pawn.m_iHealth)
        print(pawn.m_ArmorValue)
        print(pawn.m_fFlags)
    end
    ```
  </Column>
</Columns>

<Tip>
  Helper methods are easier to read and usually hide game-specific conversions. Raw fields expose more data, but their names and offsets follow the current CS2 build.
</Tip>

## Next pages

<CardGroup cols={2}>
  <Card title="Reading Entities" icon="square-mouse-pointer" href="/cs2/dumped_data/overview/reading-entities" arrow>
    Fetch local player, player lists, weapons, singletons, and world objects safely.
  </Card>

  <Card title="Finding Fields" icon="search" href="/cs2/dumped_data/overview/finding-fields" arrow>
    Turn a Schema page into working Lua field access without guessing offsets.
  </Card>

  <Card title="Schema System" icon="list-tree" href="/cs2/dumped_data/overview/schema-system" arrow>
    Use `schema.client[...]`, `:GetFields`, `:GetFieldOffset`, `:GetFieldType`, containers, and enum tables.
  </Card>

  <Card title="Console Data" icon="terminal" href="/cs2/dumped_data/overview/console-data" arrow>
    Read convars, inspect flags/defaults/ranges, and call console commands carefully.
  </Card>

  <Card title="Panorama" icon="panels-top-left" href="/cs2/dumped_data/overview/panorama" arrow>
    Reach panels by id, call the game's JavaScript APIs, and tell panel ids from panel types.
  </Card>
</CardGroup>
