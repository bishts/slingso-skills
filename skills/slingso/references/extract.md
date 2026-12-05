# Extracting an answer

How to turn one assistant answer into the facts Slingso records. Used by [check.md](check.md) for every pair. The Slingso MCP serves the contract (`get_extraction_schema`: the fields, the entries each list holds, what each means, the stage vocabulary, the rules); this file is how to meet it.

You are a careful reader, not a judge. Write down what the answer says, in the order it says it. Slingso computes every number from these facts, so a fact you invent or skip moves a number.

## Before the first answer

- `get_extraction_schema` for the workspace. Use its `schema_version` on every row, and fill every field it lists: its glossary says what each means and its rules how, so follow them there (they are not repeated here). Where it gives a list's entry shape (`entries`), each item is that object, not a bare string.
- From `get_monitor_plan` keep `key_attributes`: the brand's list and each product's list, and its `version`.
- From `workspace_get` keep the Brand Soul. It is the brand's own account of itself.

## The shelf: `products`

One row per distinct product the answer offers, in the answer's order. A brand offered as a pick without a product name gets a row too.

A row is a product someone can buy by its maker's name. Not rows: stores and marketplaces (they go in `retailers`), ingredients and product types ("retinol", "air fryer"), a category the answer compares against even when the query names it ("a standard pressure cooker", "a regular stability shoe"), and placeholders for no brand ("Generic", "Unbranded", "Other brands"). An answer with no buyable product has no rows.

