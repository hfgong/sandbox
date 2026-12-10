# Muse agent app: connectors, tools, skills, memory (as of 2026-12-10)

Labels: **[M]** Meta-stated (primary page read) · **[3P]** third-party report/teardown (page read) · **[S]** snippet-only (search excerpt, page not read) · **[NF]** not found.
Scope: the Muse agent app (launched 2026-09-08), not the Meta AI app, except section 2c.

Source keys:
- M1 launch post 2026-09-08 https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/
- M2 Connect recap 2026-09-24 https://about.fb.com/news/2026/09/the-biggest-news-from-connect-2026/
- M3 Muse for Small Business 2026-09-29 https://about.fb.com/news/2026/09/introducing-muse-small-business/
- M4 safety post 2026-09-08 https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse
- M5 design post https://muse.ai/blog/how-we-designed-muse
- M6 security page https://muse.ai/security-and-privacy
- M7 Muse Wonder 2026-10-12 https://research.meta.ai/blog/muse-wonder
- M8 specialized models 2026-11-06 https://research.meta.ai/blog/specialized-models-for-muse-and-metaai
- M9 Spark 1.1 2026-07-09 https://ai.meta.com/blog/introducing-muse-spark-meta-model-api/
- T1 PostFast tracker (updated 2026-12-09) https://postfa.st/blog/meta-muse-connectors-list
- T2 Muse Connectors JP (daily in-app directory record, Japanese account) https://github.com/shingokmg/muse-connectors-jp
- T3 Muse Connectors Weekly (workspace export) https://github.com/tcong-aa/muse-connectors-weekly
- T4 TechCrunch 2026-09-23 https://techcrunch.com/2026/09/23/everything-new-coming-to-metas-ai-agent-muse/
- T5 Zapier guide 2026-09-30 https://zapier.com/blog/muse-ai/
- T6 mouse.dev teardown (Peter James, 2026-09-22) https://mouse.dev/blog/muse-runtime-export/
- T7 Chris Partridge archive (2026-09-27) https://chris.partridge.tech/data/meta-muse-instance-2026-09-26-archive/
- T8 cybergarage harness read (Satoshi Konno, 2026-11-13; inspected 2026-11-03; based on Muse self-reports) https://dev.to/cybergarage/inside-a-persistent-ai-agent-reading-muse-through-its-harness-59bd
- T9 leaked agent system prompt (undated, "Muse Spark 1.3") https://github.com/asgeirtj/system_prompts_leaks/blob/main/Meta/muse-agent/system_prompt.md
- T10 Simon Willison 2026-04-08 https://simonwillison.net/2026/Apr/8/muse-spark/

## 1. Connectors

### 1a. Counts
Meta has **not published** an exact connector count at any date. [M3] says "You can see the full list of available connectors in your Muse app settings."

| Date | Count | Basis | Label |
|---|---|---|---|
| 2026-09-08 (launch) | "dozens of partners" + entire Shopify catalogue | M2 (retrospective) | M |
| 2026-09-21 | 39 rows | T1 first version | 3P |
| 2026-09-29 | 58 confirmed + 18 announced | T1 | 3P |
| 2026-09-30 | "natively integrates with over 40" apps | T5 | 3P |
| 2026-11-03 | 66 connector CLIs in `/opt/hatch/bin/` | T8 | 3P |
| 2026-11-15 | 88 in-app directory | T2 | 3P |
| 2026-11-26 | 207 (T2) / 208 (T3) | T2, T3 | 3P |
| 2026-12-07 | 215 (both catalogs agree) | T1, T2 | 3P |
| 2026-12-09 | 337, in 16 directory sections | T1, T2 | 3P |
| 2026-12-10 | **339** (latest) | T2 | 3P |

Caveats: T2 is one Japanese account; directory varies by account/region/app version. The jump 215 -> 337 on Dec 9 (122 new) is recorded by one catalog only. Named by Meta in posts I read (counted from named items, lower bound): **32 distinct third-party services** (M1 3, M2 19, M3 15, de-duplicated), plus Instagram, Facebook/Pages and Meta ad accounts = 35.

Provenance of 208 connectors on 2026-11-26 [T3, 3P]: vendor_mcp 111, other_api_local 61, vendor_official_mcp 19, meta 16, test 1. T3 categories: productivity 41, business 26, social 10, health 8, wallet 3, unclassified 120.

### 1b. Enumeration by category
(M) = named in a Meta post; others from T1/T2 [3P]. Dates are "seen by".

