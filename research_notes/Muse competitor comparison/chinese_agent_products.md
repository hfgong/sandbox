# Chinese consumer AI assistant and personal-agent products: engineering notes (as of 2026-12-10)

Labels: **[O]** official/vendor statement · **[M]** third-party measured · **[T]** press, teardown or secondary review · **[S]** speculation. "(snippet)" = seen only in a search-result summary, full text not read. Many 2026 English sources are aggregators; where that is the only source it is said so.

## 1. Usage and positioning: who are the top competitors?

### Takeaway
By usage the top tier is Doubao (far ahead), Qwen and DeepSeek, with Yuanbao small as an app but backed by WeChat; by agent capability the reference designs are Manus (independent again after the Meta deal was unwound), Kimi OK Computer, Zhipu AutoGLM, the Doubao phone assistant, Qwen's Taobao/Alipay shopping agent, and MiniMax Agent.

### Cited Findings
| Product | Usage / status | Label, date |
|---|---|---|
| Doubao (ByteDance) | 419m MAU; 72 opens and 133 min per user per month | [M] QuestMobile, Sep 2026 data, published Nov 2026, via [Hello China Tech](https://hellochinatech.com/p/china-ai-app-rankings) |
| Qwen app (Alibaba) | 158m MAU; only 18 opens and 23 min per user per month. DAU peaked 73.5m in early Feb 2026 on voucher campaigns, about 31m by end-Feb | [M] same source |
| DeepSeek | 123m MAU (down 5.5% from June), 66 opens, 137 min | [M] same source |
| Yuanbao (Tencent) | 37m MAU in Sep 2026, down from about 50m in June. Tencent itself claimed more than 50m DAU and 114m MAU on 2026-02-18 | [M] and [O], same source |
| Kimi | Not in QuestMobile top ten; opens per user down 22% | [M] same source |
| Handset-maker assistants | 783m MAU in aggregate vs 546m for native AI apps (categories overlap) | [M] same source |

- Qwen "300m MAU" is a figure across Taobao, Tmall, Alipay and other surfaces, not the app alone; about 140m "first-time AI shopping experiences" during the 2026 Chinese New Year campaign [T, 2026-05-10] — [TNW](https://thenextweb.com/news/alibaba-integrates-qwen-ai-with-taobao)
- Manus ownership: Meta agreed to buy it for more than $2bn in Dec 2025; China's NDRC prohibited the deal and ordered it reversed on 2026-04-27 [T] — [TechCrunch](https://techcrunch.com/2026/04/27/china-vetoes-metas-2b-manus-deal-after-months-long-probe/). Manus said it "formally resumed independent operations" on 2026-09-01; Caijing (Aug 2026) reported Tencent at about 20% with likely founder control; parent Butterfly Effect raised more than $500m on 2026-10-08 led by Boyu and IDG; it is hiring in Beijing for a China product [T] — [Hello China Tech](https://hellochinatech.com/p/manus-meta-unwind). Fortune noted some Manus staff had already joined Meta's AI team before the unwind [T, 2026-04-28] — [Fortune](https://fortune.com/2026/04/28/china-blocks-meta-manus-deal-ai/)
- Manus 2.0 launched 2026-09-28 with a new harness "Cascade", Automations, purchasable Cloud Computers, and Cue, a separate personal-agent app; no new prices published [T, citing Manus's blog] — [CellCog](https://cellcog.ai/blog/manus-2-0/). Earlier plans reported at $20/$40/$200 per month (snippet, secondary reviews) — [Taskade review](https://www.taskade.com/blog/manus-ai-review)
- Doubao Work (Lark/Feishu + Trae + Coze under the Doubao brand) launched 2026-08-29; Feishu folded into Doubao 2026-07-30 [T, newsletter with no primary citations and at least one garbled figure] — [ShanghAI](https://www.readshanghai.com/p/bytedance-just-liquidated-your-150-mo-saas-stack-with-doubao-work)
- Doubao phone assistant: technical preview 2025-12-01 on the ZTE nubia M153 [O/T] — [Jiemian](https://www.jiemian.com/article/13736059.html); a later Nubia NaviX Ultra went on sale 2026-09-16 [T] — [PANews citing Caixin](https://panews.io/articles/01a13cf8-b32e-750e-8074-a39f759f3206)
- WeChat AI agent: demonstrated June 2026 (swipe right from WeChat home; drives mini-programs) [T, 2026-06-09] — [KuCoin/MarsBit](https://www.kucoin.com/news/flash/wechat-ai-agent-launches-major-internet-platforms-respond); an Oct 2026 status check found no confirmed full public launch [T, low-quality source] — [FoneClaw](https://www.foneclaw.ai/wechat-ai-agent-commandable-super-app.html)

### Inferences
- Engagement, not MAU, separates them: Doubao and DeepSeek are daily-use; Qwen's MAU is campaign- and commerce-driven.
- **What this suggests about Muse (inference):** Manus is the closest design relative to Muse and was inside Meta for roughly Jan–Apr 2026, with some staff staying; it is plausible, but not documented, that Manus engineering practice influenced Hatch. Manus 2.0/Cue (Sep 2026) and Muse (Sep 2026) converge on the same "agent with its own computer, phone number and wallet" shape.

### Gaps
- No primary QuestMobile report read; no Nov–Dec 2026 ranking found. Doubao DAU ("200m+", ShanghAI) is unverified.
- No reliable 2026 usage or engineering detail found for Baidu Wenxin, StepFun, Flowith or Genspark; they were not confirmed as top-tier.

## 2. Agent runtime

### Takeaway
Three runtime patterns coexist: per-task cloud microVM sandboxes (Manus, Kimi), cloud phone/cloud desktop GUI agents (AutoGLM), and OS-level on-device GUI agents with cloud inference (Doubao phone); super-apps (WeChat, Qwen/Taobao) instead use first-party API and mini-program integration.

### Cited Findings
- **Manus context engineering** [O, 2025-07-18, Yichao "Peak" Ji]: KV-cache hit rate is "the single most important metric"; input:output tokens about 100:1; cached Claude Sonnet input $0.30 vs $3 per MTok; keep prompt prefix stable (no second-level timestamps), append-only context, deterministic JSON serialization; mask tools via logit masking and a state machine rather than adding/removing them (tool names share prefixes such as `browser_`, `shell_`); file system as unlimited external memory with restorable compression (keep URL or sandbox path); rewrite `todo.md` to recite goals (about 50 tool calls per task); keep errors in context; vary serialization to avoid few-shot ruts — [Manus blog](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- **Manus 2.0 Cascade** [T citing Manus blog, 2026-09-28]: harness "brings in specialized capabilities only when a project needs them"; in one tested configuration 23.2% fewer tokens, 28.2% less time, 32% lower cost than the prior system; Automations start tasks from events (new email, Slack message), not only schedules; Cloud Computer is a separately purchased always-on environment; Remote Control works on the user's own computer; Cue agents each have "its own email, phone number, wallet, and computer" and hand off work in group chats — [CellCog](https://cellcog.ai/blog/manus-2-0/)
- **Kimi OK Computer** (launched Sep 2025): Moonshot says the agent gets its own virtual computer with Python, terminal and browser [O, snippet] — [Kimi on Medium](https://medium.com/@kimi_moonshot/meet-ok-computer-the-agent-mode-in-kimi-2fb0dbf05ce0). Infrastructure [O vendor case study, 2026-03-12]: Alibaba Cloud ACS Agent Sandbox microVMs, one per request; sub-second start; tens of thousands of sandboxes per minute; hibernation releases CPU/RAM but keeps memory state, temp storage and IP, waking in seconds; memory snapshots clone thousands of identical instances (used for RL exploration); per-agent NAS subdirectories with ACLs; NetworkPolicy blocks inter-agent traffic; E2B SDK compatible; reserved nodes with overflow to serverless when queue exceeds about 500 pods or 30 s — [Alibaba Cloud](https://www.alibabacloud.com/blog/602942)
- **AutoGLM** (Zhipu/Z.ai): each user gets a cloud phone and an Ubuntu cloud computer so tasks run in the cloud without occupying the local screen; in a hands-on test the cloud computer could only drive the browser [T, 2025] — [36Kr](https://eu.36kr.com/en/p/3431965792144772). Open-AutoGLM (Dec 2025) is a screenshot → vision model → action loop over ADB/HDC with the AutoGLM-Phone-9B model [T] — [TechNode](https://technode.com/2025/12/09/zhipu-ai-open-sources-autoglm-an-ai-agent-model-capable-of-full-phone-operation/)
- **Doubao phone assistant**: reads the screen and taps rather than calling app APIs; critics attribute cross-app control to the system permission INJECT_EVENTS granted through the OEM [T] — [Jiemian](https://www.jiemian.com/article/13736059.html). Third-party analyses say tasks run on a background virtual display and each step sends a screenshot plus context to a cloud model [T, snippet, unconfirmed by ByteDance] — [CSDN analysis](https://openeuler.csdn.net/6a71fba9662f9a54cb97cbd2.html)
- **WeChat agent**: calls mini-programs that developers integrate (automatic mode or development mode); "Mini-programs that have not been integrated cannot be invoked by WeChat AI" [T, 2026-06-09] — [KuCoin/MarsBit](https://www.kucoin.com/news/flash/wechat-ai-agent-launches-major-internet-platforms-respond)
- **MiniMax Agent**: web and desktop; saved Skills and "Experts", MCP servers, Agent Team sub-agents, scheduled tasks, optional long-term memory [T, snippet] — [The Rundown](https://www.therundown.ai/tools/minimax-agent)
- **Alibaba open source**: QwenPaw (agentscope-ai) is a self-hosted personal assistant with skills, MCP, spawnable agents and Markdown memory; v2.3.0 dated 2026-11-11 [O, snippet] — [GitHub](https://github.com/agentscope-ai/QwenPaw)

### Inferences
- Per-task microVM plus hibernate/snapshot is now commodity infrastructure in China (Alibaba sells it as a product), so per-user persistent VMs are an economic choice, not a technical barrier.
- **What this suggests about Muse (inference):** (a) Hatch very likely keeps a stable system-prompt/tool prefix, append-only history and deterministic serialization, and masks or lazily loads tools rather than editing the tool list; with about 339 connectors, on-demand loading in the style of Cascade or skills folders is close to mandatory. (b) Muse's file-based memory and any todo/plan files match Manus's "file system as context" and recitation rules. (c) A per-user always-on VM is only affordable with Kimi-style hibernation (release CPU/RAM, keep disk and memory image) and snapshot-based fast wake; expect Muse VMs to sleep when idle and wake for cron/hooks. (d) Muse has no public cloud-phone analogue; for mobile-only services it would need either connectors or a cloud Android device as AutoGLM uses, and the SAEP episode (section 3) shows GUI automation of third-party apps invites blocking.

### Gaps
- Manus's sandbox vendor and VM lifecycle were not confirmed from a primary source in this pass. No engineering post found for Coze Space, Doubao Work, Qwen app or Yuanbao runtimes. UI-TARS's link to the Doubao phone assistant is not confirmed.

## 3. Permission and security model

### Takeaway
Chinese designs converge on tiered authority with mandatory human confirmation for payments and other sensitive actions, pushed both by regulation and by platform owners that block uninvited GUI agents.

### Cited Findings
- **Platform blocking, Dec 2025**: within about a day of launch WeChat showed "abnormal login environment" and forced logouts (WeChat said existing risk controls were triggered, no special action); Taobao, Xianyu, Damai and two state banks refused logins; on 2025-12-05 Doubao restricted finance apps and some games [T] — [Jiemian](https://www.jiemian.com/article/13736059.html); [Asia Tech Lens](https://www.asiatechlens.com/p/why-bytedance-ai-phone-hit-a-wall)
- **SAEP (2026)**: Doubao's Screen Automation declaration protocol opened a 30-day notice window on 2026-09-14; default is allow, apps must opt out; apps can allow or block per app, page or intent; payments, authentication, publishing, deletion and permission changes always require user confirm/takeover and app policy cannot relax that; enforcement at system control points with app-auditable logs [T, single press source chain] — [Post-Cutoff citing Pandaily](https://postcutoff.com/e/2026-10-14-doubao-phone-assistant-saep-third-party-apps-opt-out/)
- By 2026-10-14, 155 apps had refused (66 Tencent-ecosystem including WeChat and QQ, 23 Alibaba-ecosystem including Taobao and Alipay, plus Meituan, Pinduoduo, Xiaohongshu, DeepSeek, carriers, banks); of the top ten apps only Douyin and JD.com did not refuse [T] — [PANews citing Caixin](https://panews.io/articles/01a13cf8-b32e-750e-8074-a39f759f3206); another count gives 151 — [Post-Cutoff](https://postcutoff.com/e/2026-10-14-doubao-phone-assistant-saep-third-party-apps-opt-out/)
- **Regulation**: CAC-led agent rules require developers to define three tiers (user-only decisions, decisions needing user authorization, autonomous decisions); users keep "final decision-making power" and agents may not exceed "the scope authorized by the user" [T, 2026-05-11, describing a consultation draft] — [EastFrontier](https://eastfrontier.com/2026/05/11/chinas-agentic-ai-policy-wants-to-keep-humans-in-the-loop/). Other summaries say CAC/NDRC/MIIT issued "Implementation Opinions" on 2026-05-08, effective 2026-07-15 (snippet); sources conflict on draft vs final and binding vs guidance — [NYU Shanghai](https://rits.shanghai.nyu.edu/ai/china-issues-first-national-policy-framework-dedicated-to-ai-agents/)
- Anthropomorphic-interaction measures effective 2026-07-15 reportedly led Doubao and Qwen to shut user-built companion agents and delete their data (snippet, blog-grade sources) — [TechTimes](https://www.techtimes.com/articles/319703/20260704/china-ai-companion-law-arrives-july-15-doubao-qwen-agent-data-will-deleted.htm)
- **Payments**: "Alipay's AI Pay requires user confirmation" [T, 2026-03-20] — [Caixin](https://www.caixinglobal.com/2026-03-20/in-depth-ai-agents-ignite-global-battle-for-the-future-of-payments-102425259.html); Qwen's Taobao flow hands off to the user only for final confirmation [T] — [TNW](https://thenextweb.com/news/alibaba-integrates-qwen-ai-with-taobao)
- **Isolation**: Kimi sandboxes use hardware-isolated microVMs, per-agent storage ACLs and inter-agent network policy [O vendor] — [Alibaba Cloud](https://www.alibabacloud.com/blog/602942)

### Inferences
- Opt-out-by-default GUI automation failed commercially: nearly every major app refused. Integration by consent (mini-programs, MCP, first-party APIs) is the path that works.
- **What this suggests about Muse (inference):** Sentinel as a separate authority that gates outbound actions matches where China's rules and SAEP landed: a non-relaxable baseline for payment, authentication, publishing, deletion and permission changes, enforced outside the model at control points, with audit logs. It makes it more likely that Sentinel uses action classes with fixed confirm tiers rather than purely model-judged risk. Credential surrogates fit the reported principle that agents should not hold credentials for user-reserved actions.

### Gaps
- No published detail found on credential handling or prompt-injection defences for Manus, Kimi, Doubao, Qwen or Yuanbao. A Zhihu security analysis of the Doubao phone as an attack-chain link exists but was not read: [Zhihu](https://zhuanlan.zhihu.com/p/2009943972991235519). The primary Chinese regulatory text was not read.

## 4. Tools, connectors, ecosystems and payments

### Takeaway
MCP is the common connector layer (marketplaces with 1,000+ servers), but the decisive assets are closed first-party ecosystems: Taobao/Alipay for Qwen, mini-programs/WeChat Pay for Tencent, and A2A links between WeChat and handset assistants.

### Cited Findings
- ModelScope MCP marketplace launched with more than 1,000 services; Ant released a payments MCP server (pay, check status, refund); Tencent Cloud announced an MCP marketplace in April 2025 [T, 2025, snippet] — [Tech Edition](https://www.techedt.com/chinese-tech-companies-race-to-expand-ai-services-using-new-open-standard-protocol); a community index cites 1,400+ on ModelScope (snippet) — [awesome-china-mcp](https://github.com/zackchewa/awesome-china-mcp)
- Qwen–Taobao (May 2026): access to 4bn+ Taobao/Tmall items; Alibaba-built "skills" for logistics, customer service and after-sales; price tracking, try-on, ordering; demo ordered 40 bubble teas via Taobao Instant Commerce with loyalty discounts and Alipay checkout [T citing Reuters] — [TNW](https://thenextweb.com/news/alibaba-integrates-qwen-ai-with-taobao)
- Alipay AI Pay debuted 2025-09-13; more than 100m users and 200m transactions during the 2026 Chinese New Year holiday; Ant's Agentic Commerce Trust Protocol (ACT) is described as making "every AI action traceable and verifiable" [T, 2026-03-20] — [Caixin](https://www.caixinglobal.com/2026-03-20/in-depth-ai-agents-ignite-global-battle-for-the-future-of-payments-102425259.html). ACT's launch date is inconsistent across sources (Jan 2025, Jan 2026 or May 2026) — [Wikipedia](https://en.wikipedia.org/wiki/Agentic_commerce)
- WeChat agent: Meituan, Ctrip and Tongcheng announced integration; payment via WeChat Pay; WeChat is building A2A links with Huawei, Xiaomi, Honor, OPPO and vivo assistants, Honor first [T, 2026-06-09] — [KuCoin/MarsBit](https://www.kucoin.com/news/flash/wechat-ai-agent-launches-major-internet-platforms-respond). Yuanbao itself cannot directly drive WeChat Pay or most mini-programs (snippet) — [36Kr](https://eu.36kr.com/en/p/4031288845244041)
- Manus/Cue: event-triggered Automations over connected services; each Cue agent has its own wallet [T citing Manus] — [CellCog](https://cellcog.ai/blog/manus-2-0/)

### Inferences
- **What this suggests about Muse (inference):** Muse's Stripe Link payments parallel AI Pay: a wallet-side trust layer with user confirmation and traceability rather than the agent holding card data. China's volumes (hundreds of millions of agent payments in a holiday week) came from first-party catalogues plus subsidies, which Muse lacks outside Meta's own surfaces; expect Muse commerce to lean on merchant-side protocols. Chinese MCP catalogues of 1,000+ suggest Muse's 339 connectors are a curated subset, probably vetted through Sentinel.

### Gaps
- No primary ACT specification read. No current (late-2026) MCP counts for Baidu or Tencent. No connector counts for Doubao, Kimi or Yuanbao.

## 5. Memory

### Takeaway
Consumer memory is live in Doubao and Qwen but thinly documented: summaries rather than raw logs, with view/delete controls; the best-documented agent memory designs are file-based (Manus, QwenPaw) or hybrid vector search (Kimi on Lindorm). No vendor memory benchmark was found.

### Cited Findings
- Doubao rolled out global memory in early 2026; users can switch it off and view or delete individual memories [T, Feb 2026, user post] — [Zhihu](https://zhuanlan.zhihu.com/p/2004227382152798788); a review says it stores distilled structured summaries, not raw dialogue [T, snippet] — [SMZDM](https://post.smzdm.com/p/anvo2202/)
- Qwen tested "explicit memory": the user triggers a save and the assistant confirms it [T, date unclear, snippet] — [AIbase](https://news.aibase.com/news/21891)
- A 2026 cross-app test found Qwen and Doubao carried identity and preferences into next-day chats while DeepSeek and Yuanbao behaved statelessly [T, snippet] — [Sohu](https://www.sohu.com/a/1074438457_122996432)
- Doubao phone "global memory" links saved schedules, restaurants and birthdays across apps [T] — [Jiemian](https://www.jiemian.com/article/13736059.html)
- Kimi uses Alibaba's Lindorm (table, search and vector engines, RRF hybrid retrieval) for search and memory data [O vendor, 2026-03-12] — [Alibaba Cloud](https://www.alibabacloud.com/blog/602942)
- Manus treats sandbox files as persistent externalized memory [O, 2025] — [Manus blog](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus); QwenPaw keeps three-layer memory as editable Markdown built on ReMe [O, snippet] — [GitHub](https://github.com/agentscope-ai/QwenPaw)

### Inferences
- **What this suggests about Muse (inference):** Muse's file-plus-Postgres design sits between the two documented Chinese patterns: editable files (Manus, QwenPaw) and a database with vector plus keyword hybrid retrieval (Kimi). Kimi's use of RRF hybrid search makes it more likely that Muse's claims table is queried with lexical and MiniLM-embedding retrieval fused, rather than embeddings alone. User-visible, per-item deletable memories are the regional norm.

### Gaps
- No official memory launch posts, retention rules or benchmarks (e.g., LoCoMo/LongMemEval scores) found for any Chinese consumer app.

## 6. Voice and avatar

### Takeaway
Doubao has the most developed real-time stack: end-to-end speech since Jan 2025, an audio-video call model, and a native full-duplex model with in-call tool use (June 2026), carried over Volcano Engine RTC.

### Cited Findings
- Doubao Realtime Voice (Jan 2025) is a unified speech understanding and generation model replacing the ASR → LLM → TTS cascade, with barge-in [O] — [ByteDance Seed](https://seed.bytedance.com/zh/blog/%E8%B1%86%E5%8C%85%E5%AE%9E%E6%97%B6%E8%AF%AD%E9%9F%B3%E5%A4%A7%E6%A8%A1%E5%9E%8B%E4%B8%8A%E7%BA%BF%E5%8D%B3%E5%BC%80%E6%94%BE-%E6%83%85%E5%95%86%E6%99%BA%E5%95%86%E5%8F%8C%E9%AB%98)
- Doubao real-time audio-video call model 1.0 (SeedRealtime) API went live on 19 Nov (year not confirmed in snippet): one end-to-end model for "see, listen, speak" [T, snippet] — [iFeng](https://tech.ifeng.com/c/8yBFqL4cEQv)
- Doubao Realtime Voice 3.0 (Seeduplex) API launched 2026-06-18: native full-duplex, dynamic end-of-turn, noise robustness, direct tool calls during conversation [T, snippet] — [10jqka](https://news.10jqka.com.cn/20260618/c677581210.shtml)
- Volcano RTC uses a WebRTC transmission network with nearest-edge access; about 1 s end-to-end response in the cascaded configuration [T, snippet] — [Toutiao](https://www.toutiao.com/zixun/7525301360561276966)
- Manus/Cue agents can make and receive calls and texts on their own phone numbers in select countries [T citing Manus on X, 2026-09-28] — [CellCog](https://cellcog.ai/blog/manus-2-0/)

### Inferences
- **What this suggests about Muse (inference):** A full-duplex speech model that calls tools mid-conversation is the published state of the art; Muse Realtime Voice likely either does the same or bridges a speech front end to the Hatch agent asynchronously. Nothing found indicates a Chinese consumer avatar product comparable to Muse Avatar.

### Gaps
- No latency figures or architecture for Seeduplex; no avatar stack details found.

## 7. Cost and serving at consumer scale

### Takeaway
ByteDance reports token volume at a scale (180 trillion per day) where caching and routing dominate economics; published levers are cache discounts of 80%, small-model triage, harness efficiency and sandbox hibernation.

### Cited Findings
- Doubao models: more than 120 trillion tokens per day by March 2026 [O via press, 2026-04-02] — [Wedoany](https://en.wedoany.com/shortnews/133429.html); more than 180 trillion per day by June 2026, over ten times a year earlier [O via press] — [KuCoin](https://www.kucoin.com/news/flash/volcanic-engine-launches-doubao-2-1-with-daily-token-usage-exceeding-180-trillion)
- Doubao 2.1 Pro priced at RMB 6 input / RMB 30 output per million tokens, RMB 1.2 on cache hit, framed as the end of the price war [T, snippet] — [BigGo Finance](https://finance.biggo.com/news/f7f43ea9-735a-4fe2-81b7-ca5758ef3dad); another source gives ¥3.2 input and a "Seed Mini" under $0.03 per million for triage and routing [T, unverified] — [ShanghAI](https://www.readshanghai.com/p/bytedance-just-liquidated-your-150-mo-saas-stack-with-doubao-work)
- Manus: 100:1 input-to-output ratio and a 10x cached/uncached price gap make cache hits the main cost lever [O, 2025] — [Manus blog](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus); Cascade cut run cost 32% in one configuration [T citing Manus] — [CellCog](https://cellcog.ai/blog/manus-2-0/)
- Kimi: hibernation, burst CPU at start-up, and reserved-plus-serverless overflow scheduling reduce sandbox cost [O vendor] — [Alibaba Cloud](https://www.alibabacloud.com/blog/602942)

### Inferences
- **What this suggests about Muse (inference):** With a comparable 100:1 token ratio, Muse's serving cost depends on prefix-cache hit rate; a Spark/Wonder split is likely used as cheap-triage versus heavy-reasoning routing, as ByteDance reportedly does with a mini model, and long-lived per-user context favours stable prefixes over frequent memory rewrites into the system prompt.

### Gaps
- Official Volcano Engine price pages not read; secondary sources conflict on 2.1 Pro input price. No token or cost disclosures for Qwen app, Yuanbao or Kimi consumer serving.
