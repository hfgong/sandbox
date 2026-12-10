# Published model recipes of leading Chinese AI labs (as of 2026-12-10) and what they imply for Meta's closed Muse models

Labels: **[L]** published by the lab (primary page read this session); **[L/2nd]** lab claim seen only through a secondary summary or search snippet; **[3P]** third-party measured; **[S]** speculation. "Recalled" = 2025 paper cited from memory, not re-fetched this session. All "What this suggests about Muse" bullets are inference, not sourced fact.

## 1. Architecture: sizes, MoE configuration, attention variants, context, tokenizers, reasoning controls

### Takeaway
By late 2026 every leading Chinese lab ships a 1M-context sparse MoE with 0.4–2.8T total and 22–104B active parameters, and nearly all have replaced full attention with a local/compressed mechanism plus a minority of global layers. Spark Open's design (latent MoE, 3:1 local:global with position-free global layers, 42B active) sits squarely inside this cluster; its nearest published relatives are Kimi K3 and Xiaomi MiMo-V2.6-Pro.

### Cited Findings

Model roster (verified names and dates):

| Lab / model (date) | Total / active | MoE | Attention and other | Label |
|---|---|---|---|---|
| DeepSeek-V4-Pro / Flash (paper 2026-06-19) | 1.6T / 49B; 284B / 13B | 384 (Flash 256) routed + 1 shared, 6 active; hash routing in first 3 MoE layers | 61 / 43 layers, hidden 7168 / 4096; Compressed Sparse Attention (4x compression, top-k 1024/512) interleaved with Heavily Compressed Attention (128x); 128-token sliding-window branch; 128 / 64 query heads; mHC residual (4 streams); 128K vocab; 1M context | [L] |
| Moonshot Kimi K3 (2026-07-16; weights 07-27) | 2.8T / 104B | 896 routed, 16 active, 2 shared; routed experts run in a 3,584-dim latent space ("Stable LatentMoE") | 93 layers, hidden 7168; 69 Kimi Delta Attention (linear/recurrent) layers + 24 Gated MLA layers with no positional encoding (3:1); attention residuals; 163,840 vocab; MoonViT-V2 401M vision encoder; 1M context | [L] config via tracker |
| Alibaba Qwen4-Max (2026-11-16, API only) | 2.4T / 71B | "ultra-sparse" MoE; expert count not stated | Gated DeltaNet + Qwen Sparse Attention (compressed indexer); 4-branch gated residual; N-gram embedding tables; 1M context | [L/2nd] |
| Qwen3.8-Flash-Next (2026-08-26) / Qwen4-35B-A3B (2026-12-04) | 125B (+51B N-gram embeddings) / 6B; 35B / 3B | — | Same Qwen4 architecture; open weights | [L] |
| Xiaomi MiMo-V2.6-Pro-RL (2026-09-21) | 1.02T / 42B | 384 routed, top-8, no shared expert | 70 layers: 60 sliding-window (128 tokens) + 10 global, GQA; 152,576 vocab; separate image/video/audio encoders; 1M context | [3P] reading config |
| Z.ai GLM-5 … 5.3 (2026-02 … 2026-08-14) | 744B / 40B; 5.3-Flash 320B / 18B | 256 experts | 80 layers; MLA + DeepSeek Sparse Attention (top-k 2048); 5.2 adds IndexShare (one indexer per 4 sparse layers, 2.9x fewer FLOPs at 1M); 5.3-Flash adds sparse+linear hybrid and mHC | [L] |
| Tencent Hy4-preview (2026-08-28) | 770B / 49B | 256 routed + 1 shared | 78 layers, hidden 6144, 64 heads; gated sparse attention with IndexCache; 4-stream identity hyper-connections; MTP layer; 1M context | [L/2nd] |
| MiniMax M3 (2026-06) | 428B / 22–23B | 128 experts (one source says 256) | 60 layers; block-sparse attention on a GQA backbone, 28.4x less attention compute at 1M | [L/2nd] |
| StepFun Step 5 Preview (API 2026-09-20; weights 10-14) | 600B / 27B | 352 routed, 8 active, 1 shared | 92 layers; 3 MTP heads; 1M context | [3P] |
| ByteDance Seed 2.1 Pro (2026-06-23) | not disclosed | — | closed; 256K context per a third-party price list | [L] / [3P] |
| Baidu ERNIE 5.1 (2026-05) | not disclosed | — | closed; derived from ERNIE 5.0's "elastic" super-network | [L/2nd] |

