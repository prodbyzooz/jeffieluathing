> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: Overview
description: Neverlose for Counter-Strike 2 and where its documentation lives.
icon: compass
sidebar_position: 1
---

# Neverlose for CS2

Neverlose for Counter-Strike 2 can be extended with your own Lua scripts. This
product space collects everything about it: how to write extensions, the full
Lua API, and the Source 2 data those scripts read.

<Card title="Product page" icon="external-link" href="https://neverlose.cc/product?type=cs2" arrow>
  Plans, pricing, and account details on neverlose.cc.
</Card>

## Guides

<Columns cols={2}>
  <Card title="Hit Sounds" icon="audio-lines" href="/cs2/product/guides/hitsounds" arrow>
    Install a collection of hit sounds, assign them to events, and compile your own.
  </Card>

  <Card title="Custom Skyboxes" icon="cloud-sun" href="/cs2/product/guides/skyboxes" arrow>
    Replace and tint the sky, and add your own compiled sky materials.
  </Card>
</Columns>

## Loader

<Card title="Launch Parameters" icon="terminal" href="/loader/overview/launch-parameters" arrow>
  Command-line options for auto-launch, Steam accounts, HWID profiles, and automation.
</Card>

## For developers

<Columns cols={3}>
  <Card title="Developer Mode" icon="lock-open" href="/cs2/product/developers/developer-mode" arrow>
    Run your own extensions from disk: what it gives you and how to unlock it.
  </Card>

  <Card title="Manage Extensions" icon="package" href="/cs2/product/developers/manage-extensions" arrow>
    Create extensions in the cheat, change their settings, and roll back to snapshots.
  </Card>

  <Card title="Publishing on the Market" icon="store" href="/cs2/product/developers/publishing" arrow>
    Upload builds, pass moderation, and set the price.
  </Card>
</Columns>

New to scripting? Start with [Getting Started](/cs2/api_reference/introduction/getting-started).

## Sections

<Columns cols={2}>
  <Card title="API Reference" icon="code" href="/cs2/api_reference/introduction/overview" arrow>
    Writing extensions: layout, lifecycle, tutorials, and every namespace, function, type, and event.
  </Card>

  <Card title="Dumped Data" icon="database" href="/cs2/dumped_data/overview/overview" arrow>
    Schema classes, Panorama, protobuf messages, convars, and commands.
  </Card>
</Columns>

## Other products

<Card title="Neverlose for Deadlock" icon="/logos/deadlock.png" href="/deadlock/product/overview/overview" arrow>
  Product overview, installation and first steps.
</Card>

## Contributing

<Card title="Contributing" icon="git-pull-request" href="/cs2/product/overview/contributing" arrow>
  Suggest a fix to the API reference, or report anything else that is wrong or missing.
</Card>