| Category | Connectors |
|---|---|
| Meta apps (10-11) | Facebook, Instagram, Threads (auto-connected at launch); Instagram Messages, Threads Messages, Messenger; Meta Business Manager / Pages / ad accounts (M3, Sep 29); Shopping search; UCP checkout, Muse Mail (Nov 15); WhatsApp is a chat surface (M1), not listed as a connector |
| Email / calendar / contacts | Gmail, Google Calendar, Contacts, Tasks; Outlook Mail/Calendar/Contacts; Calendly (launch); IMAP Email (Nov 15); Superhuman Mail; HEY. Apple Calendar listed earlier but never seen in catalogs |
| Files / docs / work | Google Docs, Drive, Sheets, Slides, Forms (launch); Notion, Granola, GitHub, Box (M2); Asana, Dropbox, Figma, Slack, Zoom (M3); Evernote, Linear, Todoist, Airtable, Basecamp, Otter, Typeform, PandaDoc, Gamma, Readwise |
| Payments / wallet | Link by Stripe (M1, launch); Shop Pay, PayPal (M2 announced; in directory Nov 15); 1Password (M1 "coming"; Nov 15) |
| Commerce | Shopify catalogue + checkout (M2, launch); Shopify merchant (M3); Walmart (M2; Nov 22); Printify, Gumroad, Capital One Shopping; announced by Meta Sep 23 but not yet in directory: Best Buy, American Eagle, DICK'S, Fanatics, Gap, Michael Kors, Sephora, Ulta, Wayfair |
| Finance / business | Plaid ("Finances", launch); QuickBooks, Stripe, Klaviyo, HighLevel (M3); Xero (Dec 5); Mercury, Gusto; HubSpot, Zendesk, Ahrefs, Beehiiv |
| Health / fitness | Apple Health, Function Health, HealthEx, Peloton, Withings (launch); Health Connect (Nov 15); Eight Sleep, Zocdoc |
| Smart home / devices | Philips Hue, Tessie, Android SMS, Tailscale (launch) |
| Travel / local / events | Duffel, OpenTable, Ticketmaster (launch); Expedia (M2 "coming soon"; Nov 15); FlightAware, Google Travel, easyJet, Ryanair, ALL Accor; Luma, Fever |
| Food / delivery | Instacart (M2; Nov 15); Uber Courier, Gopuff, Sweetgreen, Grubhub (Dec 1), DoorDash (Dec 5) |
| Music / media / design | Spotify (launch); Apple Music, Adobe (Nov 25); Canva (M3); Runway, ElevenLabs, Descript, Krea |
| Developer / automation | GitHub, Vercel, Zapier, Lovable (Sep 29), Replit, Cloudflare, Wix, IFTTT; "Custom Connector" (launch) |
| Regional | Japan: Mercari, Money Forward ME, Ticket Pia, Agoda; Singapore: Grab, ShopBack (Shopee, Lazada, Singapore Airlines announced); UK: Argos, Debenhams, JustPark; France: Carrefour; LatAm: Rappi, Despegar; Middle East: Careem |

### 1c. Permissions, custom connectors, MCP, developer program
- Per-connector permissions, revocable; credentials in a Secure Credentials Store; OAuth tokens "stored in your VM"; agent sees surrogate tokens only; Sentinel returns allow / deny / ask; grants are one-time, session-, task-, time-scoped or perpetual. [M4, M6]
- Connector tools must be classed Read / Write / Sensitive write (Meta Connector Guidelines as reported by T1). [3P]
- Custom connectors: Muse "can also write its own custom connectors" for services with APIs or CLIs [M4]; "Muse also supports custom connectors" [M3]. Meta does not review them (help-centre quote via T1) [3P]. Stored in `~/workspace/custom-connectors/` [T8, T9, 3P].
- MCP: not mentioned in M1-M6. Evidence is third-party: system skill named "Custom Connectors and MCPs" (`custom-connector-setup`) [T3]; 118 of 216 connector files point to a vendor-hosted MCP server (Dec 7) [T1]; no "add MCP server" setting, Muse writes an MCP client itself given a URL (Parallel, vendor) [S]; developer portal accepts "an existing MCP server" as connection type [S]. Model-level: Spark 1.1 "zero-shot generalizes to new native tools, MCP servers, and custom skills" [M9].
- Developer program: opened Sept 2026. "More than 1,500 applications in less than a week" (Alexandr Wang at Connect, via T4) [3P]; "over 2,000 submissions" (Meta email to submitters Sep 24 and Muse social account, via T1) [3P]. Connector Terms effective Sep 18; portal at platform.muse.ai since Oct 31 (Persona business verification, security questionnaire); new policies Dec 1; approved connectors appear in Settings > Connectors [T1, 3P]. Count of approved partner-built connectors: not published. Fetching muse.ai/connectors returned HTTP 401.