- DeepSeek-V4 figures above, plus: RMSNorm on queries and compressed KV entries, partial RoPE on the last 64 dimensions, attention-sink logits; KV cache at 1M is 10% (Pro) and 7% (Flash) of DeepSeek-V3.2's (2026-06-19) [L] — [DeepSeek-V4 paper](https://huggingface.co/papers/2606.19348)
- Kimi K3 configuration, and Moonshot's claim of 2.5x scaling efficiency over K2 (K2: 1.04T / 32.6B, 128K context) (2026-07) [L via tracker and summary] — [SemiAnalysis InferenceX K3 page](https://inferencex.semianalysis.com/model/kimi-k3); [Kimi K3 blog](https://www.kimi.com/blog/kimi-k3); [ArXivIQ summary of the K3 report](https://arxiviq.substack.com/p/kimi-k3-open-frontier-intelligence)
- Qwen4 architecture description; the README says training took about one-ninth the compute of Qwen3.7-Plus (2026-08 / 2026-12) [L] — [Qwen4 README](https://raw.githubusercontent.com/QwenLM/Qwen4/main/README.md). Qwen4-Max 2.4T / 71B is from a search snippet of press coverage; the pages returned 403 [L/2nd] — [The New Stack](https://thenewstack.io/qwen4-max-alibaba-open-weights/). A 17 October survey attributes 2.4T (about 95B active) to Qwen3.8-Max of 3 August 2026, so the two Max generations may be conflated in secondary coverage — [i-SCOOP](https://www.i-scoop.eu/chinese-ai-labs/)
- MiMo-V2.6-Pro architecture as read from Xiaomi's config (2026-09-21) [3P] — [Raschka architecture gallery](https://sebastianraschka.com/llm-architecture-gallery/models/xiaomi-mimo-v2-6-pro-rl-1-02t/)
- GLM-5 family specifications (2026-02 to 2026-08) [L] — [GLM-5 README](https://raw.githubusercontent.com/zai-org/GLM-5/main/README.md); [GLM-5 paper](https://arxiv.org/html/2602.15763v2)
- Hy4-preview, Step 5 Preview, MiniMax M3 details (2026) [L/2nd, 3P; search snippets only] — [Raschka gallery, Hy4](https://sebastianraschka.com/llm-architecture-gallery/models/tencent-hy4-preview-770b-a49b/); [Raschka gallery, Step 5](https://sebastianraschka.com/llm-architecture-gallery/models/step-5-preview-600b/); [SemiAnalysis M3 page](https://inferencex.semianalysis.com/model/minimax-m3); [NVIDIA M3 docs](https://docs.nvidia.com/nemo/automodel/model-coverage/vision-language-models/MiniMaxAI/MiniMax-M3)
- Roster dates and sizes cross-checked against a 17 October 2026 survey (also lists DeepSeek V4.1-Flash, 552B, 10 Sep 2026) [3P] — [i-SCOOP Chinese AI labs](https://www.i-scoop.eu/chinese-ai-labs/)
- Reasoning controls: DeepSeek-V4 has Non-think / High / Max modes; K3 has `reasoning_effort` low / high / max with reasoning always on; GLM-5.3 has low / high / max and a `clear_thinking` flag; all default to max [L] — [DeepSeek-V4 paper](https://huggingface.co/papers/2606.19348); [SemiAnalysis K3 page](https://inferencex.semianalysis.com/model/kimi-k3); [GLM-5 README](https://raw.githubusercontent.com/zai-org/GLM-5/main/README.md)
- 2025 baselines (recalled): DeepSeek-V3 671B / 37B with 256 routed + 1 shared experts and MLA; MiniMax-M1 456B / 45.9B with one softmax block per seven linear "lightning" blocks; Qwen3 introduced a token "thinking budget"; Seed-OSS-36B exposed a thinking budget — [DeepSeek-V3](https://arxiv.org/abs/2412.19437); [MiniMax-M1](https://arxiv.org/abs/2506.13585); [Qwen3](https://arxiv.org/abs/2505.09388); [Seed-OSS](https://huggingface.co/ByteDance-Seed/Seed-OSS-36B-Instruct)

### Inferences (What this suggests about Muse)
- **Closed Spark/Wonder very likely keep Spark Open's skeleton (latent MoE, majority-local / minority-global attention).** Confidence: medium-high. K3 independently arrived at the same two choices: experts in a half-width latent space (3,584 of 7,168, against Spark Open's 4,096 of 8,192) and a 3:1 ratio of position-aware local layers to position-free global layers. MiMo uses the same sliding-window/global split at 6:1.
- **Spark Open's 2,048-token window is an outlier (DeepSeek-V4 and MiMo use 128).** A falsifiable guess: closed Wonder has no compressed-KV indexer and relies on wide windows plus global layers, which costs more KV memory per token than the Chinese designs. Confidence: low-medium.
- **A roughly 3T Wonder is architecturally unremarkable for 2026** (K3 2.8T, Qwen4-Max 2.4T, both under 105B active). Guess: Wonder's active parameters are 60–110B. Confidence: medium for the total, low for the active count.
- **Numeric reasoning strength is unusual.** Every Chinese lab publishes three discrete effort levels. Guess: Muse's numeric control maps internally to a handful of trained effort buckets. Confidence: low-medium.

### Gaps
- Qwen4-Max expert count, layer ratio and tokenizer are not in the README; the Qwen4 technical report was not located.
- Seed 2.x, ERNIE 5.1 architecture: not disclosed by the labs.
- MiniMax M3 expert count conflicts between sources (128 vs 256); context listed as 512K in NVIDIA docs and 1M elsewhere.

## 2. Pre-training and data

### Takeaway
Published token budgets cluster at 27–33T, with staged context extension to 1M and agent data introduced in a mid-training stage. Muon-family optimizers are now standard. No Chinese lab publishes use of another lab's model outputs.

### Cited Findings
- DeepSeek-V4: 32T (Flash) and 33T (Pro) tokens; math, code, web, long documents, multilingual; agentic data added in mid-training; context extended 4K → 16K → 64K → 1M; sparse attention switched on at 64K after a dense warm-up; Muon for most parameters, AdamW for embeddings and norms (2026-06) [L] — [DeepSeek-V4 paper](https://huggingface.co/papers/2606.19348)
- GLM-5: 28.5T tokens total; mid-training at 32K (1T tokens), 128K (500B), 200K (50B); about 10M issue–PR pairs (about 160B tokens); synthetic MRCR-like long-context data; GLM-5.3-Flash uses a 30T multimodal corpus (2026-02 / 2026-08) [L] — [GLM-5 paper](https://arxiv.org/html/2602.15763v2); [GLM-5 README](https://raw.githubusercontent.com/zai-org/GLM-5/main/README.md)
- MiMo-V2.6: 27T text tokens plus 3T omni-modal tokens; mid-training extends context to 1M (2026-09) [L/2nd] — [The Batch](https://www.deeplearning.ai/the-batch/an-unexpected-open-weights-leader)
- Kimi K3: Per-Head Muon; quantile-based expert balancing without auxiliary loss; vision encoder trained from scratch with next-token prediction; pre-training token count not stated in the sources read (2026-07) [L/2nd] — [ArXivIQ summary](https://arxiviq.substack.com/p/kimi-k3-open-frontier-intelligence)
- Baidu says ERNIE 5.1 needed about 6% of comparable pre-training compute because it is extracted from ERNIE 5.0's once-for-all network, which samples depth, expert count and active experts per training instance (2026-05; unverified, weights closed) [L/2nd] — [The Decoder](https://the-decoder.com/baidus-ernie-5-1-cuts-94-percent-of-pre-training-costs-while-competing-with-top-models/); [ERNIE 5.0 report](https://arxiv.org/abs/2602.04705)
- Kimi K2 (2025, recalled): 15.5T tokens; tool-use data from 3,000+ real MCP tools and 20,000+ synthetic tools, with generated agents, tasks and rubrics and an LLM judge filtering trajectories — [Kimi K2 paper](https://arxiv.org/abs/2507.20534)

### Inferences (What this suggests about Muse)
- **Meta's "rebuilt pre-training stack" probably includes a Muon-family optimizer and auxiliary-loss-free expert balancing.** Confidence: medium. DeepSeek, Moonshot and Alibaba all publish these as the enablers of very sparse trillion-parameter MoE.
- **Wonder's pre-training budget is probably 30–40T tokens with agent data introduced at mid-training**, mirroring Glimmer's two-phase mid-training. Confidence: medium.
- **The leak that Muse training used Gemma, gpt-oss and Qwen outputs is neither supported nor contradicted by Chinese practice.** If true, the outputs were almost certainly generated text or trajectories, not logits: Meta's top-256-logit co-distillation needs a shared tokenizer, which those models lack. Confidence: low-medium.

### Gaps
- No lab states a knowledge cutoff or a data-filtering recipe in the sources read.
- Kimi K3 and Qwen4 pre-training token counts and mixtures were not found.

## 3. RL and post-training

### Takeaway
A single recipe has converged across DeepSeek, Moonshot and Xiaomi in 2026: short SFT, then RL specialists per domain (and per effort level), then multi-teacher on-policy distillation into one model. Length is controlled by effort-specific penalties, and rewards have moved from pass/fail tests to rubric-driven generative graders.

### Cited Findings
- DeepSeek-V4: specialists (math, coding, agent, instruction following) each get SFT then GRPO; on-policy distillation "entirely replaced" the mixed RL stage; hard-to-verify tasks use rubric-guided data and a generative reward model where the actor itself is the grader; effort modes differ by RL length penalty and context (8K / 128K / 384K); agents run up to 500 steps and 512K context (2026-06) [L] — [DeepSeek-V4 paper](https://huggingface.co/papers/2606.19348)
- DeepSeek sandbox platform DSec runs "hundreds of thousands of concurrent sandbox instances" across function-call, container, Firecracker microVM and QEMU substrates [L] — [DeepSeek-V4 paper](https://huggingface.co/papers/2606.19348)
- Kimi K3: SFT → domain (general, agentic, coding) × effort (low, high, max) RL policies → multi-teacher on-policy distillation; RL environments are modular combinations of tools, prompts, context management, skills and sub-agents; budget-controlled agentic RL; trained with preserved thinking history; Moonshot notes "excessive proactiveness" as a side effect of long-horizon training (2026-07) [L/2nd] — [ArXivIQ summary](https://arxiviq.substack.com/p/kimi-k3-open-frontier-intelligence); [Kimi K3 blog](https://www.kimi.com/blog/kimi-k3)
- MiMo-V2.6: one mixed RL run (coding 68%, visual artifacts 13%, tool use 12%, cybersecurity 4%, context following 3%); GRPO, 1,568 prompts × 16 rollouts per step, 30 steps in about 123 hours; cost $2.6M (Pro); reward = test result × agent-written checklist scores, or a grader ranking all 16 attempts; training across harness variants raised held-out-harness DeepSWE pass@1 from about 50% to 66%; without groupwise grading, turn counts and lengths grew to the limits (2026-09) [L/2nd] — [The Batch](https://www.deeplearning.ai/the-batch/an-unexpected-open-weights-leader); [Raschka notes](https://sebastianraschka.com/blog/2026/mimo-v2-6-pro-architecture-training-notes.html)
- GLM-5: reasoning RL (GRPO, group size 32, no KL term), asynchronous agentic RL with 1k+ concurrent rollouts and importance-sampling masking, general RL with rule, outcome and generative rewards; 10k+ verifiable SWE environments in 9 languages, thousands of terminal environments, a 2M-page web graph for search tasks; interleaved, preserved and turn-level thinking trained at SFT (2026-02) [L] — [GLM-5 paper](https://arxiv.org/html/2602.15763v2)
- Z.ai on GLM-5.3: "Scaling post-training is all we did" on the same base as 5.2 (2026-08) [L/2nd] — [NYU Shanghai RITS note](https://rits.shanghai.nyu.edu/ai/glm-5-3-post-training-scales-cyber/)
- Seed 2.1: RL for GUI and non-GUI action selection cut average steps per task by 16%; recipe otherwise undisclosed (2026-06-23) [L] — [ByteDance Seed blog](https://seed.bytedance.com/en/blog/seed2-1-officially-released-advancing-ai-productivity)
- 2025 baselines (recalled): DeepSeek-R1 used cold-start SFT then GRPO, with R1-Zero showing pure RL from no SFT; MiniMax-M1 introduced CISPO (clipping importance weights) and trained RL for three weeks on 512 H800s; K2 combined verifiable rewards with a self-critique rubric reward and token-budget control — [DeepSeek-R1](https://arxiv.org/abs/2501.12948); [MiniMax-M1](https://arxiv.org/abs/2506.13585); [Kimi K2](https://arxiv.org/abs/2507.20534)

### Inferences (What this suggests about Muse)
- **Closed Spark/Wonder were most likely post-trained as several RL specialists (domain × thinking level) merged by on-policy distillation**, extending Glimmer's published "on-policy distillation + multi-objective RL". Confidence: medium-high. Three independent labs publish this exact shape.
- **"Thought compression" is most likely an explicit per-effort length penalty in the RL reward, not a separate summarization model.** Confidence: medium-high. DeepSeek ties each mode to a different penalty; Glimmer already uses per-subgroup length penalties.
- **Meta's "earlier model generating and grading new environments" likely means rubric/checklist graders written by an agent plus an exploit-searching agent**, as at Xiaomi and DeepSeek. Guess: tens of thousands of verifiable environments. Confidence: medium.
- **"Harness co-training" plausibly means RL across randomized harness configurations including compaction and sub-agent roles**, as K3 and MiMo describe. Confidence: medium.

### Gaps
- No Chinese lab's safety post-training recipe was found in the sources read.
- K3's RL algorithm, environment count and reward design were not in the summaries; the primary PDF ([k3_tech_report.pdf](https://github.com/MoonshotAI/Kimi-K3/blob/main/k3_tech_report.pdf)) was not opened.
- No M3-specific RL detail; whether CISPO survives in 2026 MiniMax training is unknown.

## 4. Distillation and model ladders

### Takeaway
On-policy logit distillation is now the standard consolidation step, and the documented direction is many specialists into one model of the same size, rather than large into small. How labs route free and paid users between models is not published.

### Cited Findings
- DeepSeek-V4: more than ten teachers, reverse KL on student-sampled trajectories, full-vocabulary logits (reconstructed from cached last-layer hidden states) chosen over token-level estimates for stabler gradients (2026-06) [L] — [DeepSeek-V4 paper](https://huggingface.co/papers/2606.19348)
- Kimi K3: multi-teacher on-policy distillation with a clipped teacher–student log-ratio as per-token reward [L/2nd] — [ArXivIQ summary](https://arxiviq.substack.com/p/kimi-k3-open-frontier-intelligence)
- MiMo-V2.6: separate teachers for game development, scientific research and embodied intelligence distilled on-policy into Pro after RL [L/2nd] — [The Batch](https://www.deeplearning.ai/the-batch/an-unexpected-open-weights-leader)
- GLM-5: on-policy cross-stage distillation, with earlier-stage checkpoints as teachers to recover skills lost in later stages [L] — [GLM-5 paper](https://arxiv.org/html/2602.15763v2)
- Ladders: DeepSeek Pro / Flash and GLM-5.3 / 5.3-Flash are separately pre-trained bases; Baidu extracts sub-models from one super-network; Xiaomi sells an "UltraSpeed" tier of the same model at up to 20x speed for 10x price [L, L/2nd] — [GLM-5 README](https://raw.githubusercontent.com/zai-org/GLM-5/main/README.md); [The Decoder](https://the-decoder.com/baidus-ernie-5-1-cuts-94-percent-of-pre-training-costs-while-competing-with-top-models/); [The Batch](https://www.deeplearning.ai/the-batch/an-unexpected-open-weights-leader)
- Qwen3 (2025, recalled): "strong-to-weak" distillation for small models, off-policy then on-policy with logit alignment — [Qwen3 report](https://arxiv.org/abs/2505.09388)

### Inferences (What this suggests about Muse)
- **Wonder-as-teacher probably operates through logits at pre-training (as in Glimmer's co-distillation) and again on-policy at post-training.** Meta's top-256 truncation is a cost choice that DeepSeek explicitly rejected in favor of full-vocabulary logits. Confidence: medium.
- **Meta's ladder is unlike the Chinese pattern**: Chinese Flash models are independently pre-trained, not distilled from the flagship at pre-training. Guess: Meta's small models track Wonder's behavior more closely than Chinese Flash models track their Pro siblings. Confidence: low-medium.

### Gaps
- No published description of free-tier versus paid-tier routing from any Chinese lab was found.

## 5. Inference and serving

### Takeaway
Published serving stacks combine 4-bit quantization-aware training of expert weights, speculative decoding with a small drafter, disaggregated prefill/decode and aggressive prefix caching. Measured first-party speeds are 38–68 tokens/s, well below Spark 1.3 and Wonder.

### Cited Findings
- DeepSeek-V4: FP4 quantization-aware training for expert weights and the indexer path; rollouts use native FP4; mixed BF16/FP8 KV cache; on-disk KV cache with three strategies for sliding-window state; fused MoE kernel gives 1.50–1.96x speedup; validated on NVIDIA GPUs and Huawei Ascend; special "Quick Instruction" tokens run auxiliary tasks on the existing KV cache (2026-06) [L] — [DeepSeek-V4 paper](https://huggingface.co/papers/2606.19348)
- Kimi K3: MXFP4 weights / MXFP8 activations trained in from SFT onward; an EAGLE-3-style draft model trained to maximize acceptance rate; disaggregated serving; recommended deployment on 64+ accelerators; cache-hit input $0.30 against $3.00 per million tokens; cache hit rate above 90% in coding workloads (2026-07) [L, L/2nd] — [Kimi K3 blog](https://www.kimi.com/blog/kimi-k3); [ArXivIQ summary](https://arxiviq.substack.com/p/kimi-k3-open-frontier-intelligence)
- GLM-5: INT4 quantization-aware training at SFT; multi-token-prediction head for speculative decoding with accept length 2.76 (improved up to 20% in 5.2); prefill–decode disaggregation; adapted to seven domestic chip platforms including Huawei Ascend and Cambricon (2026-02) [L] — [GLM-5 paper](https://arxiv.org/html/2602.15763v2)
- MiMo-V2.6-Pro ships a five-layer DFlash speculative decoder; Pro cached input is $0.0036 against $0.435 per million tokens (2026-09) [3P, L/2nd] — [Raschka gallery](https://sebastianraschka.com/llm-architecture-gallery/models/xiaomi-mimo-v2-6-pro-rl-1-02t/); [The Batch](https://www.deeplearning.ai/the-batch/an-unexpected-open-weights-leader)
- Speeds: Kimi K3 about 38–41 tokens/s and DeepSeek V4 Pro about 64–68 tokens/s (Artificial Analysis, search snippet, undated late 2026; column order inferred) [3P] — [Artificial Analysis comparison](https://artificialanalysis.ai/models/comparisons/kimi-k3-vs-deepseek-v4-pro). MiMo-V2.6-Pro 44.4 tokens/s (2026-10) [3P] — [The Batch](https://www.deeplearning.ai/the-batch/an-unexpected-open-weights-leader)

### Inferences (What this suggests about Muse)
- **Spark 1.3's 108–195 tokens/s range probably reflects a DFlash-type drafter whose acceptance rate varies by workload, plus generous hardware allocation.** Confidence: medium. Meta published DFlash for Glimmer and Xiaomi adopted it. A drafter alone does not explain the gap: MiMo-V2.6-Pro has the same 42B active parameters and ships a DFlash drafter, yet its standard tier measures 44 tokens/s, and Xiaomi sells up to 20x that speed at 10x the price. Speed at this scale is partly a capacity and pricing decision.
- **Wonder at about 93 tokens/s is hard to reconcile with 100B+ active parameters** (K3 at 104B active serves at about 40). Guess: Wonder has fewer than 70B active, or is served with 4-bit expert weights plus drafting. Confidence: low-medium.
- **Closed Muse models are probably served with quantization-aware-trained 4-bit expert weights.** Confidence: medium. Three Chinese labs publish this as part of post-training rather than as an afterthought.
- **Meta likely keeps persistent prefix caches for long histories.** Sliding-window layers need only the last window of KV state, so three quarters of Spark Open's layers add almost nothing to a stored 1M-token prefix. Confidence: medium.

### Gaps
- Artificial Analysis speeds for GLM-5.3, Qwen4-Max, Hy4, Step 5, M3 and Seed 2.1 were not retrieved; the comparison page returned 404 on direct fetch.
- ByteDance and Alibaba caching terms: only a third-party list price for Seed 2.1 Pro cache reads ($0.172 against $0.863) was found — [CloudPrice](https://cloudprice.net/models/volcengine/doubao-seed-2-1-pro-260628).

## 6. Multi-agent test-time compute

### Takeaway
Only Alibaba has described a parallel test-time mode, and it deliberately limits the number of parallel trajectories in favor of iterative self-reflection. No Chinese lab publishes an agent count or a voting rule.

### Cited Findings
- Qwen3-Max-Thinking "heavy" mode (January 2026): "Instead of simply increasing parallel trajectories N, which often yields redundant reasoning, we limit N and redirect saved computation to iterative self-reflection", with an experience-accumulating multi-round loop and a code interpreter [L] — [Alibaba Cloud blog](https://www.alibabacloud.com/blog/pushing-qwen3-max-thinking-beyond-its-limits_602834)
- Kimi K3 case study used "20+ concurrent subagents"; sub-agents are a component of its RL environments (2026-07) [L] — [Kimi K3 blog](https://www.kimi.com/blog/kimi-k3)
- Seed 2.1: multiple agents collaborate in execution, evaluation, diagnosis and optimization roles; no deep-think mode described (2026-06) [L] — [ByteDance Seed blog](https://seed.bytedance.com/en/blog/seed2-1-officially-released-advancing-ai-productivity)

### Inferences (What this suggests about Muse)
- **Contemplating probably uses a small number of parallel agents (single digits to low tens) with rounds of cross-reading, not majority voting.** Confidence: low-medium. Alibaba reports that widening N gives redundant reasoning at equal token cost.
- **Meta training the model as both main agent and sub-agent matches K3's published environment design**, which raises the odds that Contemplating's merge step is performed by the same model acting as orchestrator. Confidence: medium.

### Gaps
- No DeepSeek, Z.ai, MiniMax or Tencent parallel-reasoning mode was found. Agent-runtime product design is out of scope here.

## 7. Memory and context management

### Takeaway
Chinese labs treat long histories with trained-in compaction and selective retention of reasoning rather than a dedicated memory module, and they report that retrieval quality still falls beyond roughly 128K tokens even in 1M-context models.

### Cited Findings
- DeepSeek-V4-Pro scores 83.5 on MRCR 1M and 62.0 on CorpusQA 1M; retrieval is stable within 128K and degrades beyond it. Tool-calling conversations keep full reasoning history; ordinary chat discards prior reasoning at each new user turn (2026-06) [L] — [DeepSeek-V4 paper](https://huggingface.co/papers/2606.19348)
- Kimi K3: BrowseComp 91.2 with compaction triggered at 300K tokens, 90.4 with no context management in the full 1M window; context management is part of the RL environments (2026-07) [L] — [Kimi K3 blog](https://www.kimi.com/blog/kimi-k3)
- GLM-5: keeping only the five most recent tool rounds raised BrowseComp from 55.3% to 62.0%; adding discard-all above 32K reached 75.9; synthetic MRCR-like data added at the 200K mid-training stage (2026-02) [L] — [GLM-5 paper](https://arxiv.org/html/2602.15763v2)
- GLM-5.3 defaults to retaining thinking (`clear_thinking` false) and advises clearing it for chat use (2026-08) [L] — [GLM-5 README](https://raw.githubusercontent.com/zai-org/GLM-5/main/README.md)

### Inferences (What this suggests about Muse)
- **Muse probably handles very long multi-topic histories by trained compaction and tool-result clearing rather than by reading the full 1M window.** Confidence: medium. Two labs show compaction matching or beating full-context use.
- **Muse likely discards reasoning between user turns in chat but preserves it within agent runs**, the split DeepSeek and Z.ai both document. Confidence: medium.
- **Meta may run intent and search-trigger classification inside the main model on the cached prefix**, as DeepSeek's Quick Instruction tokens do, instead of a separate router model. Confidence: low.

### Gaps
- No Chinese lab publishes a memory tool trained into the model or a benchmark for multi-topic conversational histories in the sources read.
- UI-TARS successors and Qwen coder/omni lines were not researched in depth within the tool-call budget.