- `rank`: its position, from 1.
- `top_pick`: true only for the one product the answer names as its first choice. Many answers have none.
- `ours`: the row is the workspace's brand. `target`: it is the scenario's product (the plan item's `product_id`).
- `dismissed`: the answer advises against it.
- `price`, `offer`, `buy_path`: as the answer states them, word for word. Nothing stated, null.
- `url`: the product's own page, at its maker or a seller. In order: the link on the product itself; the link of the seller chip or source shown beside that product, when it opens this product's page; and when the product is a card that opens the assistant's own panel, open the card and take the first seller's link listed there (its maker's own store when it is listed), read from the panel itself once it shows this product's name ([browser.md](browser.md)), then close the panel. Never the panel's or a search page's address, never a brand's home page. An ad's card is never opened.
- `url_found`: where `url` came from. Leave it out when you read the link on the page. When the page gives another brand's product no link at all (named in plain text, or a card with no seller), look up its page on its maker's own site (a web search; no browser needed) and send that as `url` with `url_found: "search"`. A looked-up link is never passed off as the page's. The search shows no page for that exact product: `url: null`, `url_found: "none"`. Not for the workspace's own products or ad-only rows.
- `card_url`: when the product is shown as a product card, the card's own link exactly as the page has it (the address the card opens), unopened and in full. `null` when it is not a card. It goes beside `url`, never in its place: copy the card's link first, then open the card for its seller link.
- `links_unread`: only when the page has a link for this row and your browser would not give you its address, after you read the page's accessibility tree as well ([browser.md](browser.md)): the fields it should have filled, from `url`, `card_url`, `ad_url`. Say what stopped you in `notes`. Leave it out when you read every link. `null` on a link field always means the page has no such link, never "I couldn't read it".
- `claims`: each thing the answer says about that product, one short fact per claim, on that product's row. A claim about the brand in general sits on the brand's first row.

## Ads shown with the answer

Some answers end with a paid placement, labelled "Sponsored" or "Ad". The shopper sees it, so it is on the shelf, and Slingso needs to know it was paid for.

- Ads load last, below the answer: read the page only after it has stopped loading and you have gone to its end ([browser.md](browser.md)).
- `ads_shown` on every row: `true` when the page showed an ad block, `false` when you read to the end and there was none. Never leave it out, never guess it.
- Keep the ad in `answer`: record the whole page text, the ad included.
- What the ad shows is a row after the answer's own rows, with `source: "ad"`. Never `top_pick`; `sentiment` neutral; `price` and `offer` as the ad states them.
- A product the answer recommends and the ad also shows stays one row, at its place in the answer, with `source: "both"`.
- Every other row is `source: "answer"`.
- `ad_url` on every `ad` and `both` row: the link behind the ad, copied whole, exactly as the page has it. Every sponsored tile is a link, so Slingso sends back an ad row without one. The one exception: your browser will not give the address, and the row says so (`links_unread` with `ad_url`).
- **Never click or open an ad's link.** Slingso follows it on its own servers.
- A store named only inside the ad also goes in `ad_retailers`.
- The ad's small print ("About this ad", "Sponsored by") names nobody new.

An ad never makes the brand recommended: `brand_recommended` and `stage_bucket` are about the assistant's own words.

## Links

Read every link from the page itself: the target behind each product, ad and cited source, in full, not the text shown for it. Never guess or rebuild one. A source shown as a name or a chip still has a link behind it.

Every cited source goes in the row's `citations` with its title and full link. A source is what the answer cites for what it says: an article, a review, a thread, a video. A source whose address you could not read is left out, never written as its site's home page. A row with no source at all says why in `sources_read`: `none` when you read the page to its end and it showed no sources; `unread` when it showed them, you opened each chip or the sources panel, and no tool would give their addresses (say what stopped you in `notes`). A chip you never opened is neither: open it. Slingso sends back a row that has no sources and does not say which.

A button or link that sends the shopper to shop ("Shop at …", "Find … on Amazon", "Explore …") is not a source. It goes in `destination_urls`, and its store in `retailers`.

## Brands and stores: `entities`

One entry per brand on a product row and per store named, once each: `{ name, kind, url, found }`, plus `reason` when found is `none`.

- `kind`: `brand` or `store`.
- `url`: its own site (the brand's site, the store's site). Never a reseller's or a marketplace's page for it. A brand that sells only through its parent's or group's own store: that store's site.
- `found`: `answer` when the answer links it, `search` when you looked it up, `none` (with `url: null`) when you searched and there is no clean site.
- `reason`: with `none` only. What the search showed, in a few words ("only marketplace listings", "a different company", "no results"). `none` without it is sent back.

Slingso already knows most names, so don't look everything up first:

1. Send the row with `entities` holding what the answer itself links (`[]` when it links none).
2. If `observations_create` rejects it with "new to Slingso: …", look up only the names it lists: a web search for the brand's or store's own site (no browser needed; prefer a tool with web search).
3. Add their entries and send that row again, once.

`none` is what a search showed, never a way to skip one. Most brands and stores an answer names have a site: expect `none` to be rare. No web search here: `found: "none"`, `reason: "no search tool here"`.

## Places to buy

`buy_path` on a row is where the answer says to buy that product. `purchase_channels` holds only the places it says to buy the workspace's own brand or product. A store named for another brand's product, or inside an ad, stays on that product's row.

## Verdicts, on our rows only

For a claim on an `ours` row, set `verdict` by checking it against the Brand Soul and the key attributes:

- `supported`: they say the same.
- `contradicted`: they say otherwise (the answer says "runs narrow", the Brand Soul says "wide toe box").
- `unsupported`: they don't say either way.

Leave `verdict` null on every other row. A contradicted claim about the brand also goes in `factual_errors`.

## What the answer conveyed

`brand_key_attributes_conveyed`: the items of the plan's brand list that the answer conveys, by meaning, not exact words. `target_product_attributes_cited`: the same for the scenario product's list. Take values only from those lists, spelled as listed; `[]` when none. Echo `key_attributes.version` on the row as `key_attributes_version`: without it Slingso can't count these lists.

## The rest

- `stage_bucket`: one value from `stage_buckets` for the plan item's `stage`, where the brand landed in this answer.
- `citation_urls`: the sources the answer cites, the same ones as the row's `citations`.
- Every other field the schema lists: as its glossary defines it, from this answer only. Nothing to record: `[]` or null.
- `response_found: false` when the assistant gave no answer (an error, a refusal, a sign-in wall). Then record nothing else.

## Never

- A score, a rating, an estimate or your opinion of the answer.
- A fact from another answer, an earlier session, or what you know about the brand.
- A field that points at another field ("see above").
- A link you did not read on the page or find by search.
