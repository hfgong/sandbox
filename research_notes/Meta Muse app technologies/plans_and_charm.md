# Meta Muse: subscription plans and the Muse Charm device (as of 2026-12-10)

Source labels: **[M]** Meta primary, **[V]** Verizon primary, **[P]** press, **[G]** third-party guide, **[C]** community. "Reader" = Meta page body retrieved through a text reader proxy because the direct page returned only a title. "Snippet" = seen only in a search-result summary, not on the opened page.

## A1. Plan prices, weekly Muse-token allowance, reset, top-ups

### Takeaway
Meta's help page confirms Power $20/month (500M Muse tokens/week) and Maximum $100/month (3B/week) and adds a per-day phone-call cap; the free allowance, token multipliers, top-up pack prices and non-USD/JPY prices are not published.

### Cited Findings

| Item | Free | Power | Maximum | Label / date |
|---|---|---|---|---|
| Price (USD, monthly) | $0 | $20 | $100 | [M] reader, 2026-12-10 — [Meta help](https://www.meta.com/help/subscriptions/1021145227643680/) |
| Weekly Muse tokens | "available for free with a usage limit" (no number) | "500M Muse tokens per week" | "3B Muse tokens per week" | [M] same page |
| Phone calls by Muse | not stated | "10 phone calls per day" | "20 phone calls per day" | [M] same page |
| Annual plan | none | none | none | [G] 2026-09-30 — [usecarly](https://www.usecarly.com/blog/meta-muse-pricing/) |
| Japan price | — | ¥3,499 (app, 2026-10-26); ¥2,799 in launch press | ¥16,990 (app); ¥13,990 in launch press | [G] conflict noted — [SmartScope](https://smartscope.blog/en/blog/meta-muse-1-billion-referral-tokens-weekly-limits-2026/) |

- Free allowance "about 100M/week" has three different attributions: Zuckerberg's launch post via Gizmodo ([usecarly](https://www.usecarly.com/blog/meta-muse-pricing/)); a Zuckerberg interview with Alex Heath via The Neuron ([SmartScope](https://smartscope.blog/en/blog/meta-muse-1-billion-referral-tokens-weekly-limits-2026/)); "third-party testers, not a Meta figure" ([openclawdatabase](https://openclawdatabase.com/meta-muse/pricing/index.md)). [G]
- Top plan name: "Maximum plan" on the help page as retrieved 2026-12-10 ([Meta help](https://www.meta.com/help/subscriptions/1021145227643680/)); a guide checked 2026-09-27 says the help centre called it "Max" ([openclawdatabase](https://openclawdatabase.com/meta-muse/pricing/index.md)). [M] vs [G]
- Reset: the app shows a date ("Weekly limit resets on October 31"); unused allowance does not roll over ([SmartScope](https://smartscope.blog/en/blog/meta-muse-1-billion-referral-tokens-weekly-limits-2026/)). Guides disagree on whether the day is tied to sign-up ([openclawdatabase](https://openclawdatabase.com/meta-muse/pricing/index.md)) or "a fixed day" ([usecarly](https://www.usecarly.com/blog/meta-muse-pricing/)). [G]
- What a Muse token is: no definition. Meta's help says different requests, models, tools and context lengths use different amounts; no multipliers given ([SmartScope](https://smartscope.blog/en/blog/meta-muse-1-billion-referral-tokens-weekly-limits-2026/)). [G citing M]
- Extra tokens: Free users can make a one-time purchase at the limit; subscribers can buy on top; "purchased tokens never expire"; pack prices not listed (updated 2026-12-05) ([ToolColumn](https://www.toolcolumn.com/learn/meta-muse-usage-limits-by-plan)). [G citing M] Earlier guides said no top-up existed ([usecarly](https://www.usecarly.com/blog/meta-muse-pricing/), 2026-09-30) — consistent with top-ups arriving later.
- Referral: code entered within 48 h of sign-up gives 1B "additional tokens" to both sides, shown with "No expiration date"; each code works 20 times ([SmartScope](https://smartscope.blog/en/blog/meta-muse-1-billion-referral-tokens-weekly-limits-2026/); [usecarly](https://www.usecarly.com/blog/meta-muse-pricing/)). [G]
- Billing: renews monthly on purchase date, cancel any time, must be "18 or the age of majority in your country", Meta account needed; sold at muse.ai and in the mobile app; "in limited testing"; benefits "may vary by region and account" ([Meta help](https://www.meta.com/help/subscriptions/1021145227643680/)). [M]
- Card: a payment card is required to get started, even on Free ([TechCrunch, 2026-09-08](https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/)). [P]
- Markets: US at launch ([TechCrunch](https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/)); then Canada, Japan 2026-10-23, Singapore 2026-10-27, Australia 2026-11-17, UK 2026-11-23 (18+); Meta's Japanese help lists USD only ([ToolColumn](https://www.toolcolumn.com/learn/meta-muse-usage-limits-by-plan)). [G]

### Inferences
- Maximum is 6x the tokens for 5x the price, but only 2x the phone calls.
- Power works out to $0.04 per 1M weekly tokens over a 4-week month; this is not a published token price.

### Gaps
- No published CAD, GBP, EUR or SGD prices found; no EU launch found. Top-up pack prices and the iOS v12.0 (2026-10-17) top-up date from the brief were not confirmed. No student, trial, family or bundle offer found.

## A2. Models and reasoning modes per plan

### Takeaway
Free runs on Muse Spark; paid upgrade screens say "Runs on Muse Wonder"; Wonder Full is not in the Muse app plans. No per-plan model picker or effort-level table is published.

### Cited Findings
- Launch: Muse "runs on Meta's Muse Spark model" ([TechCrunch, 2026-09-08](https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/)). [P]
- Muse Wonder and Wonder Full announced 2026-10-12 ([tech-insider](https://tech-insider.org/meta-muse-wonder-ai-model-launch-2026/)). [P]
- Power and Maximum upgrade screens carry a "Runs on Muse Wonder" label (app, 2026-10-26) ([SmartScope](https://smartscope.blog/en/blog/meta-muse-1-billion-referral-tokens-weekly-limits-2026/)). [G]
- Artificial Analysis lists "Muse Power" $20 with best model "Muse Spark 1.3 (max)" (undated; conflicts with the Wonder label, possibly stale) ([Artificial Analysis](https://artificialanalysis.ai/agents/chatbots/muse)). [G]
- 2026-11-06: Wonder-trained memory and focus features came to "specialized models in Muse and Meta AI", not Wonder itself ([tech-insider](https://tech-insider.org/meta-muse-wonder-ai-model-launch-2026/)). [P]

### Gaps
- Zuckerberg's 2026-10-21 statement (Spark free default, Wonder "in the paid tier") was not located. Instant / Thinking / Contemplating are documented for Muse Spark in the Meta AI app (snippet only); no source maps them to Muse plans. Ember use inside the app is not documented.

## A3. Other per-plan features and limits

### Takeaway
Sources agree plans differ in volume, not features; the only published per-plan differences are tokens and phone calls per day.

### Cited Findings
- "Both paid plans include the same features and platforms" ([openclawdatabase](https://openclawdatabase.com/meta-muse/pricing/index.md), 2026-09-27). [G]
- All three tiers: connectors, Mac app, WhatsApp access, memory, Sentinel approval agent, Link by Stripe checkout; one Gmail and one Outlook account per connector; per-action approval ([usecarly](https://www.usecarly.com/blog/meta-muse-pricing/), 2026-09-30). [G]
- Muse Secure VM with its own browser; Sentinel isolated on the same VM; Link by Stripe purchase protections; Shop Pay and 1Password "coming soon" ([TechCrunch](https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/)). [P]
- Background work continues with the app closed; shared secure browser or personal Chrome via extension; Charm voice, meeting notes and background tasks draw on the same allowance ([ToolColumn](https://www.toolcolumn.com/learn/meta-muse-usage-limits-by-plan)). [G]

### Gaps
- Not published per plan: sub-agent or parallel-task counts, scheduled-task limits, Spaces, voice/avatar minutes, image/video quotas, VM storage, speed priority, early access, Confidential VM, family/team sharing, small-business features.

## A4. Meta One, Muse Code, Model API

### Takeaway
Three separate price lists: Muse app (tokens/week), Muse Code (prompts per 5 hours), Meta One (social and Meta AI perks). No source shows shared allowances.

### Cited Findings

| Muse Code plan | Price/month [G] | Allowance [M] | Wonder Full [M] |
|---|---|---|---|
| Everyday Usage | $5 | 10–50 prompts per 5 h; Ember, Spark, Wonder, Image | no |
| High Usage | $15 | 5x | no |
| Power Usage | $50 | 20x, early access | yes |
| Maximum Usage | $200 | 80x | yes |

- Allowances and models: [Meta dev docs](https://dev.meta.ai/docs/muse-code/subscriptions.md) (no prices on that page; one allowance covers coding, image and 3D; five-hour and weekly limits; Contributor mode on by default, trains on content). Prices: [ToolColumn](https://www.toolcolumn.com/learn/meta-muse-usage-limits-by-plan); [tech-insider](https://tech-insider.org/meta-muse-wonder-ai-model-launch-2026/).

| Model API (USD per 1M tokens) [M] | Cached | Input | Output |
|---|---|---|---|
| muse-wonder-1.0 (preview) | $0.20 | $4.00 | $20.00 |
| muse-spark-1.3 / 1.2 / 1.1 | $0.15 | $1.25 | $4.25 |
| muse-spark-1.3 / 1.2 contributor | $0.002 | $0.10 | $0.20 |
| muse-ember-1.1 | $0.002 | $0.07 | $0.35 |
| muse-ember-1.0 (≤200K / >200K input) | $0.004 / $0.012 | $0.10 / $0.30 | $0.50 / $1.50 |

- Source: [Meta pricing and rate limits](https://dev.meta.ai/docs/pricing-rate-limits.md); Ember 1.1 free 2026-12-08 to 2026-12-15. Context 1,048,576 tokens for Wonder and Spark ([Meta models](https://dev.meta.ai/docs/models.md)).
- Meta One: Instagram Plus $3.99, Facebook Plus $3.99, WhatsApp Plus $2.99, Core $7.99, Premium $19.99; business Essential from $14.99, Advanced $49.99, Expert $149, Max $499; the post does not mention the Muse app ([Meta newsroom, Sept 2026](https://about.fb.com/news/2026/09/introducing-meta-one-subscription-service-more-features-ai/amp/)). [M]
- A Muse subscription does not include API access ([openclawdatabase](https://openclawdatabase.com/meta-muse/pricing/index.md)). [G]

### Gaps
- Business Insider Japan reportedly says the Muse app is excluded from Meta One (snippet only).

## A5. Running out, and how long allowances last

### Cited Findings
- Free: upgrade or wait until "your free usage limit refreshes" ([Meta help](https://www.meta.com/help/subscriptions/1021145227643680/)). [M]
- Options at limit: Free — upgrade, buy tokens or wait; Power — upgrade, buy or wait; Maximum — buy or wait ([ToolColumn](https://www.toolcolumn.com/learn/meta-muse-usage-limits-by-plan)). Agent pauses, no automatic billing ([usecarly](https://www.usecarly.com/blog/meta-muse-pricing/)). [G]
- Gizmodo test: website, fifty theme tunes, three browser games and a fake Mac desktop used 6% then 11% of the free week ([usecarly](https://www.usecarly.com/blog/meta-muse-pricing/)). [P via G]

### Gaps
- No Reddit or Hacker News burn-rate reports retrieved. No report of model downgrade or throttling at the limit.

## B1. Muse Charm specifications

### Takeaway
Meta's store page gives a full sheet except chip, battery capacity, materials and bands.

### Cited Findings
All [M], [Meta store page](https://www.meta.com/muse-charm/charm/) (reader, 2026-12-10) unless noted.

| Spec | Value |
|---|---|
| Size / weight | 53.6 × 53.4 × 21.9 mm; 72 g |
| Colour | Smoke (translucent shell) |
| Display | OLED, 466 × 466, 36 × 36 mm active area, up to 2,000 nits; "2-inch" per [newsroom](https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/amp/) |
| Memory / storage | 4 GB RAM; 64 GB |
| Cameras | 9 MP rear "worldview", 5 MP front; video to 1080p30 |
| Audio | 3-mic array; built-in speaker |
| Controls | Round button with fingerprint sensor (up to three prints per [Bloomberg via Emergent](https://emergent.sh/news/meta-muse-charm-299-ai-gadget-tested-phone)), split volume button, touchscreen, strap anchor ([Meta help](https://www.meta.com/help/muse-charm/1841581116861280/)) |
| Connectivity | 5G RedCap (Verizon), Wi-Fi 6 (2.4/5 GHz), Bluetooth 6.0, GPS |
| Battery / charging | "Up to 24 hours"; USB-C; cable and adapter not included |
| Protection / warranty | IP54; one-year limited warranty |
| In box | Charm, carry strap, reference guide |

- eSIM: deleting the eSIM removes service ([Verizon FAQ](https://www.verizon.com/support/muse-charm-faqs/)). [V]
- Conflict: Bloomberg's review says no lanyard is included ([Emergent](https://emergent.sh/news/meta-muse-charm-299-ai-gadget-tested-phone)); Meta lists a carry strap.

### Inferences
- A 36 mm square panel has a 50.9 mm (2.0 in) diagonal, matching "2-inch".

### Gaps
- Chip, mAh, charge speed, materials, 5G bands, other sensors not published. No teardown found.

## B2. Price, channels, service plan

### Cited Findings
- $299, or from $24.92/month at 0% APR; Case and Strap $34.99; "Extended returns" (no window); delivery estimate 2026-12-12 for orders on 2026-12-10 ([Meta store page](https://www.meta.com/muse-charm/charm/)). [M]
- On sale 2026-12-01 in the Muse app, Meta stores from Thursday 2026-12-03 ([Emergent](https://emergent.sh/news/meta-muse-charm-299-ai-gadget-tested-phone)); newsroom says on sale "earlier this week", Meta Lab stores "while supplies last", US, 18+, limited first run ([newsroom](https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/amp/)). [P]/[M]
- Cellular: free 12 months from activation, then disconnects automatically; data-only; 15 GB high-speed per month then 1 Mbps; US only; no calls, texts or 911; activated in the Meta AI app on a paired smartphone; plan not transferable ([Verizon FAQ](https://www.verizon.com/support/muse-charm-faqs/)). [V] Activate by 2027-12-31 ([ToolColumn](https://www.toolcolumn.com/learn/meta-muse-usage-limits-by-plan)). [G]
- Year-2 price: not published ([Light Reading, 2026-12-07](https://lightreading.com/5g/verizon-goes-on-charm-offensive-with-5g-for-meta-s-personal-ai-agent)). [P]
- Charm adds no separate agent quota ([ToolColumn](https://www.toolcolumn.com/learn/meta-muse-usage-limits-by-plan)). [G]

### Inferences
- The "paid plan required" after 12 months is a cellular plan; no source says a paid Muse plan is needed.

### Gaps
- No sell-out report, first-run size or sales figure found.

## B3. What it does and does not do

### Cited Findings
- Press the fingerprint button, then speak or show; cameras capture only when asked or on a screen tap ([newsroom](https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/amp/)). [M]
- Notes are user-initiated; the Charm "does not listen on its own" ([Meta store page](https://www.meta.com/muse-charm/charm/)). [M]
- Bluetooth audio to AI glasses or earbuds; avatar, pinball, fidget spinner, puzzle ([newsroom](https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/amp/)). [M]
- Works: food orders, bookings, email drafts, Instagram Stories, meeting summaries. Missing: dialer, calls, video chat, WhatsApp sending, Uber/Lyft, iCloud Mail, find-my-device; iMessage only drafts on the iPhone; Spotify only for music; lag on weak signal ([Emergent](https://emergent.sh/news/meta-muse-charm-299-ai-gadget-tested-phone)). [P]
- Phone needed for setup only; fingerprint data stays on device; voice conversations for Charm "coming soon" per a November Meta post ([eesel](https://www.eesel.ai/blog/en/meta-muse-charm-review.md)). [G]

### Inferences
- Dependence on connectivity points to a thin client; no source confirms or denies an on-device model.

### Gaps
- Wake word, privacy LED, fingerprint payment approval, Apple Watch or CarPlay pairing: not documented.

## B4. Reception

### Cited Findings
- Bloomberg: "imperfect but promising glimpse", "version zero"; no exclusive features over the app on phone or Apple Watch ([Emergent](https://emergent.sh/news/meta-muse-charm-299-ai-gadget-tested-phone)). [P]
- TechRadar headline: "fun, useful, and not at all weird" (body not retrieved) ([TechRadar](https://www.techradar.com/ai-platforms-assistants/i-just-met-metas-muse-charm-this-pocket-sized-home-for-your-ai-avatar-is-fun-useful-and-not-at-all-weird)). [P]
- CCS Insight's Ben Wood: an "art of the possible"; privacy concerns given Meta's reputation ([Light Reading](https://lightreading.com/5g/verizon-goes-on-charm-offensive-with-5g-for-meta-s-personal-ai-agent)). [P]
- Hacker News: "I'm not sure I understand the advantage of this over using the app?"; Humane AI Pin comparison ([eesel](https://www.eesel.ai/blog/en/meta-muse-charm-review.md)). [C via G]

### Gaps
- No Verge, WIRED, Engadget, 9to5Mac or MKBHD review, teardown or security analysis found.

## B5. Roadmap

### Cited Findings
- Case and Strap bundles (Charcoal, Coral, Mint, Denim, Ivory) "early next year"; "our first device made just for Muse" ([newsroom](https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/amp/)). [M]
- Select international markets "could follow next year" ([Emergent](https://emergent.sh/news/meta-muse-charm-299-ai-gadget-tested-phone)). [P]

### Gaps
- Alan Dye attribution (Fast Company returned 403), the 2026-12-07 newsroom post, Meta executive quotes and sales figures were not retrieved.