## 2. Tools

### 2a. What Meta states (no tool count or category count published)
| Tool | Meta wording | Src |
|---|---|---|
| Browser | "real up-to-date Chromium based browser running behind a virtualization layer"; user can watch/take over; dedicated browser sub-agent sees an accessibility-tree snapshot, cannot run page JavaScript | M4 |
| Terminal / code | file system and terminal, writes its own code; "isolated linux box", Debian root in systemd-nspawn | M4, M5 |
| Artifacts | documents, PDFs, web pages, interactive Artifacts | M5 |
| Background work | works "on a schedule and in response to relevant events"; "crons" | M4, M5 |
| Sub-agents | "swarms of subagents", "concurrent sub-agents" | M4 |
| Notifications | notifies "only when something is meaningfully new or needs your input"; proactivity dial | M5 |
| Payments | Link by Stripe one-time cards | M1 |
| Memory | Memory files readable/editable in Settings; forget skill | M5, M6 |
| Side chats | separate context per topic | M5 |
| Mac | "Muse on Mac" governed by macOS Privacy & Security settings | M6 |

Reviewers do not use a fixed category count [NF]. T8 splits the harness into native function tools, 27 functional CLIs, 66 connector CLIs and 19 runtime components (112 executables).

### 2b. Native tool namespaces from the leaked system prompt [T9, 3P, unverified, undated]
40 named functions in 13 namespaces (counted from named items, lower bound):

| Namespace | Functions |
|---|---|
| muse (10) | memory_search, memory_get, memory_explain, exec, read, write, edit, create_options, react_to_user_message, nothing_to_do |
| browser (5) | open, search, browse, deep_research, lookup_citation_url |
| cron (5) | add, list, update, remove, view |
| hooks (6) | list, add, update, remove, dry_run, enable |
| chat (4) | create, list, read_messages, send_message |
| subagent (2) | spawn, list (children get a copy of context; cannot spawn their own) |
| widget (2) | create_html_widget, create_map_widget |
| single-function (6) | tool_search.load_tool_namespace, worker.update_discretion, device.invoke, map.reverse_geocode, social.search, todo.write |

Also named without functions: artifact, shopping, idea, avatar, ui namespaces [T9]; `phone.begin_call / prepare_call / place_call` [T7]; `skill_search`, `space_action` job [T8]. Functional CLIs [T8]: browser-broker, browser-service, web-search, local-search, image-search, places, geocode, media-generation, avatar-media-generation, media-library, tts, edits, shopping, shop-wallet-cli, device-data, native-comms-cli, health-cli, nutrition-cli, wearables-display, builtin-artifacts, genui-display-render, remote-storage, share, and others (27).

Device clients (from earlier notes, App Store release notes): iPad (Oct 7), Apple Watch (Nov 9-15), CarPlay (Dec), Muse Charm (Dec 3), Mac computer use (paired Mac app, accessibility + screen-recording permissions [T8]), AI glasses (planned).

### 2c. Meta AI app harness, 16 tools [T10, 3P, 2026-04-08]; 6 namespaces
- browser (3): `browser.search`, `browser.open`, `browser.find`
- meta_1p (2): `meta_1p.content_search`, `meta_1p.meta_catalog_search`
- media (1): `media.image_gen`
- container (8): `container.python_execution`, `container.create_web_artifact`, `container.download_meta_1p_media`, `container.file_search`, `container.visual_grounding`, and file editing `container.view`, `container.insert`, `container.str_replace`
- subagents (1): `subagents.spawn_agent`
- third_party (1): `third_party.link_third_party_account`

## 3. Skills
- Definition: "detailed instructions to Muse" written for each connector; users can develop custom skills in their VM [M4]. Format per teardowns: a `SKILL.md` procedure plus CLI/scripts, with separate `skill.yaml` metadata; system skills in `/opt/muse/skills/` (read-only), custom skills in `~/workspace/custom-skills/` [T8, T9, 3P].
- Built-in count: **not published by Meta.** Third-party: about 68 skill directories (Sep 22) [T6]; 67, of which 65 have a SKILL.md (Sep 26) [T7]; **57 system skills, 435 files** (Nov 30 / Dec 7 exports) [T3].
- 57 skills in 14 named categories plus 2 uncategorized [T3, 3P]: Business 6, Finance 4, Learning/customization 3, Personal planning 2, Work/knowledge 6, Privacy 1 (`forget`), Creation 2, Media 5, Shopping 6, Health/fitness 3, Travel/local 8, Home 2, Communication 6, Writing 1, uncategorized 2 (`muse-feedback`, `proactive-work`).
- Small-business skills (Sep 29): "a collection of new skills and connectors"; none named or counted [M3]. T3 Business names: advertising-campaigns, customer-outreach, smb-product-shots, social-content-performance, social-publishing, store-operations.
- Community: "150 community-built connector skills (Nov 25)" [T1, 3P, single source]. No Meta skill marketplace found [NF]. Meta help page "How Muse works with skills" exists but could not be read.

