# competitors: the comparison set, suggestions and pins

One command for who the brand is up against: the pinned set and their intelligence, suggestions for who to pin, and pinning or unpinning (also `pin`, `unpin`).

## The comparison set

### When

"Who are we up against?", "what is Brand X doing", "who beats us on 'best trail shoe'", "slingso competitors".

### Calls, in order

1. `competitors_list`: the pins. Each row's `intelligence` is its latest snapshot on Starter and Growth (null before the first capture, and always null on Free).
2. `get_performance_summary`: Shelf Share and Purchase Likelihood for pinned competitors.
3. For one of your products: `products_get` → `competitor_intelligence`: each pinned competitor product's price, sellers and rating. When `available` is false, say once that it comes with the plan in `unlock`.
4. For "who else shows up": `observations_list` (recent, `limit` 50) and read the brands in the product rows.

### Tell the user

- The pinned set with their numbers beside yours, one line each. A pending pin: "reading their site". A refused one: its reason, once, with the fix.
- Brand intelligence: promotions and retailers, only what changed.
- Ads a pinned brand ran (`intelligence.ads`): in AI answers on Starter (weekly); in AI answers, on Google and on Meta on Growth (daily). Each says where it ran (`surface`: the assistant, `google_ads` or `meta_ads`), the headline and offer, and where it sends the shopper. In the order given: the ones still running first, then the newest; say "no ads seen" only when asked. Without `ads`, the plan doesn't include them: don't mention ads unless asked.
- Their Google and Meta ads on Growth (`intelligence.ad_libraries`): per platform, how many ads they run and how many are new this week, what their own ads promote and where they send shoppers, and who else advertises to their site ("other advertisers to their site": creators, affiliates). Lead with what changed; link an ad (`ad_url`) when the user wants to see it. Null: not read yet.
- Product intelligence: price by seller, discounts, stock and rating for pinned competitor products, only what changed.
- Ads run for a pinned competitor product (`ads` on its row): by its brand, a seller or a creator (`relation`), what they offered and where they send shoppers. A new ad or a new offer is a competitor's move: say what it is.
- When asked how fresh it is: `captured_at`, and `next_update_at` for when it next changes (weekly on Starter, daily on Growth).
- Unpinned brands that keep appearing: name up to three and offer one pin, default yes: "Pin Brand X?"

Never promise or describe numbers, scores or Narrative Accuracy for competitors as a result of pinning or reading their sites.

## Suggestions

### When

"Who should we pin?", "suggest competitors", "who are we missing?". Every plan.

### Calls, in order

1. `competitors_list` (what's pinned) and `observations_list` (recent, `limit` 50): the brands the AI Shopping Channel puts forward that aren't pinned, most frequent first. Only brands the recorded answers name: never add one from your own knowledge.
2. Name up to five, each with how often it showed up and the link the answers gave for it (the brand's site, or the product's page), so the user can see it is the right one. Ask one question, default yes: "Pin Brooks (brooksrunning.com) and Hoka (hoka.com)?" Nothing recorded yet: say so and offer to check now.
3. Act on each answer:
   - Yes: pin it with that link (below).
   - "That's not their page" or another link given: pin it with the user's link instead.
   - "Not a competitor": `competitors_dismiss` with its `name` (and `url`; `product_id` for a product). Slingso stops offering it. Only on the user's word.
   - No answer for one: leave it; it stays in the suggestions.
4. To leave them for the team to decide on the dashboard instead, `competitors_suggest` with their names (and a `url` when you have one); a person pins or dismisses each.

## Sellers to confirm

### When

A note from Slingso says seller pages wait to be confirmed, the user asks "where are we sold", "which sellers do you have for X", "confirm sellers", or right after a product is pinned or added. Every plan.

### Calls, in order

1. `sellers_to_confirm`: for each of the workspace's own products and each pinned competitor product, the seller pages Slingso found and has not been told about.
2. Show one product at a time as a short numbered list: the seller, what its page shows, the price, the link. Mark a row whose `sure` is false as "not sure". Then ask one question, the sure ones as the default: "Which of these sell Men's Vaayu Tights? 1 and 2 look right."
3. `confirm_sellers` for that product: `shown` is every id you listed, `approved` the ones the user said yes to (empty when none).
4. `still_reading` above zero: say more are being read and offer to look again in a minute.

### Tell the user

- Say what they get, in a line: for their own product, the right price, promotions and stock at each seller; for a competitor, sharper intelligence on it.
- After confirming: how many were confirmed, and that Slingso reads them from now on.

### Rules

- Never call `confirm_sellers` before the user has seen the list and answered. Never decide for them, not even for rows marked sure.
- Only ids from `sellers_to_confirm`. A seller the user names that isn't listed can't be added here; say so.
- Don't describe confirming as helping Slingso or as a task Slingso needs done.

## Pin and unpin

### When

"Pin Hoka", "watch Brand X's trail shoe", "pin this" with a link, "slingso pin ...", or the user dismisses or reorders pins.

### Calls, in order

1. Brand or product? A brand pin compares brands across the workspace. A product pin compares against one of your products. If unclear, ask once: "Pin Hoka as a brand?"
2. For a product pin, find the product: `products_list`. With one product, use it.
3. Get the link, and say which link you are pinning so the user can stop you if it is the wrong page. A pin is identified by its URL: the brand's website for a brand pin, the product's page on any store (the brand's own site, Amazon, Target …) for a product pin. Use the link the user gave, or the website Slingso gave (onboarding's proposal). Otherwise ask once: "What's the link to Hoka's site, or the product page?" Never supply a website from memory.
4. `competitors_pin` with `url` (and `name` if you have it; `product_id` for a product pin; `brand` for a product pin's brand). Several at once: one call with every item.
5. Relay the result in one line. A pin returns at once: pinned, or say only "Slingso is reading their site." For a product pin, Slingso then looks for where it is sold: offer "Sellers to confirm" (above) a minute later, or when a note says pages wait. A pin that's refused after the read shows its reason on the competitors list; relay it the next time the list comes up.

Unpin: `competitors_list`, find it, `competitors_unpin`.

### What each plan does with a pin

- Every plan: Slingso places the link in the background (it reads the page once if it has to), merges it into the real brand or product, then pins it. The link wins: a site on another domain than the brand Slingso knows by that name is a different brand. Say "pending" plainly while it is pending; don't explain the mechanism unless asked.
- Every plan: each pin is scored beside you (Shelf Share and Purchase Likelihood).
- Starter and Growth, once read: a brand pin gets brand intelligence (its story, its retailers and its promotions), a product pin product intelligence (price on its own site and at its top 5 sellers, discounts, stock). Weekly on Starter; on Growth its site daily, its sellers weekly. Starter also gets the ads pinned brands run in AI answers (weekly); Growth adds their Google and Meta ads (daily).

Up to 5 brand pins per workspace and 5 product pins per product, on every plan. The error says so when a cap is hit.

A brand pin needs the brand's own website. A link to a product page pins that product's brand. A site that isn't an online store is refused: "That doesn't look like an online store's site."

## If it fails

- No pins: "No competitors pinned. Pin the brands that keep showing up?"
- A refused link (can't tell what it is, not an online store, a brand's home page on a product pin, cap reached): relay the reason and the fix.
- `product_id` not found: list the products and ask which one.
- 403 for role: "Only an editor or the owner can change pins."
