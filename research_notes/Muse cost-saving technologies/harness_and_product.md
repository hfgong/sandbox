# Harness-level and product-level cost levers for LLM agents (as of 2026-12-10)

Number labels: **[V]** published by the vendor that sells or built the thing; **[I]** independently measured (academic or third party); **[E]** estimate or modelled figure; **[S]** secondary write-up that I could not trace to a primary. Dates are publication dates. Anything before 2025 is flagged as older.

## 1. Prompt-cache-aware context design

### Takeaway
Cache hit rate is the top harness metric at both Manus and Claude Code. The rules are the same everywhere: static prefix first, append-only history, never change tools or model mid-session, and make side calls (compaction, sub-tasks) reuse the parent prefix. Reported production hit rates are 85–96% of input tokens.

### Cited Findings
- Manus calls KV-cache hit rate "the single most important metric" for a production agent. It cites Claude Sonnet cached input at $0.30/MTok against $3 uncached (10x) and an average input:output ratio near 100:1. Rules: stable prefix (no second-level timestamps), append-only context, deterministic JSON serialization, and masking tool logits instead of adding or removing tools mid-task. [V, Jul 2025] — [Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- Claude Code orders its prompt as static system prompt and tools, then project file, then session context, then messages. Past cache breakers were a detailed timestamp, shuffled tool order and changed tool parameters. Changing information goes into the next user message, not the system prompt. [V, 30 Apr 2026] — [Claude blog](https://claude.com/blog/lessons-from-building-claude-code-prompt-caching-is-everything)
- Caches are per model: 100k tokens into an Opus session, switching to Haiku for an easy question costs more than letting Opus answer. Cheaper models are used through sub-agents with a hand-off message instead. [V, Apr 2026] — [Claude blog](https://claude.com/blog/lessons-from-building-claude-code-prompt-caching-is-everything)
- "Cache-safe forking": compaction reuses the parent's exact system prompt, tools and messages and appends the compaction prompt, so the summarization call is billed at about one tenth of the uncached price. A naive summarizer with its own prompt pays full input price on the whole conversation. [V, Apr 2026] — [Claude blog](https://claude.com/blog/lessons-from-building-claude-code-prompt-caching-is-everything)
- The Claude Code team alerts on cache hit rate and declares SEVs when it drops; "a few percentage points of cache miss rate can dramatically affect cost and latency". [V, Feb 2026] — [Simon Willison quoting Thariq Shihipar](https://simonwillison.net/2026/feb/20/thariq-shihipar/)
- Hit rates: a gateway vendor's traffic data put Claude Code at 85.22% and Cline at 96.00% of input tokens read from cache. [I, third-party gateway, 2026] — [Requesty](https://www.requesty.ai/blog/claude-code-prompt-caching). A secondary post cites 92% hit rate and 81% cost reduction for Claude Code. [S] — [DEV](https://dev.to/shilpamitra/how-claude-code-achieves-a-92-cache-hit-rate-a-deep-dive-into-prompt-caching-for-ai-agents-1hca)
- Anthropic TTL pricing: 5-minute cache write 1.25x base input, 1-hour write 2x, read 0.1x. The 5-minute write breaks even after one read and the 1-hour write after two. Reads refresh the TTL free. Multipliers stack with the Batch API discount. [V, current docs] — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- Kimi's platform docs warn that compaction rewrites earlier turns and breaks prefix matching, so it should not run every turn. [V, 2026] — [Kimi docs](https://platform.kimi.ai/docs/guide/compact-conversation-history)

### Inferences
- With a 90% cached discount, effective input cost is (1 − h) + 0.1h of list price. Moving hit rate h from 70% to 95% cuts input cost about 2.5x; from 85% to 96% about 1.7x.
- Muse's design has specific cache risks: lazy namespace tool loading (tool-set changes), a separate compaction model (no shared prefix), cron and hook jobs that wake after the TTL has lapsed, and memory blocks that change mid-session. Each has a known fix above (deferred stubs, forked compaction, 1-hour TTL or isolated light sessions, frozen memory snapshot per session).
- Search-result page titles say Manus is now part of Meta, so this playbook is in-house. I did not verify the deal terms.

### Gaps
- No vendor publishes a full hit-rate time series; the 92% figure is secondary. No public hit-rate data for consumer personal agents.

## 2. Context reduction

### Takeaway
Clearing old tool results is the best-evidenced reduction: 39–84% fewer tokens in published tests, usually with equal or better task success. Pruning alone can cause early stopping; adding a short summary fixes it. Every edit of history trades against the prompt cache.

### Cited Findings
- Anthropic context editing (auto-clearing stale tool results): in a 100-turn web-search eval it cut token use 84% and let runs finish that otherwise exhausted context. Context editing alone improved an internal agentic-search eval 29%; with the memory tool 39%. [V, 29 Sep 2025] — [Anthropic](https://www.anthropic.com/news/context-management)
- Microsoft study, 50 hotel-expense tasks over MCP with GPT-5: keeping only the last 5 tool call/response pairs cut tokens about 64% (1.48M to 535K) and raised completion from 71.0% to 79.0%. Adding a rolling summary gave 91.6% at about 63% fewer tokens and 60% less wall-clock time. Pruning alone doubled premature terminations (9 to 18); summarization cut them to 3. With Claude Sonnet 4.5 the token cut was about 39% and wall-clock time rose. [I, 8 Jun 2026] — [arXiv 2606.10209](https://arxiv.org/html/2606.10209)
- Manus treats the file system as unlimited external context and requires compression to be reversible (keep the URL or path, drop the content). [V, Jul 2025] — [Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- Sub-agents: Anthropic reports agents use about 4x the tokens of chat and multi-agent systems about 15x. Token usage explained 80% of performance variance in its research eval, and the multi-agent setup beat a single agent by 90.2% on that eval. [V, Jun 2025] — [Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)

### Inferences
- Sub-agents are a quality and context-hygiene tool, not a cost cut, unless they run on a cheaper model or return short digests.
- For Muse, per-tool-result caps and offload-to-file for accessibility-tree snapshots are likely the biggest reduction, since browser snapshots are the largest tool results (section 5).

### Gaps
- I found no Kimi K3 or GLM-5 measurement of context-management savings. Kimi's docs give guidance only; the GLM-5 paper ([arXiv 2602.15763](https://arxiv.org/html/2602.15763)) covers architecture, not tool-result clearing. A "100x with Kimi K3" blog claim is unsourced and should not be used.
- No public study measures cache-miss cost against context-editing savings on the same workload.

## 3. Tool-definition cost and code mode

### Takeaway
Deferred tool schemas remove most upfront tool tokens (85% in Anthropic's test) and improve tool selection. Having the model write code that calls tools cuts 32–81% of tokens on multi-call tasks, and up to 98–99.9% in vendor best cases with very large APIs.

### Cited Findings
| Technique | Measured saving | Quality effect | Label, date | Source |
|---|---|---|---|---|
| Tool Search Tool (deferred loading) | About 77K tokens of definitions down to about 8.7K (85%); 5 MCP servers with 58 tools cost about 55K | MCP eval accuracy: Opus 4 49% to 74%, Opus 4.5 79.5% to 88.1% | V, 24 Nov 2025 | [Anthropic](https://www.anthropic.com/engineering/advanced-tool-use) |
| Programmatic Tool Calling | 43,588 to 27,297 average tokens (37%); removes 19+ inference passes in a 20-call workflow | Small accuracy gains (46.5% to 51.2% on one benchmark) | V, Nov 2025 | [Anthropic](https://www.anthropic.com/engineering/advanced-tool-use) |
| Code execution with MCP | 150,000 to 2,000 tokens (98.7%) in one worked example | Not reported | V, Nov 2025 | [Anthropic](https://www.anthropic.com/research/code-execution-with-mcp) |
| Cloudflare Code Mode (server side) | Whole Cloudflare API in 2 tools and about 1,000 tokens, against 1.17M as plain MCP tools (about 99.9%) | Not reported | V, 2026 | [Cloudflare](https://blog.cloudflare.com/code-mode-mcp/), [InfoQ](https://infoq.com/news/2026/04/cloudflare-code-mode-mcp-server) |
| Cloudflare Code Mode (client side) | 32% fewer tokens on a single-event task, 81% fewer on a 31-event task | Not reported | Third-party report of vendor benchmark, Dec 2025 | [WorkOS](https://workos.com/blog/cloudflare-code-mode-cuts-token-usage-by-81) |
| Spring AI dynamic tool discovery | 34–64% token reduction across providers | Preliminary | V, 11 Dec 2025 | [Spring](https://spring.io/blog/2025/12/11/spring-ai-tool-search-tools-tzolov/) |

- Claude Code sends MCP tools as name-only stubs with deferred loading so the cached prefix stays stable. [V, Apr 2026] — [Claude blog](https://claude.com/blog/lessons-from-building-claude-code-prompt-caching-is-everything)
- Cloudflare's MCP portal lets admins turn Code Mode on by default. [V, 30 Jul 2026] — [Cloudflare changelog](https://developers.cloudflare.com/changelog/post/2026-07-30-mcp-portal-code-mode-policies/index.md)
- Anthropic says tool search is not worth it under about 10 tools, and code execution adds overhead on single calls. [V] — [Anthropic](https://www.anthropic.com/engineering/advanced-tool-use)

### Inferences
- Muse already loads tools lazily by namespace, so the remaining gain is making that loading cache-safe and adding code mode for multi-step connector work (for example, filtering 200 emails in a sandbox instead of reading them).
- The 98–99.9% figures are best cases on huge APIs; 30–80% on multi-call tasks is the realistic band.

### Gaps
- No independent replication of the vendor figures. No public data on code-mode failure rates or sandbox compute cost per call.

## 4. Fewer model calls

### Takeaway
Reusing past plans and recorded actions is proven in research (about 50% cost cut at about 97% of accuracy) and shipping in browser tooling (cached actions replay with zero model calls). Semantic answer caching has realistic hit rates of 20–45% and is risky for personalized agents.

### Cited Findings
- Agentic Plan Caching (Stanford, NeurIPS 2025): reuses plan templates from finished runs, adapted by a small model. Cost down 50.31% and latency down 27.28% on average at 96.61% of optimal accuracy across five workloads. [I, 2025] — [arXiv 2506.14852](https://arxiv.org/abs/2506.14852)
- Agent Workflow Memory: learned reusable workflows raised relative success 24.6% on Mind2Web and 51.1% on WebArena and reduced steps per solved WebArena task (no step figure in the abstract). [I, Sep 2024, older] — [arXiv 2409.07429](https://arxiv.org/abs/2409.07429)
- Stagehand caches resolved selectors for browser actions and replays them with "no LLM calls, no token cost", falling back to the model when the page changed. Version 4 caches act, observe and extract server-side by default and reports tokens saved per hit. [V, Aug 2026] — [Stagehand docs](https://docs.stagehand.dev/v3/best-practices/caching), [Browserbase changelog](https://browserbase.com/changelog/caching-configurable)
- Semantic caching: AWS reports up to 86% inference-cost reduction at 91% answer accuracy with a 0.75 similarity threshold. [V] — [AWS](https://docs.aws.amazon.com/de_de/AmazonElastiCache/latest/dg/semantic-caching-benchmarks.html). A practitioner post puts honest production hit rates at 20–45%. [S, 2026] — [DEV](https://dev.to/gauravdagde/llm-semantic-caching-the-95-hit-rate-myth-and-what-production-data-actually-shows-8ga)
- SemanticALLI caches intermediate reasoning steps in agent pipelines; at a 0.90 threshold only 21.04% of model-backed calls remained. [I, Jan 2026] — [arXiv 2601.16286](https://arxiv.org/pdf/2601.16286)
- Programmatic tool calling removes 19+ inference passes in a 20-call workflow (section 3). [V] — [Anthropic](https://www.anthropic.com/engineering/advanced-tool-use)

### Inferences
- A cross-user cache of resolved actions on top merchant sites (cart, address, pay) would hit often, because shopping is Muse's top use case and many users visit the same merchants. Selector caches hold no personal data, unlike answer caches.
- Recurring cron jobs are natural replay targets: run with the model once, save as a script or skill, call the model only on failure.

### Gaps
- No published production numbers for "teach a task" features or skill libraries in consumer agents. Stagehand publishes no aggregate saving.

## 5. Browsing cost and commerce protocols

### Takeaway
Text snapshots are cheaper than screenshots per step, but a single accessibility snapshot can still cost 16K to over 100K tokens, and harness choice moves per-step cost more than 10x. Protocol checkout exists but is thin: OpenAI dropped Instant Checkout in March 2026, Google's UCP checkout is US-only for select merchants, and 81% of agent orders still went through ordinary checkout pages in late November 2026.

### Cited Findings
- A Playwright-team demo, widely re-cited, showed one task using about 114K tokens through Playwright MCP against about 26.8K through the CLI, which writes snapshots to disk. [V demo via S, 2026] — [DEV](https://dev.to/aswani25/playwright-cli-vs-playwright-mcp-which-should-you-use-with-claude-code-1olh). Checkly's three-run repeat found roughly equal token use. [I, 2026] — [Checkly](https://www.checklyhq.com/blog/mcp-vs-cli-token-efficiency/)
- One Wikipedia page was about 16,000 tokens as a Playwright MCP accessibility tree; a different tree format was about 51% smaller. [I, small test] — [DEV](https://dev.to/kuroko1t/how-accessibility-tree-formatting-affects-token-cost-in-browser-mcps-n2a)
- "A single snapshot can waste... more than 100,000 tokens." [V, 28 Jul 2026, no method given] — [Opera](https://www.opera.com/ai/articles/how-many-tokens-is-your-browser-agent-burning)
- The same browser CLI cost 2.7K tokens per step in a minimal loop and 35K inside Claude Code. [I, repo benchmark] — [web-agent-bench](https://github.com/nsosio/web-agent-bench)
- A NeurIPS 2026 paper reports 143K input tokens for one task when the agent gets both screenshot and accessibility tree, and finds the full-observation interface is not the most efficient. [I] — [NeurIPS 2026](https://neurips.cc/virtual/2026/158008). OSWorld-Human found the tree adds thousands of tokens per step and sometimes more steps. [I, Jun 2025] — [arXiv 2506.16042](https://arxiv.org/pdf/2506.16042)
- Hosted browser prices: Browserbase $0.10–0.12 per browser-hour, larger sizes $0.20–0.48 (added 23 Nov 2026). [V] — [Browserbase](https://browserbase.com/pricing), [usagepricing](https://www.usagepricing.com/blueprint/activity/browserbase-2026-11-23-large-xlarge-browser-sizes)
- OpenAI said on 5 Mar 2026 it would drop Instant Checkout as a stand-alone feature; purchases moved to merchant sites and apps, and ACP continues as discovery infrastructure. About 30 Shopify merchants had onboarded. [I, press] — [Digital Commerce 360](https://www.digitalcommerce360.com/2026/03/06/openai-shifts-checkout-plans-agentic-commerce-strategy/), [Forrester](https://www.forrester.com/blogs/what-it-means-that-the-leader-in-agentic-commerce-just-pulled-back)
- Walmart said in-ChatGPT shoppers converted at roughly 70% of the Walmart.com rate. [V via analyst] — [Forrester](https://www.forrester.com/blogs/agentic-payments-in-b2c-commerce-where-we-are-now)
- Google UCP launched January 2026 with 20+ partners; UCP checkout is limited to select US merchants. Shopify syndicates catalogs to ChatGPT, Copilot, AI Mode and Gemini. [V, 2026] — [Google](https://support.google.com/merchants/answer/16837055), [Shopify](https://www.shopify.com/news/ai-commerce-at-scale)
- Week of 23 Nov 2026: 81% of agent-placed orders Forter identified used ordinary store checkout. Adyen: agentic commerce under 0.5% of transactions; agents "often blocked before checkout" and payments declined when authorization could not be established (no rates given). [V data via press, 8 Dec 2026] — [CryptoSlate](https://cryptoslate.com/ai-shopping-bots-are-using-ordinary-checkouts-forcing-stores-to-decide-which-orders-to-trust/)
- Visa reports live agentic transactions with 30+ European issuers and 160+ token programs live or in development; Mastercard's Agent Pay transactions were in controlled environments. [V, Mar–Jul 2026] — [Visa](https://corporate.visa.com/en/sites/visa-perspectives/press-releases/visa-partners-complete-secure-agentic-transactions.html), [American Banker](https://www.americanbanker.com/payments/news/visa-mastercard-expand-agentic-ai-deployments)

### Inferences
- A browser checkout of 15–30 steps at 10–35K tokens per step is 150K–1M input tokens; an API checkout is a handful of small calls. The per-checkout saving is plausibly 10–50x, but only where a merchant API exists.
- The near-term browser lever is harness-side: diff snapshots, snapshots to disk, element references, action caching. Protocol coverage is a 2027 dependency, though Meta's scale may speed merchant integration.

### Gaps
- No public controlled benchmark of checkout success or step count, browser versus protocol. No memory-per-session figures for headless browsers. Search surfaced a conflicting "about one third" Walmart conversion figure without a primary I could pin.

## 6. Memory cost

### Takeaway
Retrieval memory cuts read tokens 3–10x against replaying history, but independent work finds lower accuracy and a break-even that depends on return visits. Nightly consolidation jobs have little cost data and mixed quality reports.

### Cited Findings
- Mem0 reports over 90% token saving and 91% lower p95 latency against full context on LoCoMo; newer page: under 7,000 tokens per retrieval call against 25,000+. [V, Apr 2025 and 2026] — [arXiv 2504.19413](https://www.arxiv.org/pdf/2504.19413), [Mem0](https://mem0.ai/research)
- An independent comparison found full-history more accurate on two of three tests by about 33–35 points, and cheaper in the first interactions; memory wins on cost only as users return. [I, Mar 2026] — [arXiv 2603.04814](https://arxiv.org/html/2603.04814)
- Another method on LoCoMo: 20,079 tokens (full history) against about 2,900. [I, Sep 2026] — [arXiv 2609.07093](https://arxiv.org/pdf/2609.07093)
- Sleep-time compute: offline pre-processing cut test-time compute about 5x at equal accuracy on two stateful benchmarks, and cost per query 2.5x when amortized over related queries. Benefit depends on query predictability. [I/V, Letta and UC Berkeley, Apr 2025] — [arXiv 2504.13171](https://arxiv.org/abs/2504.13171)
- OpenClaw "dreaming" is off by default, runs as one managed cron sweep, and caps promoted snippets at 160 tokens. [V, 2026] — [OpenClaw docs](https://docs.openclaw.ai/concepts/dreaming). Users report quota drain and "transcript residue" promoted to memory; one replaced it with a deduplication script. [S, anecdotes] — [DEV](https://dev.to/solomonneas/dreaming-is-useful-structured-memory-is-better-4g9h)

### Inferences
- Memory injected into the system prompt should be frozen per session; mid-session writes should go to files and surface on the next session, or they break the cache.
- Nightly reflection is a natural batch-tier job (section 7) and should be gated on "new material since last run".

### Gaps
- No public per-user cost for nightly dream or hourly verification jobs. No current embedding or reranking price comparison gathered.

## 7. Background work

### Takeaway
Batch and flex tiers halve the price of non-urgent work and stack with caching. The largest waste reported in open agents is the heartbeat: a full-context agent turn every 30 minutes.

### Cited Findings
- OpenAI Batch API: 50% off inputs and outputs, completion within 24 hours. Flex is priced at batch rates, with possible 429s at peak; caching discounts stack. [V, 2026] — [OpenAI pricing](https://openai.com/api/pricing/), [Flex guide](https://developers.openai.com/api/docs/guides/flex-processing)
- OpenAI's priority tier, renamed Fast mode on 30 Jul 2026, costs 2x standard on GPT-5.6 Sol. [V] — [OpenAI docs](https://developers.openai.com/api/docs/pricing.md)
- OpenClaw heartbeat defaults to 30 minutes (1 hour under Anthropic subscription auth); the docs recommend isolated sessions with light context. [V] — [OpenClaw docs](https://docs.openclaw.ai/heartbeat)
- Community figures: 8–15K tokens per heartbeat; about $85 a month on a frontier model; one user paid $0.75 per check, $18.75 overnight. Hourly interval is estimated to halve cost and active-hours limits to cut 42%. [E/S, 2026] — [Substack](https://mrprompts.substack.com/p/openclaw-heartbeat-explained-costs), [Notebookcheck](https://www.notebookcheck.net/18-75-overnight-to-ask-Is-it-daytime-yet-The-absurd-economics-of-OpenClaw-s-token-use.1219925.0.html)

### Inferences
- Cheapest design: deterministic checks first (did the inbox, price or page change?), wake the model only on change, run it in an isolated light context on a small model at batch or flex price. That removes most heartbeat cost.

### Gaps
- No public data on what share of a consumer agent's tokens goes to background jobs, or on how Muse and rivals cap them.

## 8. Model choice inside the harness

### Takeaway
Routing easy turns to a small model cut cost 74% in the best-documented test, with a 6-point accuracy drop and a judge that took 21% of spend. Routing inside one session fights the prompt cache, so cheap models belong in sub-agents and side jobs.

### Cited Findings
- LangChain and NVIDIA Switchyard: 145 multi-step tasks; Opus 4.8 alone $11.45 per run at 86.0%; routed $3.00 (74% cheaper) at 80.0%; small model alone $0.72 at 77.7%. 93% of calls went to the small model. Authors could not claim routing beat the small model alone. [V benchmark, 11 Aug 2026] — [LangChain](https://langchain.com/blog/switchyard-agent-routing-benchmark)
- Claude Code uses Haiku for Explore sub-agents through hand-off messages. [V, Apr 2026] — [Claude blog](https://claude.com/blog/lessons-from-building-claude-code-prompt-caching-is-everything)
- Token-efficient tool use: average 14% fewer output tokens, up to 70%; now default on Claude 4 models. [V, Feb 2025] — [Anthropic docs](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/token-efficient-tool-use)
- Arize describes expensive planner plus cheap executors as the emerging default and stresses repeated runs. [S, Aug 2026] — [Arize](https://arize.com/blog/how-cheap-models-changed-multi-agent-economics/)

### Inferences
- Once input is 90% cached, output tokens and cache writes become a large share of the bill, so output-side savings matter more than the 100:1 ratio suggests.

### Gaps
- No independent measurement of small-model compaction quality. Search surfaced an ACL 2026 router benchmark finding several routers fail to beat the single best model; I did not locate the primary.

## 9. Usage controls

### Takeaway
Every agent product bounds cost with allowances; Muse's weekly token meter is the most generous published.

### Cited Findings
- Muse Power: $20 a month, 500M Muse tokens a week, 10 phone calls a day. Maximum: $100, 3B a week. The app shows percentage left; Meta gives no conversion to tasks. [V via search snippet; the help page did not render when fetched] — [Meta Help](https://www.meta.com/help/subscriptions/1021145227643680/), [third-party summary](https://openclawdatabase.com/meta-muse/pricing/)
- Free tier reportedly about 100M tokens a week (attributed to Zuckerberg, not in Meta's docs). [S] — [Gizmodo](https://gizmodo.com/metas-muse-let-me-waste-a-mind-boggling-amount-of-free-compute-on-nothing-in-particular-2000808945)
- ChatGPT agent: 40 messages a month on Plus, 400 on Pro; only user-initiated requests count. Newer secondary sites describe a shared allowance, unconfirmed. [V] — [OpenAI Help](https://help-lb.openai.com/en/articles/11752874-chatgpt-agent)
- Claude: 5-hour and weekly limits since July 2025; Max is 5x and Ultra 10x Pro's weekly usage; a 50% weekly Claude Code promotion ran 13 May–31 Aug 2026. [V] — [Claude support](https://support.claude.com/en/articles/15910845-claude-code-may-july-2026-weekly-limits-promotion), [TechCrunch](https://techcrunch.com/2025/07/28/anthropic-unveils-new-rate-limits-to-curb-claude-code-power-users/), [The New Stack](https://thenewstack.io/claude-ultra-session-limit/)

### Inferences
- A raw-token meter gives users no reason to prefer cheap paths. Counting cached tokens at a discount, or metering by task, would align user behavior with cost.

### Gaps
- Manus credit rates and Perplexity Comet limits not retrieved. Whether Muse tokens count cached input at full weight is not public.

## 10. Ranked levers for a Muse-like workload (researcher's inference, not sourced)

### Takeaway
This table is my inference from the findings above. Harness and product levers plausibly combine to about 3–6x; they overlap and do not multiply cleanly. A more-than-10x gain also needs model price and inference efficiency, which other notes cover.

### Cited Findings
- None; see sections 1–9.

### Inferences
| Rank | Lever | Plausible saving, whole workload | Confidence | Dependency |
|---|---|---|---|---|
| 1 | Cache discipline: stable prefix, deferred tool stubs, forked compaction, frozen memory, TTL fit to job cadence | 1.3–2.5x | High | Baseline hit rate (unknown); provider TTL options |
| 2 | Browser snapshot diet: diffs, snapshots to disk, element refs, result caps, clear old snapshots | 1.3–2x (2–4x on browser tasks) | Medium-high | Harness work; quality checks for early stopping |
| 3 | Small models for sub-agents, compaction, heartbeats, classification | 1.3–2x (up to 4x on routed share) | Medium | Escalation path; about 6-point accuracy risk; cache is per model |
| 4 | Action and plan replay: cross-user selector cache on top merchants; cron jobs saved as scripts | 1.2–2x (3–10x on repeated flows) | Medium | Hit rate; site drift; self-healing fallback |
| 5 | Context editing and tool-result clearing with rolling summary | 1.2–1.8x | Medium-high | Must be cache-aware; overlaps with 2 |
| 6 | Background gating plus batch or flex tier for cron, dream and verification jobs | 1.1–1.5x (2–10x on background share) | Medium | Background share (unknown); latency tolerance |
| 7 | Code mode for multi-call connector tasks | 1.1–1.4x (1.5–5x on those tasks) | Medium | Sandbox compute and security; connector SDK wrappers |
| 8 | Merchant APIs and commerce protocols in place of browser checkout | 1.05–1.3x by end of 2027 (10–50x per covered checkout) | Low-medium | Merchant adoption; payment credentials; Meta partnerships |
| 9 | Retrieval memory tuning and frozen memory snapshots | 1.05–1.2x | Medium | Accuracy trade-off |
| 10 | Metering redesign and caps | Bounds tail cost; no efficiency gain | High | Product and pricing decisions |

### Gaps
- Muse's actual baseline (cache hit rate, tokens per shopping task, background share) is not public, so every range is conditional on that baseline.
