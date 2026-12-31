> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PublishedFileDetails"
navbar: dynamic
asidebar: hide
---
# PublishedFileDetails

Protobuf message in module `steammessages_publishedfile.steamworkssdk`.

## Summary

- Kind: `message`
- Module: `steammessages_publishedfile.steamworkssdk`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `result` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `publishedfileid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `creator` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `creator_appid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `consumer_appid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `consumer_shortcutid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `filename` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `file_size` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `preview_file_size` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `file_url` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `preview_url` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `youtubevideoid` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `url` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `hcontent_file` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `hcontent_preview` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `title` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `file_description` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `short_description` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `time_created` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `time_updated` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `visibility` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `workshop_file` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `workshop_accepted` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `show_subscribe_all` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `num_comments_developer` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `num_comments_public` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `banned` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `ban_reason` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `banner` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `can_be_deleted` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `incompatible` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `app_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `file_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `can_subscribe` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `subscriptions` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `favorited` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `followers` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `lifetime_subscriptions` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `lifetime_favorited` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `lifetime_followers` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `views` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `image_width` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `image_height` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `image_url` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `spoiler_tag` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `shortcutid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `shortcutname` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `num_children` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `num_reports` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `previews` | [PublishedFileDetails\_Preview](/cs2/dumped_data/protobuf/steammessages_publishedfile.steamworkssdk/PublishedFileDetails_Preview)\[\] | - | - | - | - |
| `tags` | [PublishedFileDetails\_Tag](/cs2/dumped_data/protobuf/steammessages_publishedfile.steamworkssdk/PublishedFileDetails_Tag)\[\] | - | - | - | - |
| `children` | [PublishedFileDetails\_Child](/cs2/dumped_data/protobuf/steammessages_publishedfile.steamworkssdk/PublishedFileDetails_Child)\[\] | - | - | - | - |
| `kvtags` | [PublishedFileDetails\_KVTag](/cs2/dumped_data/protobuf/steammessages_publishedfile.steamworkssdk/PublishedFileDetails_KVTag)\[\] | - | - | - | - |
| `vote_data` | [PublishedFileDetails\_VoteData](/cs2/dumped_data/protobuf/steammessages_publishedfile.steamworkssdk/PublishedFileDetails_VoteData)? | - | - | - | - |
| `time_subscribed` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPublishedFile\_GetDetails\_Response](/cs2/dumped_data/protobuf/steammessages_publishedfile.steamworkssdk/CPublishedFile_GetDetails_Response) | `publishedfiledetails` | steammessages\_publishedfile.steamworkssdk | - |
| [CPublishedFile\_GetUserFiles\_Response](/cs2/dumped_data/protobuf/steammessages_publishedfile.steamworkssdk/CPublishedFile_GetUserFiles_Response) | `publishedfiledetails` | steammessages\_publishedfile.steamworkssdk | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steammessages\_publishedfile.steamworkssdk | [PublishedFileDetails](/deadlock/dumped_data/protobuf/steammessages_publishedfile.steamworkssdk/PublishedFileDetails) | class | differs |