## 4. Memory

### 4a. Meta-stated
| Fact | Src |
|---|---|
| "Its memory persists across your conversations, and can manage lots of context"; Memory files readable/editable in Settings | M5 |
| View "files like your MEMORY.md"; read, edit, delete; forget skill looks for information about "a specific person, topic or matter" and removes it from memories and supporting files | M6 |
| Memory is inspectable, editable, downloadable; VM is system of record | M4 |
| Spark 1.1 (2026-07-09): "can actively manage its context window of 1 million tokens"; remembers actions, retrieves from much earlier work, compacts keeping critical steps | M9 |
| Active Memory (2026-10-12): "carrying important context about you across conversations and actively retrieving the details relevant to the task at hand" | M7 |
| MemoryBench: chart caption "long-term contextual memory"; construction not described; scores only in an image | M7 |
| Specialized models (2026-11-06): trained to tell temporary from permanent information, reason across time, separate still-relevant from stale; Active Memory eval ("Tasks Correctly Using Critical Context") 90% vs 76% for previous Muse model; "2.4x reduction in forgetting critical information"; Active Focus +67% on everyday tasks with unexpected issues | M8 |

MemoryBench scores (third-party transcription of Meta's chart, eesel.ai, from earlier notes): Wonder Full 85.5, Wonder (API) 85.6, GPT-6 Astra 81.4, Opus 5.5 81.5, Fable 5.1 79.0. llm-stats lists 0.856, self-reported [S]. Whether it is the Tsinghua MemoryBench (arXiv:2510.17281) is unverified [S]. No Meta paper [NF].

### 4b. Teardown layout and mechanics [3P, unverified by Meta]
| Element | Role | Src |
|---|---|---|
| `~/MEMORY.md` | short curated sheet of facts, preferences, commitments; always in context | T6, T8 |
| `SOUL.md`, `IDENTITY.md`, `USER.md`, `AGENTS.md`, `TOOLS.md` | injected each turn with MEMORY.md, a partial people/groups index, goals | T9 |
| `PROACTIVE_PREFERENCES.md`, `HEARTBEAT.md` | proactivity settings | T7, T8 |
| `memory/` dated daily notes | written during conversations | T6 |
| `memory/bank/` | derived memory (circumstances/experiences/preferences per T6; world/experience/opinions/reflections per T8), cited to source lines | T6, T8 |
| `memory/people/`, `memory/groups/` | relationship indexes | T7, T8 |
| `dreams/` + `ALIGNMENT_SYNTHESIS.md` | nightly reflection; not prompt-injected (`prompt_hoisted: false`) | T6 |
| `~/agents/` | session and sub-agent JSONL transcripts (113 subagent records in one export) | T6, T7 |
| Postgres store | `memory.entries` (chunks), `memory.embeddings` (384-dim vectors), `memory.claims` (evidence, confidence, status) | T6 |

- Write: save durable facts to MEMORY.md "before you respond", written for the next conversation; routine progress goes to working files [T9]. Hourly job checks new claims against original messages (quote, message IDs, claim ID) and decides what is promoted to the curated sheet [T6].
- Retrieve: `muse.memory_search` and `memory_get` before answering about prior work; `memory_explain` shows provenance and what superseded a memory [T9, T6].
- Update: newer claim replaces older via `supersedes_claim_id`; corrections must update the source record and dependent summaries, with no timing guarantee [T6, T8].
- Forget: stages claim IDs for retraction, removes linked material, rebuilds the index; model weights unchanged [T6].
- Compaction: older history summarized, recent tail kept; trigger and sizes not stated [T8].
- Prompt assembled each turn from 268 named blocks in the `hatch` binary; model reported as "Muse Spark 1.3" [T7].

## 5. Gaps
- Official connector count, official tool list, official skill count: not published.
- MemoryBench methodology; how Active Memory maps onto the file/claims system; any change to memory layout after Wonder.
- Meta help-centre pages on connectors and skills (content truncated), muse.ai/connectors (401), EU Dec 7 post and App Store listing not re-read in this pass.
- T9 is undated; T8 relies on Muse self-reports; the 2,000+ submissions figure and the Dec 9 jump to 337 are single-source.
