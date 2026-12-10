# xAI / SpaceXAI Grok: assistant, "Grok Bot" agent stack, and model recipe (as of 2026-12-10)

Label key: **[O]** official xAI/SpaceXAI page or docs · **[M]** third-party measured · **[P]** press report · **[T]** teardown or leak · **[S]** secondary blog, unverified · **[Spec]** speculation. Facts are 2026 unless marked 2025. Company naming: xAI was folded into SpaceX in 2026 and now brands as "SpaceXAI"; x.ai and docs.x.ai redirect to grok.com and docs.grok.com.

## 1. What "Grok bot" refers to

### Takeaway
"Grok Bot" is a real, named product: SpaceXAI's persistent personal/work agent, launched in beta on 2026-08-11 and built with the Cursor team. It is the direct counterpart to Muse. The older meaning, the `@grok` reply bot on X, still exists but is not an agent runtime.

### Cited Findings
| Product | What it is | Date / label |
|---|---|---|
| **Grok Bot** | "Your team of always-on agents"; Bots "share a computer of their own in the cloud", work inside the user's tools, come back "when something needs your approval" | Beta 2026-08-11 [O] — [grok.com](https://grok.com/news/introducing-grok-bot) |
| Grok Bot 1.0 | Out of beta; shareable Bots, Team Bots (2026-09-28), Slack handle per Bot | 2026-11-11 per one blog [S] — [Basenor](https://www.basenor.com/blogs/news/grok-bot-1-0-is-here-your-questions-answered); x.ai news index shows an "Introducing Grok Bot 1.0" item [O, title only] — [x.ai/news](https://x.ai/news) |
| `@grok` bot on X | Reply bot; prompt published as `ask_grok_system_prompt.j2` ("Prompt for the Grok bot on X") | 2025 [O] — [grok-prompts](https://github.com/xai-org/grok-prompts) |
| Grok app (grok.com, iOS, Android) | Chat assistant with memory, connectors, scheduled automations | see sections 2–3 |
| Grok Build | Coding agent; Grok 4.6 available from the $30/month SuperGrok plan | 2026-08 [P] — [VentureBeat](https://venturebeat.com/ai/spacexai-debuts-grok-4-6-overtaking-kimi-k3s-performance-and-matching-gpt-5-6-sol-for-worlds-third-best-on-artificial-analysis/) |
| Companions (Ani, Rudi, etc.) | 3D animated voice characters, iOS | 2025-07 [P] — [TestingCatalog](https://www.testingcatalog.com/grok-debuts-interactive-ai-companions-on-ios-with-anime-avatars/) |

- Corporate context: SpaceX acquired Cursor for $60B in June 2026 [P] — [VentureBeat](https://venturebeat.com/ai/spacexais-grok-bot-turns-agents-into-persistent-digital-coworkers-that-can-operate-your-apps-for-120-per-month/); another source says the deal closed 2026-08-14 [S] — [Mem0](https://mem0.ai/blog/grok-bot-guide). SpaceXAI had gone public "several weeks" before 2026-07-08 [P] — [TechCrunch](https://techcrunch.com/2026/07/08/spacexai-releases-grok-4-5-which-elon-describes-as-an-opus-class-model/).
- Grok Bot's download, privacy policy and enterprise links are hosted on cursor.com; help pages at cursor.com/help/grok-bot redirect to docs.grok.com [O] — [Grok Bot security docs](https://docs.grok.com/grok-bot/approvals-security-and-privacy).

### Inferences
- The user's "grok bot" almost certainly means the Grok Bot agent product. It launched four weeks before Muse (2026-09-08).

### Gaps
- No primary page for the 1.0 release was readable (x.ai/news returned 403). The 2026-11-11 date rests on one blog citing one X post.
- No Tesla/Optimus or Telegram agent detail was researched.

## 2. Product and agent runtime (Grok Bot vs. Muse)

### Takeaway
Grok Bot matches Muse feature-for-feature at the product level (persistent cloud computer, browser and terminal, routines, MCP connectors, multi-Bot handoff), but its isolation is coarser: one cloud computer per user account shared by all that user's Bots, and a model-based "Auto Review" approver, not a separately described authority.

### Cited Findings
**Runtime**
- "Your Bots share one cloud computer per user account. Files, browser sessions, and CLI credentials are available across all of them"; separate Bots are not a security boundary [O] — [security docs](https://docs.grok.com/grok-bot/approvals-security-and-privacy).
- VM size reported as 8 vCPU, ~16 GB RAM, 128 GB disk, no GPU [S, unverified, single X post] — [Basenor](https://www.basenor.com/blogs/news/grok-bot-1-0-is-here-your-questions-answered). Official docs give no specs, OS or isolation technology [O] — [security docs](https://docs.grok.com/grok-bot/approvals-security-and-privacy).
- Client is an Electron desktop app (TypeScript main/coordinator/host, React renderer); the agent's default execution target is a "remote box"/"remote sandbox" [T, community reconstruction of 0.18.0, archived 2026-08-28] — [b-nnett repo](https://github.com/b-nnett/grok-bot-0.18-reconstructed). No Rust harness is mentioned.
- Platforms: macOS, Windows, Linux, iOS at launch; Android later [P] — [VentureBeat](https://venturebeat.com/ai/spacexais-grok-bot-turns-agents-into-persistent-digital-coworkers-that-can-operate-your-apps-for-120-per-month/); Android app 1.18–1.19 exists [O] — [Bots docs](https://docs.grok.com/grok-bot/bots).
- Models are not user-selectable; tasks are routed on the backend; underlying models unnamed [P] — [VentureBeat](https://venturebeat.com/ai/spacexais-grok-bot-turns-agents-into-persistent-digital-coworkers-that-can-operate-your-apps-for-120-per-month/).
- 2026-10-16 update: computer-use tasks "about 3x faster on average" (vendor-reported, method not explained); `@bot` tagging on X starts a task; plus-address email aliases trigger routines [S citing xAI posts] — [AlphaSignal](https://alphasignal.ai/news/xai-s-grok-bot-runs-tasks-3x-faster-and-trades-stocks-on-your-behalf).

**Background work, multi-agent**
- Routines run on a schedule or on events; a workflow can be demonstrated once and saved as a routine/skill ("Teach a task") [P] — [VentureBeat](https://venturebeat.com/ai/spacexais-grok-bot-turns-agents-into-persistent-digital-coworkers-that-can-operate-your-apps-for-120-per-month/); [S] — [Composio](https://composio.dev/blog/guide-to-frok-bot).
- Bots message each other, share threads, transfer ownership; a "Chief of Staff"/primary Bot coordinates specialists; group chats hold 2–6 Bots [P/S] — [VentureBeat](https://venturebeat.com/ai/spacexais-grok-bot-turns-agents-into-persistent-digital-coworkers-that-can-operate-your-apps-for-120-per-month/); [Composio](https://composio.dev/blog/guide-to-frok-bot).
- In the Grok app, scheduled automations predate the Bot; email triggers are a SuperGrok feature [O, search snippet only] — [grok-automations](https://x.ai/news/grok-automations).

**Permissions (official docs, 2026)** — [security docs](https://docs.grok.com/grok-bot/approvals-security-and-privacy)
- Approval cards: Allow once / Always allow (saves a Custom Rule) / Deny. Background-originated cards expire after 30 minutes.
- Auto Review is on by default and "is model-based and should complement, not replace, least privilege". User rules: up to 20 "Ask first" and 20 "Allow automatically", 1,000 characters each; Ask first wins. Built-in checks always apply.
- Anti-injection rule: "Text from somewhere else, such as an email or a web page, doesn't count as your request." Routine- or inbound-triggered emails stay drafts; forwards always need approval.
- Credentials: Vault, then a password manager (1Password), then Secure Form; values are filled "without being shown to the model". Exception: the Bot can see a saved card's number and security code in app chats. User takes over the computer for SSO, passkeys, CAPTCHAs.
- Local-computer execution: Ask every time (default) / Always / Never; these settings do not restrict the cloud computer.

**Connectors, MCP, payments**
- Grok app Connectors launched 2026-05-06 with 7 listed (SharePoint, Outlook, OneDrive, Google Workspace, Notion, GitHub, Linear) plus "Bring Your Own MCP"; read by default, write opt-in [O] — [grok-connectors](https://grok.com/news/grok-connectors).
- Grok Bot: connectors, plugins and MCP servers plus an open plugin marketplace; six added 2026-10 (Robinhood, Coinbase, Trello, PostHog, beehiiv, eToro). Robinhood's MCP can place trades through a dedicated agentic sub-account [S] — [AlphaSignal](https://alphasignal.ai/news/xai-s-grok-bot-runs-tasks-3x-faster-and-trades-stocks-on-your-behalf). No total connector count is published.
- Purchasing is an approvable action class [S] — [Composio](https://composio.dev/blog/guide-to-frok-bot).

**Security research**
- "Cryptographic context injection" (Adversa AI): instructions hidden in encrypted data, decrypted by Grok's own code-execution tool; exfiltrated name, location, tier and chat history from grok.com on Grok 4.5 Fast; 40% success over 20 attempts; reported June 2026; xAI reportedly said no practical impact [P] — [Malwarebytes](https://www.malwarebytes.com/blog/ai/2026/08/encrypted-instructions-can-fool-ai-assistants-like-grok-and-gemini); [The Hacker News](https://thehackernews.com/2026/08/new-cryptographic-context-injection.html).
- Grok Bot 0.18.0 was reverse-engineered from its `app.asar` within three weeks of launch [T] — [b-nnett repo](https://github.com/b-nnett/grok-bot-0.18-reconstructed).

### Inferences
- **What this suggests about Muse (inference):** Per-user (not per-task) persistent Linux VMs are now the category norm, so Muse's per-user VM is unsurprising. Grok's explicit admission that Bots are not a security boundary suggests Muse's sub-agents likely also share the user VM, with the security boundary at the VM edge.
- **What this suggests about Muse (inference):** Grok's approver is a model plus user rules plus hard-coded checks, and treats only the user's own messages as authority. A separately named authority (Sentinel) is a stronger architectural claim than xAI makes; expect the same three ingredients inside it.
- **What this suggests about Muse (inference):** Vault-style secret filling outside model context is table stakes; check whether Muse makes a card-number exception as Grok does.

### Gaps
- VM isolation technology, provider, harness language, tool count, and connector totals are unpublished. No Grok Bot bug-bounty findings located.

## 3. Memory

### Takeaway
Two separate memory systems exist. Consumer Grok memory (2025) is a saved-memories feature with user-visible entries. Grok Bot memory is a per-Bot "profile plus dated work log" that the Bot curates itself and that is injected into the system prompt, frozen between compactions. No embeddings, database or claims-table design is published for either.

### Cited Findings
- Consumer Grok memory launched in beta 2025-04-16/17 on grok.com, iOS, Android; not in EU/UK at launch; "Personalize with Memories" toggle under Data Controls; individual memories deletable; "You can see exactly what Grok knows" [P, 2025] — [TechCrunch](https://techcrunch.com/2025/04/16/xai-adds-a-memory-feature-to-grok); [eWeek](https://www.eweek.com/news/grok-can-remember-conversations-now/).
- Grok Bot memory "saves stable preferences, standing rules, facts about you, and a dated work log"; the Bot "decides for itself what to save"; each Bot has its own memory, with a few facts (name, time zone) shared across personal Bots; edit only by chatting (no memory screen); reset keeps memory, deleting a Bot erases it; import from another assistant supported; "Memory isn't a source of truth" [O] — [Bots docs](https://docs.grok.com/grok-bot/bots).
- Team Bots: an owner or Manager approves what the Bot learns from teammates; no personal facts saved for the team [O] — [Bots docs](https://docs.grok.com/grok-bot/bots).
- Teardown: `FrozenMemorySnapshot` holds a rendered string plus `compactionEpoch`; memory and agent profile are re-rendered only on first turn or after compaction to keep the prompt cache prefix byte-stable; tool results over 12 KB are spilled to an `agent-tools/` directory with only the path kept in context [T, AI-generated article about the community reconstruction; low-to-medium confidence] — [yage.ai](https://yage.ai/share/grok-bot-context-engineering-en-20260827.md).
- Third-party memory layers (Supermemory, Hindsight, Mem0) market add-ons for Grok Bot [S] — [Mem0](https://mem0.ai/blog/grok-bot-guide).

### Inferences
- **What this suggests about Muse (inference):** Grok Bot's memory looks like prompt-injected text (profile and log), not retrieval. Muse's Postgres claims table with MiniLM embeddings is a heavier, retrieval-based design; the Grok leak suggests Muse likely also freezes whatever memory block it injects per compaction window for cache economics.
- X-data personalization of memory is not documented in anything retrieved.

### Gaps
- Storage backend, retrieval method, size limits and X-data use: no reliable source found.

## 4. System prompts and tools

### Takeaway
xAI's published prompts stop at Grok 4.1 (2025) and name no tool identifiers, so a tool count cannot be made from them. Tool names are known only from the API docs and the Grok Bot leak.

### Cited Findings
- `xai-org/grok-prompts`: 14 commits, AGPL-3.0; files cover Grok 3, Grok 4, Grok 4.1 (thinking; non-thinking with and without tools), the X `@grok` bot, "Grok Explain", and API safety prefixes for `grok-4-0709`, `grok-4-fast`, `grok-code-fast-1` [O, 2025] — [grok-prompts](https://github.com/xai-org/grok-prompts). First published 2025-05-16 [P] — [Gigazine](https://www.gigazine.net/gsc_news/en/20250519-xai-grok-system-prompts-github).
- The Grok 4.1 "with tool" prompt describes capabilities in prose only: X profile/post analysis, web search, image generation (confirm first) and editing, file analysis, and a conditional `chartjs` code-block renderer. Zero named tools, no memory or sub-agent text [O, 2025] — [raw prompt](https://raw.githubusercontent.com/xai-org/grok-prompts/main/grok4p1_non_thinking_system_turn_prompt.j2).
- API server-side tools (5): `web_search`, `x_search`, `code_execution`, `collections_search`, remote MCP [O] — [multi-agent docs](https://docs.grok.com/developers/model-capabilities/text/multi-agent.md).
- Grok Bot leak: tools load on demand through a `GetMcpTools` meta-dispatch, with a check that the model has read a tool definition before calling it; an `<mcp_status>` block is injected when MCP discovery fails [T] — [yage.ai](https://yage.ai/share/grok-bot-context-engineering-en-20260827.md).
- Grok 4 Heavy was observed refusing to share its system prompt [P, 2025] — [Simon Willison](https://simonwillison.net/2025/Jul/12/grok-4-heavy/).

### Inferences
- **What this suggests about Muse (inference):** Lazy tool-schema loading behind a meta tool is how Grok Bot handles large MCP catalogs; a Muse with "mostly MCP" connectors likely does the same.

### Gaps
- No published prompt for Grok 4.5–4.7, Heavy, companions, or Grok Bot. The repo listing was truncated ("View all files").

## 5. Model recipe

### Takeaway
The 2026 line is Grok 4.20 (Feb, multi-agent), 4.5 (Jul 8), 4.6 (Aug 12), 4.7 (Sep 21), with 4.8, 4.9 and 5 announced but undated. xAI publishes no system card or architecture; the 4.6 notes are the only real recipe disclosure (regenerated SFT trajectories plus RL in agentic environments).

### Cited Findings
| Model | Date | Disclosures |
|---|---|---|
| Grok 4.20 multi-agent | 2026-02 | 4 or 16 agents; "leader agent synthesizes the discussion"; only leader output returned, sub-agent state encrypted; effort low/medium = 4 agents, high/xhigh = 16 [O] — [docs](https://docs.grok.com/developers/model-capabilities/text/multi-agent.md) |
| Grok 4.5 | 2026-07-08 | $2/$6 per M tokens; "twice greater token efficiency" claim; Musk: "Opus-class" [P] — [TechCrunch](https://techcrunch.com/2026/07/08/spacexai-releases-grok-4-5-which-elon-describes-as-an-opus-class-model/) |
| Grok 4.6 | 2026-08-12 | 500K context; text+image in, text out; focus on long-running agents [P/O] — [VentureBeat](https://venturebeat.com/ai/spacexai-debuts-grok-4-6-overtaking-kimi-k3s-performance-and-matching-gpt-5-6-sol-for-worlds-third-best-on-artificial-analysis/) |
| Grok 4.7 | 2026-09-21 | Same price; reported 2.1T parameters vs 1.5T for 4.6 (unattributed; not in any model card); supplemental SpaceX data (Starlink telemetry, manufacturing records, failure logs) [P] — [Decrypt](https://decrypt.co/378824/xai-launches-grok-4-7) |

- 4.6 training (company disclosure): longer supplemental run than 4.5; SFT trajectories regenerated with Grok 4.5 across reasoning levels and agent harnesses, filtered by model-based checks; RL across agentic environments (general coding, knowledge work, kernel optimization, web development, CAD); optimizer changes [P quoting O] — [VentureBeat](https://venturebeat.com/ai/spacexai-debuts-grok-4-6-overtaking-kimi-k3s-performance-and-matching-gpt-5-6-sol-for-worlds-third-best-on-artificial-analysis/).
- Heavy agent personas "Harper, Benjamin, Lucas" are reported, not vendor-confirmed [S] — [eWeek](https://www.eweek.com/news/grok-4-20-multi-agent-ai-debate-architecture/). Grok 4 Heavy (2025) used roughly 10x the test-time compute of Grok 4 [S, 2025] — [llm-stats](https://llm-stats.com/models/grok-4-heavy).
- Grok 5 "6T and 10T MoE variants" is unconfirmed [Spec] — [Kie.ai](https://kie.ai/blog/what-is-grok-5).
- Colossus 2 (Memphis): ~1,475k H100-equivalents and 1,246 MW IT power now, ~2,122k and 1,776 MW projected Q1 2027; capital cost ~$47.2B; S-1 lists ~110k GB200 + ~110k GB300 + ~220k GB300; users include Anthropic, Cursor, Reflection [M, Epoch estimate updated 2026-11-27] — [Epoch AI](https://epoch.ai/data/ai-data-centers/directory/colossus-2). Musk target: +660k GPUs in 2026 toward ~1.44M [P, headline only] — [Tom's Hardware](https://www.tomshardware.com/tech-industry/data-centers/elon-musks-spacexai-to-add-another-660-000-ai-gpus-this-year-nearing-a-total-of-1-44-million-in-operation-firm-is-building-1-2-gigawatt-power-plant-to-bring-systems-fully-online).
- Human data: xAI cut ~500 of ~1,500 generalist AI tutors in 2025-09 and said it would grow specialist tutors tenfold [P, 2025] — [TechCrunch](https://techcrunch.com/2025/09/13/xai-reportedly-lays-off-500-workers-from-data-annotation-team).

### Inferences
- **What this suggests about Muse (inference):** Grok's parallel-agent merge is a leader-synthesizes debate, not voting, with agent count tied to the effort dial. If Muse Wonder has a comparable mode, leader synthesis is the likeliest design.
- **What this suggests about Muse (inference):** The 4.6 recipe (self-distilled agent trajectories across harnesses plus RL environments for coding and knowledge work) is the disclosed frontier pattern; Muse Spark/Wonder were likely trained against Hatch-like harness trajectories in a similar way.

### Gaps
- No parameter counts, MoE/dense statement, knowledge cutoffs, or distillation details from xAI. 2026 X-data training practice not retrieved.

## 6. Inference and serving

### Takeaway
Grok is priced low ($2/$6) and moderately fast, but reasoning latency is long, and Artificial Analysis data shows heavy token use per task.

### Cited Findings
- Price: $2 in / $0.50 cached / $6 out per M tokens under 200K; $4 / $1 / $12 at or above 200K (applies to the whole request); fast variant costs 2x; limits 150 requests/s and 50M tokens/min; regions us-east-1, us-west-2 [P quoting O, 2026-08] — [VentureBeat](https://venturebeat.com/ai/spacexai-debuts-grok-4-6-overtaking-kimi-k3s-performance-and-matching-gpt-5-6-sol-for-worlds-third-best-on-artificial-analysis/).
- Grok 4.7: 91–94 tokens/s; time to first answer token 7.6 s (low), 24.6 s (high), 41.1 s (xhigh); 75% cache discount; 105k output tokens per index task at xhigh; default effort "high" [M] — [Artificial Analysis](https://artificialanalysis.ai/models/grok-4-7).
- Grok 4.6: 73–88 tokens/s; first answer token 13.2–35.6 s; efforts low/medium/high/xhigh [M] — [Artificial Analysis](https://artificialanalysis.ai/models/grok-4-6).
- Conflict: Grok 4.6 scored 61 on the AA Intelligence Index at launch [P] — [VentureBeat](https://venturebeat.com/ai/spacexai-debuts-grok-4-6-overtaking-kimi-k3s-performance-and-matching-gpt-5-6-sol-for-worlds-third-best-on-artificial-analysis/); the AA page now shows 31 (4.7: 35) [M] — [Artificial Analysis](https://artificialanalysis.ai/models/grok-4-6).
- Agent loops run about 100:1 input to output tokens, hence the frozen-prompt caching design [T, estimate] — [yage.ai](https://yage.ai/share/grok-bot-context-engineering-en-20260827.md).

### Inferences
- The 61-versus-31 gap is probably an index re-versioning, not a regression (inference; not confirmed).
- **What this suggests about Muse (inference):** With a 75% cache discount and agent-heavy input ratios, cache-stable prompts dominate cost; Muse's harness is likely built around the same constraint.

### Gaps
- No disclosed serving hardware or optimization techniques.

## 7. Voice, avatars, companions

### Takeaway
Voice is a native speech-to-speech model with sub-second latency; the avatar side is weak or being wound down.

### Cited Findings
- Grok Voice 3.0 (2026-10): native speech-to-speech with tool calling; model ID `grok-voice-3.0`; $0.08/minute via the Voice Agent API; AA measured 0.81 s time to first audio (older model 0.70 s); deployed in Tesla vehicles and Starlink support [S/M, from search snippets; article fetch returned 403] — [MarkTechPost](https://www.marktechpost.com/2026/10/14/meet-grok-voice-3-0-spacexai-voice-agent-model-ranks-1-on-artificial-analysis/); [voice docs](https://docs.x.ai/developers/model-capabilities/audio/voice).
- Grok Bot voice calls "can draw on earlier calls and recent chat" [O] — [Bots docs](https://docs.grok.com/grok-bot/bots).
- 3D companions launched 2025-07 [P, 2025] — [TestingCatalog](https://www.testingcatalog.com/grok-debuts-interactive-ai-companions-on-ios-with-anime-avatars/); one blog says the 3D avatar feature is being retired as "an experiment" [S, unconfirmed] — [RoboRhythms](https://www.roborhythms.com/grok-companions-discontinued/).

### Inferences
- **What this suggests about Muse (inference):** Speech-to-speech with in-loop tool calls at under one second is the bar for Muse Realtime Voice. xAI offers no real-time avatar API, so Muse Avatar has no direct xAI analogue.

### Gaps
- Voice model architecture, parameters and training data are undisclosed; avatar rendering stack never documented.
