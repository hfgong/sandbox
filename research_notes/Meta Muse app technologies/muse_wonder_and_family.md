# Muse Wonder and the rest of Meta's Muse model family (state as of 2026-12-10)

Reading notes for the report writer:

- **Headline correction to the brief's premise.** Muse Wonder is NOT a media-generation or world model. It is Meta's frontier text-output agentic reasoning model (released 2026-10-12), a tier above Muse Spark. The media-generation members of the family are **Muse Image** (launched 2026-07-07) and **Muse Video** (previewed 2026-07-07, no confirmed general release found).
- **Naming correction.** "Muse" is also the name of a real, separate consumer product: Meta's personal AI agent app (iOS, Android, muse.ai, WhatsApp), launched 2026-09-08. The Meta AI app (with the Vibes feed) still appears in sources as a distinct product. No source I read says the Meta AI app was renamed to Muse, and none explains the relationship between the two apps.
- **Source-confidence labels used below.** "Read directly" = I extracted the document text myself (only the Muse Wonder model card PDF). "Fetched" = page was fetched and summarized by a fetch tool, so quoted wording should be treated as close paraphrase unless marked. "Snippet only" = seen only in a search-result summary, page not opened; treat as lower confidence.
- Benchmark numbers in Meta's Wonder launch blog and the Muse Image/Video blog are in chart images that my tools could not read; exact scores below come from third parties where noted.

## 1. What is Muse Wonder? Announcement date, team, modality, positioning relative to Muse Spark

### Takeaway
Muse Wonder (with a stronger sibling, Muse Wonder Full) is Meta's first "frontier" model series, released 2026-10-12, built for long-running personal and professional agent tasks; it takes text, image, video and audio in and produces text only. It sits above Muse Spark (the app's existing model, at version 1.3 by October 2026) as the larger, more expensive tier, and is not an image or video generator.

