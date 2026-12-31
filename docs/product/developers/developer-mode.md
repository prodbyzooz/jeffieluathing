> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: Developer Mode
description: What Developer mode gives you, how annual access works, and how it relates to your product subscription.
icon: lock-open
sidebar_position: 1
---

# Developer Mode

**Developer mode** lets you develop your own extensions in Neverlose. In CS2
and Deadlock, use it to run and debug local Lua projects, publish scripts and
libraries on the market, and release updates. You can also keep your projects local:
publishing and selling them are optional.

<Note>
  **You do not need Developer mode to use market extensions**, whether they
  are paid or free. You still need access to the corresponding Neverlose
  product and to the extension under its distribution terms.
</Note>

## What it gives you

<Columns cols={2}>
  <Card title="Your own projects" icon="folder-open">
    Run and debug extensions from your own folder before sharing them.
  </Card>

  <Card title="Test changes in the game" icon="rotate-cw">
    Save your changes, return to the game, and check the result. See
    [Manage Extensions](/cs2/product/developers/manage-extensions) for reload
    conditions.
  </Card>

  <Card title="Console and errors" icon="bug">
    Find errors by file and line, and use `print` output and logs to understand
    what your extension is doing.
  </Card>

  <Card title="Publish on the market" icon="store">
    Share free projects or sell your extensions, then release updates. See
    [Publishing on the Market](/cs2/product/developers/publishing).
  </Card>
</Columns>

## Buy Developer mode

Developer mode costs **100 NLE per year**. The term starts when you buy it.
One Developer mode subscription covers your account across products that
support it (CS2 and Deadlock); it cannot be transferred to another account.

You can buy it before you have a product subscription. To use its tools in
CS2 or Deadlock, you also need an active Neverlose subscription for that game,
paid for separately.

<Steps>
  <Step title="Open the Developer mode page" icon="globe">
    It is linked from the CS2 product page, from your profile, and from the
    [Developers](https://neverlose.cc/developers) section of the site.
  </Step>

  <Step title="Choose the purchase action" icon="lock-open">
    Review the price, term, and Developer mode rules. If your NLE balance is
    too low, top it up by the missing amount.
  </Step>

  <Step title="Confirm the purchase" icon="shield-check">
    Accept the rules and confirm with your password or 2FA code. The payment
    appears under **Transactions** on the market, and the Developer mode page
    shows when your access expires.
  </Step>

  <Step title="Restart the cheat" icon="rotate-cw">
    Your access takes effect on the next injection. Open
    [Manage Extensions](/cs2/product/developers/manage-extensions) to create
    your first developer extension.
  </Step>
</Steps>

There is no public application program for free Developer mode. You can still
publish free extensions; their authors need active Developer mode for CS2
development and publication.

<Note>
  **The current CS:GO client does not use Developer mode.** CS:GO Lua
  extensions can be published and updated without it. This exception applies
  while CS:GO uses that client.
</Note>

## Renew Developer mode

Renew from the Developer mode page. If you renew before it expires, the new
year is added to the time you have left. If you renew after it expires, the
new year starts on the renewal date.

Restart the cheat after renewal so the client receives the updated access on
the next injection.

## Developer mode and your subscription

Your product subscription and Developer mode have separate expiry dates.
If your CS2 subscription ends, you cannot use Neverlose in CS2. Developer mode
stays on your account until its own expiry date, and its term keeps running.

After renewing CS2, you can continue developing if Developer mode is still
active. Buying Developer mode does not include a CS2 subscription or access
to paid market extensions.

## When Developer mode expires

Local development, publication, and uploading updates require active
Developer mode. Renew it to continue. Your local project files are not deleted;
client access is restored on the next injection after renewal.

If you do not renew, your CS2 Lua items are hidden from the market **14 days
after Developer mode expires**. These 14 days give you time to renew before
the items are hidden; they do not extend your development access.

Approval, versions, statistics, and purchases are preserved. Existing users
keep access under the extension's and product's normal terms.

Renewing restores items hidden only because Developer mode expired,
automatically and without another review. Any other restriction must also be
resolved. New publications and updates still need moderation; this restoration
rule does not apply to removal for a violation.

## FAQ

<AccordionGroup>
  <Accordion title="I bought Developer mode, but there is no Developer section">
    Check that both Developer mode and your CS2 subscription are active, then
    restart the cheat. Client access is applied on the next injection.
  </Accordion>

  <Accordion title="Do I need to buy it for each product?">
    No. It is one subscription on your account for products that support the
    mode. The current CS:GO client does not use it.
  </Accordion>

  <Accordion title="Can I buy it before subscribing to CS2?">
    Yes. The Developer mode term starts immediately, even if you do not have
    a CS2 subscription yet. You need that subscription to use its tools in CS2.
  </Accordion>

  <Accordion title="My CS2 subscription ended">
    Developer mode keeps its own expiry date and does not pause. Renew CS2 to
    continue, and renew Developer mode too if its term has expired.
  </Accordion>

  <Accordion title="Can I get my NLE back?">
    If you bought Developer mode by mistake, open a support ticket. Refund
    requests are reviewed individually; a refund is not automatic.
  </Accordion>

  <Accordion title="My Developer mode was revoked">
    Check the stated reason. You can appeal through Website Support with the
    relevant details and evidence. Access can be granted again only by a
    separate support decision; opening a ticket does not restore it automatically.
  </Accordion>
</AccordionGroup>
