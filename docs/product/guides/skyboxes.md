> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: Custom Skyboxes
description: Replace the sky on any map with a built-in or custom skybox, tint it, and add your own compiled sky materials.
icon: cloud-sun
sidebar_position: 2
---

# Custom Skyboxes

**Override Sky** replaces the sky of the map you play on. You can pick any sky
that ships with Counter-Strike 2, tint the sky, clouds, and sun, or add your own
compiled sky materials: Neverlose finds them in its skybox folder and lists them
with the game's own.

<Frame caption="Ambience with the Override Sky colors and the Skybox list open">
  <Image src="/images/cs2/skyboxes/window.webp?v=34c8f51c" alt="Visuals World Ambience with the Override Sky color picker and the Skybox list" width="1400" height="959" placeholder="data:image/webp;base64,UklGRqAAAABXRUJQVlA4WAoAAAAQAAAADwAACgAAQUxQSEEAAAABZ6AmAJA2yp4duOA3hhERTP+2bZQfokFNJFuNBZCAFjDxe0ylPklAQZRFh4KL6P8EWAf4IPM+8z+lA+NmpQETBABWUDggOAAAAPABAJ0BKhAACwACwEwllAAC50h64rR7wAD+96SP9ULvqEWQP6eIoI9dZjlEcG0KTC6VAqeCfNAA" />
</Frame>

## How it works

### Open the settings

Open **Common › Visuals › World** and press **Ambience** under
**Miscellaneous**.

<Frame caption="Ambience is in the Miscellaneous block of Visuals › World">
  <Image src="/images/cs2/skyboxes/world.webp?v=2fa49808" alt="Visuals World tab with the View, HUD, World ESP, and Miscellaneous blocks" width="1200" height="930" placeholder="data:image/webp;base64,UklGRnAAAABXRUJQVlA4WAoAAAAQAAAADwAACwAAQUxQSCEAAAABHyAkIP6/ko3iRkTEJAg0LEzHTx0llZIgov8RmKV+AgMAVlA4ICgAAABwAQCdASoQAAwAAsBMJaWDrAHJgAD+9JoGgye52iKFoiKEZt4kMAAA" />
</Frame>

Under **Effects**, turn on **Override Sky** and open its settings: a popup
with the sky colors and the **Skybox** list.

### Pick a skybox and its colors

<Columns cols={2}>
  <Frame>
    <Image src="/images/cs2/skyboxes/list.webp?v=dac08f5c" alt="Override Sky popup: the Sky, Clouds, and Sun colors above the Skybox list" width="586" height="1408" placeholder="data:image/webp;base64,UklGRvgAAABXRUJQVlA4WAoAAAAQAAAADwAAJQAAQUxQSDMAAAABL6CgbRum7f5QjT+p0YiI+DiuoBqyFaqXwRVIIYMk8pc5AH1G9H8C5lBh2EX7B0E9hwIAVlA4IJ4AAADQBACdASoQACYAPslWoUunpSMhtVgIAPAZCWQArhwWbXTV+LDDDsVOpKaBXF98wAD+72o9ryEc94+jp+IeukZNIvv3qXdhJ131p7rpWm8xTpw961Arhpg2B7wc79fvjw0NcWlrS1/R1naGttlQzhDK3tYTEfG5pIfdOqkf71JkgxETOooR8AaFGWYqpRdI5tZ3BKkIBN6FC3OyNg0AAA==" />
  </Frame>

  <div>
    | Part                         | What it does                                                                         |
    | ---------------------------- | ------------------------------------------------------------------------------------ |
    | **Sky**, **Clouds**, **Sun** | Tint each part of the sky. White keeps the original colors.                          |
    | **Default**                  | Keeps the map's own sky and only applies the colors.                                 |
    | Game skies                   | Every sky shipped with the game, named after its file: `sky_de_dust2` is **Dust 2**. |
    | Your skyboxes                | Listed below a separator, after the game's skies.                                    |
    | Grayed-out row               | The sky failed to load: the material or one of its textures is broken.               |
    | **Refresh**                  | Scans the folders again.                                                             |
    | **Folder**                   | Opens the folder for your own skyboxes.                                              |
  </div>
</Columns>

<Note>
  With **Override Sky** off and **Nightmode** on, the sky switches to a night
  preset. Turning on **Override Sky** takes precedence over it.
</Note>

## Add skyboxes

A skybox is a compiled sky material, `.vmat_c`, together with the compiled
textures it uses, `.vtex_c`. Neverlose reads them from the game's own
`csgo` folder, so they are not tied to a map or an addon.

