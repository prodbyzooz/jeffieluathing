> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: Hit Sounds
description: Install a ready-made collection of hit sounds, assign them to hit events, and compile your own sound with Workshop Tools.
icon: audio-lines
sidebar_position: 1
---

# Hit Sounds

**Hit Sound** plays a sound when you land a shot, kill, take damage, or miss an
aimbot shot. Each of these events can have its own sound and its own volume.
Besides the built-in sounds, Neverlose plays any compiled Counter-Strike 2 sound
you put in its sounds folder, such as the
[Hitsounds](https://github.com/tickcount/hitsounds) collection.

<Columns cols={2}>
  <Card title="Download hitsounds.zip" icon="download" href="https://github.com/tickcount/hitsounds/releases/latest/download/hitsounds.zip" arrow>
    The latest release of the collection: dozens of ready-to-use `.vsnd_c` sounds.
  </Card>

  <Card title="tickcount/hitsounds" icon="github" href="https://github.com/tickcount/hitsounds" arrow>
    The repository: the full list of sounds, releases, and pull requests with new ones.
  </Card>
</Columns>

<Frame caption="1: the list of sounds with the folder button. 2: the volume of each event.">
  <Image src="/images/cs2/hitsounds/menu.webp?v=0a90fb97" alt="Neverlose Miscellaneous tab with the Hit Sound popup and the Volume popup" width="1400" height="1426" placeholder="data:image/webp;base64,UklGRjYAAABXRUJQVlA4ICoAAACQAQCdASoQABAAAsBMJaQAAud7WCAA/vpf68FRnDSn1NrofkJLvaZigAA=" />
</Frame>

## How it works

### Open the settings

Open **Common › Miscellaneous** and turn on **Hit Sound** under **Features**.
Press **•••** next to it to open the **Hit Sound** popup.

<Frame caption="Miscellaneous with the Hit Sound popup open">
  <Image src="/images/cs2/hitsounds/window.webp?v=e27e7db6" alt="The Miscellaneous tab with the Hit Sound popup open over the Features column" width="1200" height="923" placeholder="data:image/webp;base64,UklGRmoAAABXRUJQVlA4WAoAAAAQAAAADwAACwAAQUxQSBkAAAABD6AQQADE37nRiIgYCAQIzuVLiOh/GssAAFZQOCAqAAAAcAEAnQEqEAAMAALATCWdMAABiAAA/vSPex5q2q1PSvo0zkMfGDeaAAAA" />
</Frame>

### Pick a sound for each event

The popup lists every sound you can use: the built-in ones first, then the files
from the sounds folder. Each row has five icons, one per event. Press an icon to
play that sound on the event; the highlighted icon shows which sound an event
uses now.

<Columns cols={2}>
  <Frame>
    <Image src="/images/cs2/hitsounds/step-list.webp?v=3f652902" alt="Hit Sound popup: the list of sounds with five event icons on each row" width="570" height="804" placeholder="data:image/webp;base64,UklGRroAAABXRUJQVlA4WAoAAAAQAAAADwAAFgAAQUxQSBMAAAABD/Dx/4iIIBAgONevIKL/aYwGAFZQOCCAAAAAEAQAnQEqEAAXAD7RVKNLqCSjIbAIAQAaCWkAwzcsAYi4/f2/sWMiMaAA/u9MaEx3MQfjZBzL2x6z2pwfm+gxT0t/J88sJq/oejP85snbr4Lz6BA0NCu0uFAX7igZKU5jyW6Nb+RjgHNr0Um4CKD8tTaxOLJyWA8ZwMxNO6EXgAA=" />
  </Frame>

  <div>
    | Icon             | Event              |
    | ---------------- | ------------------ |
    | Head             | Head shot          |
    | Person           | Body shot          |
    | Skull            | Lethal shot        |
    | Hurt face        | Damage you receive |
    | Exclamation mark | Missed aimbot shot |
  </div>
</Columns>

The buttons in the popup header:

| Button               | What it does                                    |
| -------------------- | ----------------------------------------------- |
| **Volume** (first)   | Opens the volume of each event.                 |
| **Refresh** (arrows) | Reloads the list after you add or remove files. |
| **Folder**           | Opens the sounds folder in Explorer.            |

### Set the volume

<Columns cols={2}>
  <Frame>
    <Image src="/images/cs2/hitsounds/step-volume.webp?v=b87156c9" alt="Volume popup with sliders for Head Shot, Body Shot, Lethal Shot, Damage Received, and Missed Aimbot Shot" width="530" height="450" placeholder="data:image/webp;base64,UklGRmoAAABXRUJQVlA4WAoAAAAQAAAADwAADQAAQUxQSBMAAAABD3Dv/4iIIBAgOJcvIaL/aWwDAFZQOCAwAAAAUAEAnQEqEAAOAALATCWUAAQAAAD+9MpvA//iKFvprRaNvTYYdge6qpaC9XtZAAAA" />
  </Frame>

  <div>
    Press the first button in the popup header to open **Volume**. Each event has
    its own slider, so you can keep kill sounds loud and body shots quiet.
  </div>
</Columns>

## Add hit sounds

<Steps>
  <Step title="Download the collection" icon="download">
    Download [`hitsounds.zip`](https://github.com/tickcount/hitsounds/releases/latest/download/hitsounds.zip)
    from the latest release, or take any `.vsnd_c` sound you
    [made yourself](#create-your-own-sound).
  </Step>

  <Step title="Open the sounds folder" icon="folder-open">
    In the **Hit Sound** popup, press the **folder** button, the last one in
    the header.
  </Step>

  <Step title="Copy the sounds" icon="copy">
    Copy the `.vsnd_c` files straight into that folder. Copy the files
    themselves, not a folder that contains them: Windows' **Extract All** puts
    them into a `hitsounds` subfolder, so take them out of it.
  </Step>

  <Step title="Refresh the list" icon="refresh-cw">
    Press **Refresh** in the popup header. The sounds join the list under their
    file names; assign them to events with the icons on each row.
  </Step>
</Steps>

To update the collection, download the latest archive and copy its sounds over
the old ones. Sounds removed from the collection stay in your folder until you
delete them. To remove a sound, delete its file and press **Refresh**.

## Create your own sound

The game plays only **compiled** sounds (`.vsnd_c`), so a `.wav` or `.mp3`
dropped into the folder will not appear in the list. Valve's free
**Counter-Strike 2 Workshop Tools** compile a `.wav` in a minute.

<Steps>
  <Step title="Install Workshop Tools" icon="package">
    In Steam, right-click **Counter-Strike 2 › Properties › DLC** and tick
    **Counter-Strike 2 Workshop Tools**.

    <Frame>
      <Image src="/images/cs2/hitsounds/1-install-tools.webp?v=a5b717d5" alt="Steam: the DLC tab with Counter-Strike 2 Workshop Tools" width="851" height="424" placeholder="data:image/webp;base64,UklGRkAAAABXRUJQVlA4IDQAAADQAQCdASoQAAgAAsBMJZwCsAEUpBkXcAD+8s+3CkDxXyWP29S/SNWsXVQ4r9gARpE75AAA" />
    </Frame>
  </Step>

  <Step title="Launch them" icon="play">
    Press **Play** on Counter-Strike 2 and choose **Counter-Strike 2 Workshop
    Tools**.

    <Frame>
      <Image src="/images/cs2/hitsounds/2-launch-tools.webp?v=927721da" alt="Steam: the launch options of Counter-Strike 2" width="500" height="477" placeholder="data:image/webp;base64,UklGRlYAAABXRUJQVlA4IEoAAAAQAgCdASoQAA8AAsBMJZQC7AEU+aSMQb4MAP7swp1wIzFloMumxxoenWija26INpjxv+aPeXtp0/gVwNRAf5vZ0IMzTFkXLKWgAA==" />
    </Frame>
  </Step>

  <Step title="Create an addon" icon="folder-plus">
    Press **Create New Addon** and name it, for example `hitsound`.

    <Frame>
      <Image src="/images/cs2/hitsounds/3-new-addon.webp?v=dec2f7ff" alt="Workshop Tools: Create New Addon" width="974" height="674" placeholder="data:image/webp;base64,UklGRmIAAABXRUJQVlA4IFYAAAAQAgCdASoQAAsAAsBMJagCdAEekb/y/NAAAP0CGnOarvUZUDZPrULdQQKpG3wfbqIaRlXrVe7uW7r6TE/Ko9bIdh9LOYpsJ1k7wgiomxwuIORUTJ8AAA==" />
    </Frame>
  </Step>

  <Step title="Add the sound" icon="file-audio">
    Put your `.wav` into the addon's `sounds` content folder. Name the file the
    way it should appear in the menu.

    ```plaintext lines=false
    Steam\steamapps\common\Counter-Strike Global Offensive\content\csgo_addons\hitsound\sounds
    ```

    <Frame>
      <Image src="/images/cs2/hitsounds/4-content-folder.webp?v=4055c461" alt="The addon's sounds content folder with a .wav file" width="1238" height="768" placeholder="data:image/webp;base64,UklGRjQAAABXRUJQVlA4ICgAAADQAQCdASoQAAoAAsBMJaQAAueIMefKAAD+9qydHMJky/iSyQ9KAAAA" />
    </Frame>
  </Step>

  <Step title="Compile it" icon="hammer">
    Select the addon and press **Launch Tools**. The Asset Browser opens and
    compiles the sound.

    <Frame>
      <Image src="/images/cs2/hitsounds/5-launch-tools.webp?v=3130fd22" alt="Workshop Tools: the addon selected and Launch Tools" width="974" height="674" placeholder="data:image/webp;base64,UklGRlwAAABXRUJQVlA4IFAAAAAQAgCdASoQAAsAAsBMJbACdAEeoYBlCAAAAP0CGnOarvVkz/zYM3MEUD/2VVJa5FenCd+3WMUD/bJO8Wjn2xMZdLmj3bhMRJHRMOpiD2/gAA==" />
    </Frame>
  </Step>

  <Step title="Find the compiled file" icon="search">
    Search for the sound's name in the Asset Browser, right-click it, and choose
    **File 'name.vsnd\_c' › Open Folder**. Then close Workshop Tools.

    <Columns cols={2}>
      <Frame>
        <Image src="/images/cs2/hitsounds/6-asset-search.webp?v=a0ea47e5" alt="Asset Browser: searching for the sound" width="1052" height="732" placeholder="data:image/webp;base64,UklGRjYAAABXRUJQVlA4ICoAAACwAQCdASoQAAsAAsBMJaQAAudKKogAAP7a1SqSdtWuUJYdB6eS4EioAAA=" />
      </Frame>

      <Frame>
        <Image src="/images/cs2/hitsounds/6-open-folder.webp?v=bdac4edb" alt="Asset Browser: File name.vsnd_c, Open Folder" width="1052" height="732" placeholder="data:image/webp;base64,UklGRjoAAABXRUJQVlA4IC4AAACwAQCdASoQAAsAAsBMJaQAAudkd5MAAP7a1SqSdtWuUJYdB7X/ekw7FdBjAAAA" />
      </Frame>
    </Columns>
  </Step>

  <Step title="Add it to Neverlose" icon="volume-2">
    Copy the `.vsnd_c` into the folder opened from the **Hit Sound** popup and
    press **Refresh**.
  </Step>
</Steps>

<Tip>
  Short, punchy sounds work best: a hit sound plays many times a round. Trim the
  silence at the start, or the sound lags behind the hit.
</Tip>

## FAQ

<AccordionGroup>
  <Accordion title="The sounds are not in the list">
    Press **Refresh** in the popup header first. If they are still missing, open
    the folder with the folder button and check that the `.vsnd_c` files lie
    directly in it, not in a subfolder.
  </Accordion>

  <Accordion title="Can I use a .wav or .mp3 directly?">
    No. The game plays only compiled `.vsnd_c` sounds. Compile the file with
    Workshop Tools as described in [Create your own sound](#create-your-own-sound).
  </Accordion>

  <Accordion title="A sound plays late">
    The file most likely starts with silence. Trim it in an audio editor and
    compile it again.
  </Accordion>
</AccordionGroup>

## Share a sound

Have a sound worth sharing? Compile it, add the `.vsnd_c` to the `hitsounds/`
folder of the [repository](https://github.com/tickcount/hitsounds), and open a
pull request. Once it is merged, the sound ships in the next release.
