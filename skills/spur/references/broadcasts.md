# Broadcasts

A broadcast sends one approved WhatsApp template to everyone in one or more segments. It is the only
right way to message more than one person.

## The order

1. `channels_list` with `channelType: "whatsapp"`. Pick the number the user means; ask if there are
   several and they did not say. Note the channel's `provider`, which decides how media is passed (step 4).
2. **Audience.** Find an existing segment with `segment_search`, or build one:
   - Spur segment (tags, message activity, workflows, website activity, custom fields): read
     `segment_filters_catalog`, then `segment_validate`, then `segment_create`.
   - Shopify segment (orders, spend, products, Shopify customer tags): read
     `shopify_segment_query_reference`, then `shopify_segment_validate`, `shopify_segment_create`, then
     `shopify_segment_sync` so Spur sees it.
   - For rolling windows ("not ordered in the last 30 days") use a relative value such as `30:d` with
     condition `last` or `not_last`, never a fixed date.
   - Check the size with `segment_size` (or `validation.audienceCount`). Never launch to a segment of 0.
     Shopify segments can be included but not excluded.
3. **Template.** `template_search` for an APPROVED template on that channel. If none fits, write one
   (below). A broadcast cannot use a draft or a template still in review.
4. **Media.** If the template has an image, video or document header, upload it with
   `whatsapp_media_upload`. For an INFOBIP channel pass the returned link (`image.link`); for every other
   provider pass the returned media id (`image.id`). `broadcast_launch` refuses the wrong one.
5. `broadcast_create` with the channel, template, variable values and segments. Use `broadcast_update` for
   changes and to set a send time.
6. **Confirm**, then `broadcast_launch`. Show the user: template text with variables filled, channel number,
   segments with their sizes, exclusions and send time (now or scheduled). Launch only on a clear yes. A
   launch cannot be taken back.

## Templates

- `template_requirements` first, then `template_create_draft`. Edit a draft with `template_update_draft`.
  Approved and rejected templates cannot be edited: create a new one.
- Image, video or document headers: upload with `whatsapp_template_media_upload` and set
  `example.header_handle`. A URL or media id there is refused at submission.
- Marketing templates must carry an opt-out line, for example "Send STOP to stop receiving marketing
  messages."
- Meta decides the category (marketing, utility, authentication). Read `template_category_guidelines`
  before you pick one and write the copy. Do not promise the user a category.
- `template_submit_for_review` sends it to Meta. Review usually takes minutes, sometimes longer.
  `template_refresh` pulls the latest status from Meta.

## Contacts from a file

1. `customer_import_csv_validate` with the file, fix what it reports, then `customer_import_csv_start`.
2. `customer_import_csv_status` until it finishes.
3. For a broadcast to exactly that list: `contact_tag_search` with query `Imported on`, then one Spur
   segment on that tag. Never list hundreds of phone numbers inside segment rules.

## Results

- `broadcast_search` to find a broadcast by name or status.
- `broadcast_analytics` for one broadcast: delivered, opened, clicked, cost and revenue.
- `broadcast_overview_stats` for workspace totals over a period.
- `broadcast_recipients` for who got it, filtered by `sent`, `delivered`, `opened`, `clicked` or `failed`.
  Use it when the user asks why someone did not receive a message.
