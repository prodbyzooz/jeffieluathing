> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: Publishing on the Market
description: Create a market item, upload and submit a build for review, and choose its price, visibility, and source access.
icon: store
sidebar_position: 3
---

# Publishing on the Market

A finished extension is sold or shared as a **market item**. Create the item
on the market, upload a build from the cheat, then submit it for review from
the item page. Uploading the files alone does not publish them.

Publishing and updating CS2 scripts and libraries requires active
[Developer mode](/cs2/product/developers/developer-mode), including for free
items. You also need an active CS2 subscription to develop and test them in
the client. Buying Developer mode does not guarantee moderation approval.

## Create the item

On the market, open **My items → New item**, choose **CS2** or **Deadlock** and
the type **Script**, give the item a name, and accept the market rules.

<Frame>
  <Image src="/images/cs2/developers/market-new-item.webp?v=1e87a732" alt="New item dialog with CS2 and Script selected" width="2000" height="1117" placeholder="data:image/webp;base64,UklGRjAAAABXRUJQVlA4ICQAAAAwAQCdASoQAAkAAsBMJaQAA3AA/vcTqqPKo7GM7OQ4gQ744AA=" />
</Frame>

The item starts empty: its files come from the cheat.

### Scripts and libraries

To publish a **library**, press **Make it a library** on the item page. Other
extensions load a library with `require` and list it in their requirements as
`neverlose/<name>`. A market library is free and open source.

## Upload a build

Test the extension locally first. Replace any `local/...` requirements with
published libraries before uploading; see
[Requirements](/cs2/api_reference/extensions/requirements#local-modules).

<Steps>
  <Step title="Choose the item" icon="upload">
    In [Manage Extensions](/cs2/product/developers/manage-extensions), press
    **Upload to Market** on your extension, choose the item to upload into, and
    press **Continue**. Check that the selected item belongs to this project.

    <Frame>
      <Image src="/images/cs2/developers/upload-choose-item.webp?v=42b1d062" alt="Publish to Market dialog listing your market items" width="1673" height="1335" placeholder="data:image/webp;base64,UklGRoAAAABXRUJQVlA4WAoAAAAQAAAADwAADAAAQUxQSDMAAAABR6AmABI2yvj4CEIGKxkR8Ypm9qAmkiQlOytn5WywgScFJHzDFxDR/wloC/J+UP6jBQkAVlA4ICYAAABQAQCdASoQAA0AAsBMJZwABAAAAP717FhOMgZ72bvy88KTDyAAAA==" />
    </Frame>
  </Step>

  <Step title="Review the changes" icon="file-diff">
    Check the files that changed since the approved build and press
    **Upload**. The button stays disabled if nothing changed since the last
    upload. If the previous build has not been published yet, the new one
    replaces it (**Overwrite**).

    <Frame>
      <Image src="/images/cs2/developers/upload-review.webp?v=0c4dde00" alt="Publish to Market review step for a first publish" width="1673" height="1335" placeholder="data:image/webp;base64,UklGRoAAAABXRUJQVlA4WAoAAAAQAAAADwAADAAAQUxQSDMAAAABR6AmABI2yvj4CEIGKxkR8Ypm9qAmkiQlOytn5WywgScFJHzDFxDR/wloC/J+UP6jBQkAVlA4ICYAAABQAQCdASoQAA0AAsBMJZwABAAAAP717AUpE0Eb2Xy87MVh5AAAAA==" />
    </Frame>
  </Step>

  <Step title="Send it for review" icon="send">
    Return to the item page on the market and use its **Update** action to
    submit the uploaded build as a new version. Check the resulting status
    on the item page.
  </Step>
</Steps>

**Not approved yet** means the item has not been approved. The message alone
does not confirm that your build has been submitted for review. Complete the
update action on the market after uploading the files.

Once the item is approved, distribute it under the price and visibility
settings you chose. New updates also go through review.

<Note>
  Before every upload the cheat saves a snapshot of the extension, so you can
  roll back to an earlier version from its
  [settings](/cs2/product/developers/manage-extensions#extension-settings).
</Note>

## Item settings

### Price

The price is set in the **Price** block and saved with **Save price**. It is
what users pay for this extension, separately from your Developer mode
subscription and their subscription to the Neverlose product.

| Option           | How the user pays                                           |
| ---------------- | ----------------------------------------------------------- |
| **Free**         | Nothing for the extension.                                  |
| **Lifetime**     | One payment, with no periodic renewal of the item purchase. |
| **Subscription** | For an access period offered by the item.                   |

Choose the available periods and prices in the item form. For subscriptions,
set a price for each enabled period and leave the others set to **Off**.
The product's and item's access terms still apply.

### Privacy and source

| Setting           | Options                                                                                                                                                                                                                 |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Privacy**       | **Private**: only you and moderators can open the item. **Unlisted**: it is outside the public catalog and accessible by link. **Public**: it is intended for the public catalog, subject to approval and market rules. |
| **Script source** | **Open**: users with access to the extension can read its source. **Closed**: the source is not provided through this setting.                                                                                          |

Visibility, price, and source access are separate settings. Anyone with an
unlisted link can open the item, and the link can be passed on. A paid item
still requires the appropriate purchase or subscription.

## Keep the item available

Keep the subscriptions required for your CS2 development and publication
active. If Developer mode expires, you cannot publish or upload updates until
you renew. After 14 days without renewal, CS2 Lua items are hidden from the
market; this does not erase their versions, approval, statistics, or purchases.

Existing users keep access under the item's and product's terms. If Developer
mode expiry was the only reason an item was hidden, renewal restores it
automatically without another review. Other restrictions must also be
resolved. See [Developer Mode](/cs2/product/developers/developer-mode#when-developer-mode-expires)
for the renewal rules.