### Cited Findings
- Official model card (read directly): names "Muse Wonder and Muse Wonder Full"; provider "Meta Platforms, Inc. or Meta Platforms Ireland Limited"; date of release October 12, 2026; modalities "Input: text, image, video, audio / Output: text"; context length "1M tokens at inference"; website dev.meta.ai. — [Muse Wonder Model Card, Meta, 2026-10-12, with an ExploitGym correction dated 2026-10-23](https://research.meta.ai/static/muse-wonder-model-card)
- Model card intended uses (read directly): general assistance and reasoning; coding and software engineering; "personal and professional agents" via tool use and interaction with applications; domain knowledge work (law, finance, health); multimodal understanding of documents, screenshots, charts, images and video; research and development. — [Muse Wonder Model Card](https://research.meta.ai/static/muse-wonder-model-card)
- Meta's launch post (fetched) is titled "Muse Wonder: A Frontier Model For Personal & Professional AI Agents", dated 2026-10-12, and describes the series as Meta's most capable models with state-of-the-art performance on personal and professional agentic tasks. No authors are named; the page refers to teams across Meta. — [Meta research blog, 2026-10-12](https://research.meta.ai/blog/muse-wonder)
- The launch post pairs two named capabilities: "Active Memory" (retaining and retrieving user context across conversations) and "Active Focus" (persisting toward goals, adapting to blockers, checking in before important actions). — [Meta research blog, 2026-10-12](https://research.meta.ai/blog/muse-wonder)
- Positioning vs Spark (fetched): Muse Spark introduced Meta's approach to predictable scaling; Wonder builds on it across pretraining and reinforcement learning with "larger, stronger base models"; a scaling chart compares Muse Wonder Full against Muse Spark 1.3. — [Meta research blog, 2026-10-12](https://research.meta.ai/blog/muse-wonder)
- CNBC (fetched, 2026-10-12, Jonathan Vanian): Wonder's codename was "Watermelon"; it is Meta's most advanced option for powering digital assistants, aimed at multi-step real-world tasks such as restaurant reservations. Alexandr Wang (Meta's AI chief) is the quoted executive: "We specifically tried to train the model to be able to try other approaches instead of stalling." — [CNBC, 2026-10-12](https://www.cnbc.com/2026/10/12/meta-muse-wonder-ai-model-agent.html)
- Access and pricing: Muse Wonder (API model ID `muse-wonder-1.0`) is on the Meta Model API at $4 per million input tokens and $20 per million output tokens; Muse Wonder Full is not on the API and is only available to Muse Code subscribers. — [The Batch, DeepLearning.AI, 2026-10-23](https://www.deeplearning.ai/the-batch/meta-releases-wonder-opens-spark/); [eesel.ai, published 2026-10-14, updated 2026-11-25 (third-party blog)](https://www.eesel.ai/blog/meta-muse-wonder)
- CNBC reports Wonder Full requires the $50 or $200 monthly Muse Code plans, and that access to Wonder in the Muse app requires a $20 or $100 monthly subscription. Meta said API pricing is "meaningfully below" leading OpenAI and Anthropic models. — [CNBC, 2026-10-12](https://www.cnbc.com/2026/10/12/meta-muse-wonder-ai-model-agent.html)
- The eesel.ai write-up says Wonder Full is limited to the Muse Code Power ($50/month) and Maximum ($200/month) plans and that setting Wonder to `max` reasoning effort does not select Full. — [eesel.ai, updated 2026-11-25 (third-party)](https://www.eesel.ai/blog/meta-muse-wonder)
- Organizational context: Meta Superintelligence Labs (MSL) is led by Chief AI Officer Alexandr Wang, whose TBD Lab manages Meta's large language models; Nat Friedman leads Products and Applied Research (consumer integration). — [Wikipedia, "Meta Superintelligence Labs", accessed 2026-12-10](https://en.wikipedia.org/wiki/Meta_Superintelligence_Labs)

### Inferences
- The "Spark, Wonder" naming is a capability ladder for the text/agent models (Ember below Spark, Wonder above), not a split between reasoning and media generation. Media generation is handled by separately named models (Muse Image, Muse Video).
- Because Wonder outputs text only, any image or video the user sees in a Meta app is not produced by Wonder itself.

### Gaps
- Meta names no individual authors or a specific sub-team (for example TBD Lab) for Wonder in the launch post or model card. The Wang attribution comes from CNBC's reporting.
- The model card and blog text do not state a knowledge cutoff, parameter count, or architecture.
- I did not find Mark Zuckerberg's or Alexandr Wang's own social posts about Wonder.

## 2. Architecture, training and technical documentation (Wonder; and Muse Image / Muse Video as the actual media models)

### Takeaway
Meta has disclosed almost nothing about Wonder's architecture: only that it scales up pretraining and reinforcement learning on larger base models, trained at the Prometheus data center, with an 8-page model card and no technical paper. For Muse Image and Muse Video, Meta likewise has not named the generative architecture (no statement of diffusion, flow matching or autoregression found); what it describes is behavioral: Muse Image is a reasoning model trained with RL that plans, calls search and code tools, and self-refines, with quality scaling roughly log-linearly with test-time compute.

### Cited Findings
**Muse Wonder**
- The launch post says the models were trained at Meta's "gigawatt-scale Prometheus data center" using pretraining and reinforcement learning, building on "larger, stronger base models". No parameter count or architecture is given. — [Meta research blog, 2026-10-12](https://research.meta.ai/blog/muse-wonder)
- The model card (read directly) contains no architecture, parameter, training-data or knowledge-cutoff fields beyond: "The model was trained on multilingual training data, with substantial representation across worldwide languages." — [Muse Wonder Model Card](https://research.meta.ai/static/muse-wonder-model-card)
- The Batch states the model card "reveals very little about the model's architecture or how it was trained", and lists knowledge cutoff, parameter count, architecture, training datasets and training methods as undisclosed for the Wonder models. — [The Batch, 2026-10-23](https://www.deeplearning.ai/the-batch/meta-releases-wonder-opens-spark/)
- The Batch reports API-level features: six reasoning levels (minimal through max), always-on reasoning, tool calling, structured outputs, text output up to 128,000 tokens, and 139 tokens/second for Muse Wonder. — [The Batch, 2026-10-23](https://www.deeplearning.ai/the-batch/meta-releases-wonder-opens-spark/)
- Known limitations in the model card (read directly): "Visual and spatial reasoning, especially 3D tasks, remains a known limitation"; performance "can vary with quantization, serving configuration, prompts, tools, and the agent harness"; not intended for under-18 users. — [Muse Wonder Model Card](https://research.meta.ai/static/muse-wonder-model-card)
- Documentation status: the launch post links the model card and the Meta Superintelligence Scaling Framework; a full safety report was described as "available soon". No separate technical report or system card is linked. — [Meta research blog, 2026-10-12](https://research.meta.ai/blog/muse-wonder)

**Muse Image and Muse Video (the media-generation models)**
- Meta's research post "Introducing Muse Image and Muse Video" (2026-07-07, Meta Superintelligence Labs) calls them MSL's first media generation models. Muse Video is described as built on the same pretraining base as Muse Image, with native audio support. — [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/)
- Per the fetched summary of that post, it does not name the generative architecture (no mention of diffusion, flow matching, autoregressive modeling, tokenizers, distillation, or video duration). It attributes improvements to reinforcement learning and test-time compute scaling. — [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/)
- Agentic behavior: during RL, Muse Image learned to write and run code (for accurate plots and QR codes, and to use rendered figures to improve images) and to search the web to ground images in current facts. — [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/)
- Self-refinement: the model edits drafts locally, regenerates from scratch, or switches to tools; Meta says this behavior emerged during RL training because it earned higher reward. — [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/); restated in [Meta developer blog, 2026-08-25](https://dev.meta.ai/resources/blog/build-with-muse-Image)
- Test-time compute: quality rises with more reasoning, tool calls and refinement steps, with an "approximately log-linear" relation to human-preference Elo; best-of-N sampling "saturates quickly". — [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/)
- Editing and composition: edits change only what is requested and stay coherent across turns; multi-reference composition can combine people, objects, clothing, styles and environments, with text and images interleaved in prompts. — [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/)
- Developer facts for Muse Image: model ID `muse-image-1.0`; $0.01 per image on the Meta Model API; "Output is high-quality up to 1600px"; endpoints `POST /v1/images/generations` and `POST /v1/images/edits`; described as "a reasoning model that plans layout before drawing"; "Exact text rendering varies run to run." — [Meta developer blog, "Build with Muse Image", 2026-08-25](https://dev.meta.ai/resources/blog/build-with-muse-Image)
- Muse Video's acknowledged weak spots: Meta says it is investing in "areas with current performance gaps, such as audio-video synchronization" and physically accurate motion. — [AI at Meta on X, 2026-07-07](https://x.com/AIatMeta/status/2074600027733860758)

### Inferences
- Describing Muse Image as a reasoning model with a chain of thought that plans layout, calls tools and reflects on drafts suggests an LLM-style reasoning loop wrapped around (or unified with) image synthesis, rather than a plain prompt-to-pixels pipeline. Whether the pixel generator is autoregressive, diffusion-based or a hybrid is not stated in anything I read.
- "Same pretraining base" for Muse Image and Muse Video suggests a shared visual foundation model, but Meta gives no detail.

### Gaps
- No paper, technical report or model card for Muse Image or Muse Video was found. The fetched Muse Image/Video post appeared truncated at the end, so late sections (possibly more technical or safety detail) may be missing from these notes.
- Not disclosed in sources read: Muse Video clip length, resolution, frame rate; Muse Image latency; any distillation for speed. A "10-second limit" for Muse Video appears only as an unofficial observation in a third-party blog (snippet only), so it is not reported as fact.
- No disclosure of training data for any of these models.

## 3. Benchmarks, leaderboards and reviewer comparisons

### Takeaway
Independent Artificial Analysis scoring puts Muse Wonder Full at 56 and Muse Wonder at 52 on its Intelligence Index, close to but behind Claude Opus 5.5 (58), and the buyable API version trails the headline Full numbers. For media, Meta claimed Muse Image was No. 2 on Arena for text-to-image and both editing categories and Muse Video No. 3 for text-to-video as of 2026-07-05; other trackers and later snapshots show lower placements.

### Cited Findings
**Muse Wonder**
- Artificial Analysis Intelligence Index (as reported by The Batch): Wonder Full 56, tied for second overall, two points behind Claude Opus 5.5 and equal to Claude Sonnet 5.5; Wonder 52, seventh overall; Muse Spark 1.3 (former flagship) 48. — [The Batch, 2026-10-23](https://www.deeplearning.ai/the-batch/meta-releases-wonder-opens-spark/)
- AA-Omniscience Index: Wonder Full 30 (8th), Wonder 25 (10th); The Batch notes low knowledge scores partly offset by low hallucination rates. Cost to run the Intelligence Index: $4.52 per task for Wonder, fifth-highest among current models. — [The Batch, 2026-10-23](https://www.deeplearning.ai/the-batch/meta-releases-wonder-opens-spark/)
- Meta's comparison set (model card, read directly): GPT-6 Astra, Claude Fable 5.1 and Claude Opus 5.5, all at max reasoning effort. Benchmarks listed: Personal Superintelligence Index (internal composite of Agents' Last Exam, AutomationBench-AA, FocusBench, JobBench, GDP.pdf, VBT, DRACO), Harvey LAB-AA v1.1, Vals Finance Agent V2, HealthBench Pro, OSWorld V2.1, MemoryBench (internal), Terminal-Bench 4.0, DeepSWE v1.1, SWE-Marathon, ProgramBench, AA Intelligence Index v4.3. — [Muse Wonder Model Card](https://research.meta.ai/static/muse-wonder-model-card)
- Meta's own caveat (read directly): internally generated competitor runs "remain best-effort: prompts, tools, and runtime may not be optimally tuned for proprietary models"; the SWE-Marathon row "is not a controlled common-harness comparison". — [Muse Wonder Model Card](https://research.meta.ai/static/muse-wonder-model-card)
- Third-party transcription of Meta's table (Wonder Full / Wonder API / Fable 5.1 / GPT-6 Astra / Opus 5.5): AA Index 56 / 52 / 53 / 53 / 58; Terminal-Bench 4.0-AA 57.1 / 52.0 / 52.0 / 59.1 / 59.6; SWE-Marathon 57.5 / 53.1 / 45.6 / 42.5 / 46.3; OSWorld V2.1 partial 78.4 / 72.6 / 80.7 / 75.8 / 81.8; MemoryBench 85.5 / 85.6 / 79.0 / 81.4 / 81.5. — [eesel.ai, updated 2026-11-25 (third-party; not checked against Meta's chart images)](https://www.eesel.ai/blog/meta-muse-wonder)
- Criticisms collected by the same third-party piece: headline scores belong to Wonder Full, which cannot be bought per token; the API version costs the same as Opus 5.5 while trailing it by six index points; one developer found Wonder much worse than Opus 5.5 on a single image-to-HTML test. — [eesel.ai, updated 2026-11-25 (third-party)](https://www.eesel.ai/blog/meta-muse-wonder)

**Muse Image and Muse Video**
- Meta's claim: by Arena human-preference Elo as of 2026-07-05, Muse Image ranked No. 2 for text-to-image, single-image editing and multi-image editing, and Muse Video ranked No. 3 for text-to-video. Exact Elo scores and competitor names are in chart images. — [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/)
- Snippet only: a crypto-news write-up says only OpenAI's GPT Image 2 (1385) ranked above Muse Image on Arena's text-to-image board at launch. — [CryptoBriefing, July 2026](https://cryptobriefing.com/meta-muse-image-arena-rankings/)
- Snippet only: on Artificial Analysis's Image Arena, Muse Image debuted at No. 5 in text-to-image and No. 4 in image editing, behind Nano Banana 2, GPT Image 2 (high) and MAI-Image-2.6-Preview; at $0.01 per image it was described as over 6x cheaper than the next Pareto-frontier model, Nano Banana 2. — [AlphaSignal, 2026](https://alphasignal.ai/news/meta-s-muse-image-hits-top-5-rankings-for-just-one-cent)
- Snippet only, and conflicting with the launch claim: an Arena model page lists Muse Image at rank #13 for text-to-image with a ranking update dated 2026-11-16. The URL I saw includes a "3d-modeling" category path, so this may be a category rank rather than the overall rank. — [arena.ai Muse Image page](https://arena.ai/leaderboard/image/text-to-image/3d-modeling/models/muse-image-0g80)
- Press framing: coverage positioned Muse Image against Google's Nano Banana 2, Grok and ChatGPT Images. — [Free Press Journal, July 2026 (snippet only)](https://www.freepressjournal.in/tech/meta-launches-muse-image-muse-video-to-rival-googles-nano-banana-grok-chatgpt-images-all-details)

### Inferences
- The gap between Meta's "No. 2 on Arena" claim (July 2026) and the lower placements on Artificial Analysis at debut and on an Arena page in November 2026 is consistent with different arenas, different categories and five months of competitor releases; the sources do not let me say which rank is current overall.
- For Wonder, the fairest consumer-relevant comparison is the API "Muse Wonder" column, not Wonder Full.

### Gaps
- I could not read exact scores from Meta's chart images (Wonder blog; Muse Image/Video blog).
- No independent head-to-head of Muse Video against Veo, Sora, Kling or Runway was found, and no current Artificial Analysis video-arena placement for Muse Video.
- I did not open the live Arena or Artificial Analysis leaderboards; the December 2026 standings are unverified.

## 4. Which app features does it power?

### Takeaway
As of the latest dated evidence (third-party, 2026-11-25), Wonder had not yet rolled out in the Muse agent app, which still ran on Muse Spark 1.3; Meta said Wonder would "soon" power Muse experiences for subscribers first, plus artifact generation. Image creation and editing across Meta AI, Instagram Stories and WhatsApp is powered by Muse Image, while no source confirms Muse Video is live in Vibes or anywhere else.

### Cited Findings
**Wonder in consumer apps**
- Meta's launch post: Muse Wonder "will soon power experiences in Muse, rolling out first to subscribers", and will also power artifact generation and other processes that need more intelligence. — [Meta research blog, 2026-10-12](https://research.meta.ai/blog/muse-wonder)
- Launch demos named in coverage: a 3D kitchen game built from image inputs, a running plan across apps, custom swag ordering from photos, and a seating chart. — [eesel.ai, updated 2026-11-25 (third-party)](https://www.eesel.ai/blog/meta-muse-wonder); [Meta research blog, 2026-10-12](https://research.meta.ai/blog/muse-wonder)
- Status check: as of an update dated 2026-11-25, Wonder was "not yet rolled out" in the Muse app, which "still runs on Spark 1.3"; no date or tier was given. — [eesel.ai, updated 2026-11-25 (third-party)](https://www.eesel.ai/blog/meta-muse-wonder)
- CNBC reported that Muse app users need a $20 or $100 monthly subscription to access Wonder. — [CNBC, 2026-10-12](https://www.cnbc.com/2026/10/12/meta-muse-wonder-ai-model-agent.html)

**The Muse app itself (distinct from the Meta AI app)**
- Meta launched "Muse", a personal AI agent, on 2026-09-08 (post updated 2026-11-10): "Muse is a personal AI agent. It doesn't just answer questions, it actually does the work." It is rolling out in the US on iOS, Android and muse.ai, works in WhatsApp, and is "coming soon to AI glasses". — [Meta Newsroom, 2026-09-08](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)
- The app is "powered by" Muse Spark (the linked URL references version 1.3). It runs on "Muse Secure VM, a dedicated secure computer with its own browser", with a separate Sentinel agent that must approve internet access. — [Meta Newsroom, 2026-09-08](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)
- Features: background work after the app closes, memory with a "forget" control, proactive suggestions, purchases through Link by Stripe using one-time-use cards, permission prompts before sensitive actions, an audit trail. The post does not mention image or video generation, Vibes, or artifacts. — [Meta Newsroom, 2026-09-08](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)
- Snippet only: TechCrunch reported two paid tiers at launch, Power at $20/month and Maximum at $100/month. — [TechCrunch, 2026-09-08](https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/)

**Muse Image features in the Meta AI app and other Meta apps**
- Muse Image is "the first image generation model from Meta Superintelligence Labs, now available in Meta AI". Features in Meta AI: generation and editing (placing yourself at landmarks, erasing photobombers, QR codes, legible text for infographics); a presets panel (photo restoration, hairstyles, claymation and 16-bit makeovers) with shareable presets; room redesigns using products from the web or Facebook Marketplace; multi-image blending; a markup tool to circle, sketch or annotate on a creation with conversation context kept for iterative edits. — [Meta Newsroom, 2026-07-07, updated 2026-07-10](https://about.fb.com/news/2026/07/introducing-muse-image-meta-ai/)
- Other surfaces: more than 30 new AI effects in Instagram Stories (US); image generation in WhatsApp chats with Meta AI in limited countries; Facebook and Messenger "coming soon"; advertisers get access through Advantage+ creative "in the coming weeks". — [Meta Newsroom, 2026-07-07](https://about.fb.com/news/2026/07/introducing-muse-image-meta-ai/); [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/)
- Pulled feature: launch let users @-mention public Instagram accounts as references; the 2026-07-10 update says "We've heard the feedback that this feature missed the mark, so it's no longer available." Some presets still draw on connected Meta accounts for personal context. — [Meta Newsroom, updated 2026-07-10](https://about.fb.com/news/2026/07/introducing-muse-image-meta-ai/)
- Pricing: free for everyday creation, with more creation included in Meta's subscription plans. — [Meta Newsroom, 2026-07-07](https://about.fb.com/news/2026/07/introducing-muse-image-meta-ai/)

**Video and Vibes**
- Muse Video was "coming soon to creators and Meta AI" at the July preview. — [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/)
- Vibes is a feed in the Meta AI app and on meta.ai for creating, remixing and sharing short AI videos, with cross-posting to Instagram and Facebook Stories and Reels; it launched 2025-09-25. — [TechCrunch, 2025-09-25](https://techcrunch.com/2025/09/25/meta-launches-vibes-a-short-form-video-feed-of-ai-slop); [Meta Newsroom, 2025-09](https://about.fb.com/news/2025/09/introducing-vibes-ai-videos/)
- Meta's help center describes the creation flow as generating an image and then choosing Animate, with an optional animation prompt (snippet only; page undated). — [Meta Help Center](https://www.meta.com/help/artificial-intelligence/1337455336906126/)

### Inferences
- If the user's "Muse app" means the Meta AI app with Vibes, then Wonder plays no confirmed role there; the Muse-family models at work are Muse Spark (assistant) and Muse Image (images). If it means the actual Muse agent app, Wonder is the announced upgrade for paying subscribers, with rollout unconfirmed.
- The Animate flow implies images (now Muse Image) are the first stage of video creation in Vibes, but which model performs the animation step in late 2026 is not stated in any source I read.

### Gaps
- No source confirms that Wonder is live in the Muse app as of 2026-12-10, or which subscription tier gets it.
- No source read states how the Muse app and the Meta AI app relate (coexisting, merging, or replaced).
- No confirmation of which model powers Vibes video generation or remixing in late 2026, and no confirmed Muse Video general release. Third-party explainers, one dated 2026-11-25 (snippet only), say Meta had not announced a launch.
- Nothing found on stickers, avatars, a named "Imagine me" feature, or the Edits app in connection with Muse models. One aggregator mentions a 2026-09-24 item on real-time video generation with Muse that I could not verify.

## 5. How Spark and Wonder (and the media models) work together in the app

### Takeaway
Meta describes Muse Image as integrating with Muse Spark so the two "share tools and plan jointly", with Spark handling layout planning, real-time web lookup and reference blending. For Wonder there is no documented link to media generation; its stated app roles are agentic task execution, memory, and artifact generation, replacing Spark for subscribers.

### Cited Findings
- Muse Image "integrates with Muse Spark, allowing the two models to share tools and plan jointly"; combined with Muse Spark it can produce animated GIFs, websites with embedded images, and interactive visual games. No interface or handoff detail is given. — [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/)
- Consumer framing: Muse Spark makes Meta AI "a smarter assistant", and Muse Image pairs with it to plan layouts, look up real-time web context and blend references. — [Meta Newsroom, 2026-07-07](https://about.fb.com/news/2026/07/introducing-muse-image-meta-ai/)
- AI at Meta's launch post on X says Muse Image "brings agentic tool use capabilities to image generation and integrates with Muse Spark". — [AI at Meta on X, 2026-07-07](https://twitter.com/AIatMeta/status/2074577662840832382)
- Muse Spark itself is described by Meta as a natively multimodal reasoning model with tool use, visual chain of thought and multi-agent orchestration; at its April 2026 launch it accepted voice, text and image input and produced text only. — [Meta Newsroom, 2026-04-08](https://about.fb.com/news/2026/04/introducing-muse-spark-meta-superintelligence-labs-first-model-built-to-prioritize-people/)
- Wonder's stated relation to Spark is succession on a scaling ladder, and its stated product role is powering Muse experiences for subscribers plus artifact generation. — [Meta research blog, 2026-10-12](https://research.meta.ai/blog/muse-wonder)
- Wonder accepts image, video and audio input but outputs only text. — [Muse Wonder Model Card](https://research.meta.ai/static/muse-wonder-model-card)

### Inferences
- The documented pattern is a reasoning model (Spark) paired with a generation model (Muse Image) that itself reasons and calls tools. It would be natural for Wonder to take Spark's place in that pairing where Wonder is deployed, but no source states this.
- A launch demo of Wonder building a game "from customizable image inputs" shows Wonder consuming images, not generating them.

### Gaps
- No source describes prompt rewriting, routing logic, or whether Spark calls Muse Image as a tool versus the two running as one system.
- No source describes Wonder calling Muse Image or Muse Video.

## 6. Safety and provenance measures for generated media

### Takeaway
The one confirmed provenance measure for Muse-generated media is Content Seal, an invisible watermark on images made in the Meta AI app and on meta.ai, with a detection tool previewed and extension to video planned. Wonder's safety disclosures concern catastrophic-risk domains (cyber, chemical and biological, loss of control), not media.

### Cited Findings
- Content Seal: an invisible watermark in Muse Image outputs that Meta says persists through cropping, compression, resizing and screenshots; applies to images made in the Meta AI app and on meta.ai; a detection tool is previewed at meta.ai/identification; Meta plans to extend Content Seal to video. — [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/)
- Likeness-adjacent rollback: the ability to @-mention public Instagram accounts as image references was withdrawn three days after launch following feedback. — [Meta Newsroom, updated 2026-07-10](https://about.fb.com/news/2026/07/introducing-muse-image-meta-ai/)
- The developer blog for the Muse Image API does not mention watermarking, Content Seal, C2PA or safety filters. — [Meta developer blog, 2026-08-25](https://dev.meta.ai/resources/blog/build-with-muse-Image)
- Wonder risk assessment (read directly): results are from Wonder Full; without mitigations Meta does "not rule out the model reaching" the high-risk threshold in the Chemical & Biological domain, so it applies "safety post-training and system-level classifiers"; unmitigated Cybersecurity and Loss of Control are rated "moderate or lower"; with mitigations all domains are "moderate or lower". — [Muse Wonder Model Card](https://research.meta.ai/static/muse-wonder-model-card)
- Wonder Full safety numbers (read directly): CyberGym 88.4%, ExploitBench 58.9%, ExploitGym 20 intended flags (corrected 2026-10-23 from 21 intended and 92 total); cyber attack success rates of 0.8% (CyberBench single and multi turn), 1.1% and 2.3% (PolyGuard cyber subset), 9.0% and 8.0% (RedCode); BioTIER refusal 98.7% English, 98.7% multilingual, 98.2% adversarial; internal chemistry refusal 100.0%, 100.0%, 99.8%; MASK 87.3%; Agentic Misalignment 0%. — [Muse Wonder Model Card](https://research.meta.ai/static/muse-wonder-model-card)
- CNBC: Meta says Wonder "offers our strongest safeguards to date" against cyber misuse, but only the paid version includes these protections for now. CNBC also reports user complaints that the Muse agent accessed personal messages without authorization, which Meta disputes. — [CNBC, 2026-10-12](https://www.cnbc.com/2026/10/12/meta-muse-wonder-ai-model-agent.html)
- Muse app privacy claims: no visibility into passwords or payment methods; conversations and VM data not shared with Meta's ad systems; opt-out from AI training; "Muse Confidential VM" with user-held encryption keys promised for later in 2026. — [Meta Newsroom, 2026-09-08](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)

### Inferences
- Content Seal is stated for first-party app outputs only; whether API-generated Muse Image outputs carry it is not addressed in the developer blog.

### Gaps
- No Muse-era source I read mentions C2PA / Content Credentials, visible "AI info" labels, or likeness and public-figure policies for Muse Image or Muse Video. I did not check Meta's standing AI-labeling policies, so their application to Muse outputs is unverified here.
- Whether Content Seal has actually shipped for video is unknown.
- Wonder's full safety report was still listed as "available soon" in third-party coverage updated 2026-11-25.

## 7. Full Muse family lineup through December 2026, and partner models used for media generation

### Takeaway
Named Muse models found: Muse Spark (April 2026, at 1.3 by fall), Muse Image and Muse Video (July 2026), Muse Glimmer (August 2026, open weights), Muse Wonder, Wonder Full and Muse Spark Open (October 2026), Muse Ember (November 2026), and Muse Voice Transcribe (named only). Before MSL's own media models, Meta leaned on partners: a Midjourney licensing deal (August 2025) and Midjourney plus Black Forest Labs for the early version of Vibes (September 2025).

### Cited Findings
**Models**
- Muse Spark: introduced 2026-04-08 as MSL's first model; natively multimodal reasoning model (voice, text, image in; text out); available in the Meta AI app and meta.ai, with API in private preview at launch. — [Meta Newsroom, 2026-04-08](https://about.fb.com/news/2026/04/introducing-muse-spark-meta-superintelligence-labs-first-model-built-to-prioritize-people/); [Axios, 2026-04-08](https://www.axios.com/2026/04/08/meta-muse-alexandr-wang)
- Muse Spark 1.3: Meta's flagship before Wonder (AA Intelligence Index 48); The Batch says Meta released proprietary Muse Spark models in spring 2026, "cutting prices with each version". — [The Batch, 2026-10-23](https://www.deeplearning.ai/the-batch/meta-releases-wonder-opens-spark/)
- Muse Image: launched 2026-07-07; image generation and editing; API (`muse-image-1.0`, $0.01/image) from 2026-08-25. — [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/); [Meta developer blog, 2026-08-25](https://dev.meta.ai/resources/blog/build-with-muse-Image)
- Muse Video: previewed 2026-07-07; video generation with native audio; no confirmed release. — [AI at Meta blog, 2026-07-07](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/)
- Muse Glimmer: open-weights 30B-parameter model released 2026-08-10 under the Apache License, marketed as able to run on a personal computer. — [Wikipedia, "Meta Superintelligence Labs", accessed 2026-12-10](https://en.wikipedia.org/wiki/Meta_Superintelligence_Labs); Meta's page describes it as tuned for tool use, long tasks and failure recovery on a single GPU (snippet only) — [Meta developer site](https://developer.meta.com/ai/models/muse-glimmer/)
- Muse Wonder and Muse Wonder Full: released 2026-10-12; proprietary frontier agent models. — [Muse Wonder Model Card](https://research.meta.ai/static/muse-wonder-model-card)
- Muse Spark Open: open-weights model covered alongside Wonder in October 2026; mixture-of-experts transformer with 816 billion total parameters, 42 billion active per token, 256 experts; AA Intelligence Index 39; released under the Muse Model license (commercial use for companies up to $20 million revenue, with a "Built with Muse Spark Open" display requirement); needs about 1 TB of memory at 4-bit precision. — [The Batch, 2026-10-23](https://www.deeplearning.ai/the-batch/meta-releases-wonder-opens-spark/)
- Muse Ember: smaller, efficient multimodal model, debuted 2026-11-09, in Muse Code and the Meta Model API as `muse-ember-1.0`, weights private (snippet only; the article page did not load) — [The New Stack, November 2026](https://thenewstack.io/meta-muse-ember-launch/). Gateway listing: $0.10 per million input tokens, $0.50 per million output tokens, 1,048,576-token context, text and image input, tool calling. — [Vercel AI Gateway, accessed 2026-12-10](https://vercel.com/ai-gateway/models/muse-ember.md)
- Conflict on Ember's output limit: The New Stack (snippet) says up to 512K output tokens; Vercel lists a 1,048,576-token maximum output. — [The New Stack](https://thenewstack.io/meta-muse-ember-launch/); [Vercel AI Gateway](https://vercel.com/ai-gateway/models/muse-ember.md)
- Muse Voice Transcribe: appears by name in the model list on Meta's Wonder launch page, alongside Muse Spark, Muse Ember, Muse Image, Muse Video, Muse Spark Open and Muse Glimmer. — [Meta research blog, 2026-10-12](https://research.meta.ai/blog/muse-wonder)

**Muse-branded products that are not models**
- Muse (personal agent app), launched 2026-09-08. — [Meta Newsroom, 2026-09-08](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)
- Muse Code: Meta's software-engineering agent for developers, the only route to Wonder Full. — [CNBC, 2026-10-12](https://www.cnbc.com/2026/10/12/meta-muse-wonder-ai-model-agent.html)
- Muse Charm: a device Zuckerberg revealed at Meta Connect on 2026-09-23 (photo caption only). — [CNBC, 2026-10-12](https://www.cnbc.com/2026/10/12/meta-muse-wonder-ai-model-agent.html)

**Partner and licensed media models**
- 2025-08-22: Meta announced a partnership to license Midjourney's image and video technology for future models and products; terms undisclosed; described as a licensing deal, not an acquisition. — [TechCrunch, 2025-08-22](https://techcrunch.com/2025/08/22/meta-partners-with-midjourney-on-ai-image-and-video-models); [Bloomberg, 2025-08-22](https://www.bloomberg.com/news/articles/2025-08-22/meta-to-license-ai-lab-midjourney-s-tech-in-new-partnership)
- 2025-09-25: Meta partnered with Midjourney and Black Forest Labs for the early version of Vibes while continuing to develop in-house models. — [TechCrunch, 2025-09-25](https://techcrunch.com/2025/09/25/meta-launches-vibes-a-short-form-video-feed-of-ai-slop)
- Muse Image and Muse Video are described by Meta as the "first media generation models developed by Meta Superintelligence Labs". — [AI at Meta on X, 2026-07-07](https://twitter.com/AIatMeta/status/2074577662840832382)

### Inferences
- Rough tiering of the text models by late 2026: Ember (cheap, small) < Spark (mainstream, 1.3) < Wonder < Wonder Full, with Glimmer and Spark Open as open-weights offerings.
- Muse Image appears to be the in-house successor to the partner-assisted image stack of 2025, but no source read says partner models were removed from Vibes or other surfaces.

### Gaps
- Release dates for Muse Spark 1.1, 1.2 and 1.3 and the exact release date of Muse Spark Open were not found. Wikipedia's lead gives July 2026 for Muse Spark, conflicting with the well-sourced 2026-04-08 date.
- No details found for Muse Voice Transcribe (date, capabilities) beyond its name; the launch date of Muse Code was not found.
- The Batch mentions a "Muse Agent" for Facebook, Instagram and WhatsApp launched about a month before Wonder; this likely refers to the Muse agent of 2026-09-08, but the naming was not reconciled.
- I found no source on a Black Forest Labs contract's terms, on whether Midjourney technology is inside Muse Image or Muse Video, or on the current status of older Meta media models (Emu, Movie Gen, Imagine) relative to the Muse models.
- No Muse-branded world model or 3D generation model was found.