<Steps>
  <Step title="Get the files" icon="download">
    Get the `.vmat_c` of the sky and every `.vtex_c` it uses, or
    [compile your own](#create-your-own-skybox).
  </Step>

  <Step title="Open the skybox folder" icon="folder-open">
    Press the **Folder** button next to **Skybox**. It opens, and creates if
    needed:

    ```plaintext lines=false
    Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\materials\skybox
    ```
  </Step>

  <Step title="Copy the files" icon="copy">
    Copy the material and its textures into the folder. If the material
    references its textures from another folder under `materials`, recreate that
    path under `game\csgo` so every texture is where the material expects it.
  </Step>

  <Step title="Refresh the list" icon="refresh-cw">
    Press **Refresh** next to **Skybox**. Your sky appears below the separator;
    select it to apply it.
  </Step>
</Steps>

A file is listed only when all of these hold:

| Requirement                                             | Why                                                                      |
| ------------------------------------------------------- | ------------------------------------------------------------------------ |
| It is a `.vmat_c` somewhere under `game\csgo\materials` | Neverlose scans only that tree, and skips `materials\editor`.            |
| Its path contains `sky`                                 | Only those files are opened, so the scan stays fast.                     |
| It uses the **Sky** shader (`sky.vfx`)                  | Other materials cannot draw the sky.                                     |
| Every texture it references exists as `.vtex_c`         | A missing texture would draw as the error texture, so the sky is hidden. |

To remove a skybox, delete its files and press **Refresh**.

## Create your own skybox

Any 360° panorama can become a skybox. Valve's free **Counter-Strike 2
Workshop Tools** compile it into a sky material.

<Steps>
  <Step title="Install and launch Workshop Tools" icon="package">
    In Steam, right-click **Counter-Strike 2 › Properties › DLC** and tick
    **Counter-Strike 2 Workshop Tools**. Then press **Play** and choose
    **Counter-Strike 2 Workshop Tools**.

    <Columns cols={2}>
      <Frame>
        <Image src="/images/cs2/hitsounds/1-install-tools.webp?v=a5b717d5" alt="Steam: the DLC tab with Counter-Strike 2 Workshop Tools" width="851" height="424" placeholder="data:image/webp;base64,UklGRkAAAABXRUJQVlA4IDQAAADQAQCdASoQAAgAAsBMJZwCsAEUpBkXcAD+8s+3CkDxXyWP29S/SNWsXVQ4r9gARpE75AAA" />
      </Frame>

      <Frame>
        <Image src="/images/cs2/hitsounds/2-launch-tools.webp?v=927721da" alt="Steam: the launch options of Counter-Strike 2" width="500" height="477" placeholder="data:image/webp;base64,UklGRlYAAABXRUJQVlA4IEoAAAAQAgCdASoQAA8AAsBMJZQC7AEU+aSMQb4MAP7swp1wIzFloMumxxoenWija26INpjxv+aPeXtp0/gVwNRAf5vZ0IMzTFkXLKWgAA==" />
      </Frame>
    </Columns>
  </Step>

  <Step title="Create an addon" icon="folder-plus">
    Press **Create New Addon** and name it, for example `skybox`.
  </Step>

  <Step title="Add the panorama" icon="image">
    Put your panorama into the addon's content folder, under
    `materials\skybox`. Use an equirectangular image with a 2:1 aspect ratio;
    an HDR format such as `.exr` keeps the sun and sky bright.

    ```plaintext lines=false
    Steam\steamapps\common\Counter-Strike Global Offensive\content\csgo_addons\skybox\materials\skybox
    ```
  </Step>

  <Step title="Create the sky material" icon="palette">
    Select the addon, press **Launch Tools**, and open the **Material Editor**.
    Create a material in `materials\skybox`, set its shader to **Sky**, and set
    **Sky Texture** to your panorama. Save it: the tools compile the material
    and its texture.
  </Step>

  <Step title="Copy the compiled files" icon="copy">
    The compiled `.vmat_c` and `.vtex_c` are in the addon's game folder. Copy
    them into Neverlose's skybox folder and press **Refresh**.

    ```plaintext lines=false
    Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo_addons\skybox\materials\skybox
    ```
  </Step>
</Steps>

<Tip>
  Name the material the way it should appear in the list. `sky_` prefixes,
  map prefixes such as `de_`, and version numbers are dropped from the name:
  `sky_sunset_02` is listed as **Sunset**.
</Tip>

## FAQ

<AccordionGroup>
  <Accordion title="My skybox is not in the list">
    Press **Refresh**. If it is still missing, check the requirements above:
    the file must be a `.vmat_c` with `sky` in its path, use the Sky shader,
    and every texture it uses must be present as `.vtex_c`.
  </Accordion>

  <Accordion title="My skybox is grayed out">
    The material failed to load. Make sure its textures are at the paths the
    material references, then press **Refresh** to try again.
  </Accordion>

  <Accordion title="Two skyboxes have the same name">
    When two files would get the same name, both are listed under their file
    names instead.
  </Accordion>
</AccordionGroup>
