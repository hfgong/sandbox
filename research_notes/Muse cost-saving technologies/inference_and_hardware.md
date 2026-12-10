# Inference-side and hardware-side cost levers for serving Muse (as of 2026-12-10)

Labels used on every number: **[V]** published by the vendor or model owner; **[I]** independently measured (mostly SemiAnalysis InferenceX/AgentX, which uses its own modelled TCO per GPU-hour, so "per dollar" figures are measured throughput divided by an estimated cost); **[E]** estimate or model output. "AgentX" is the InferenceX agentic benchmark that replays real Claude Code sessions (median request 142,016 input / 444 output tokens; input is about 99% of total tokens) — [InferenceX, 2026-10-19](https://inferencex.semianalysis.com/hardware/vera-rubin-nvl72-vs-gb300-nvl72-agentx-results). That shape is close to Muse's roughly 100:1 read-to-write loop, so AgentX numbers are the most relevant public proxy.

## 1. Quantization (weights, MoE experts, KV cache)

### Takeaway
Moving MoE expert weights from FP8 to 4-bit floating point is the largest single measured model-side lever on Blackwell-class hardware (about 3x per dollar at equal interactivity), with accuracy loss of about 1% or less on large models. Muse Spark Open already ships as NVFP4, so most of this is in Muse's baseline; the remaining headroom is FP8 KV cache and 4-bit activations.

### Cited Findings
| Technique | Measured saving | Quality cost | Maturity / who |
|---|---|---|---|
| NVFP4 weights vs FP8 (GLM-5, 744B MoE, B200, SGLang) | 2.98x performance per dollar from the precision step alone at 80 tok/s/user; $1.06 → $0.29 per million tokens combined with the H200 → B200 step (3.65x). **[I]**, 2026-05-25 | Not measured in that test | Open-source production; NVIDIA publishes the NVFP4 checkpoint — [InferenceX](https://inferencex.semianalysis.com/blog/b200-glm5-nvfp4-vs-h200-fp8-3-6x-perf-per-dollar) |
| NVFP4 accuracy | 95–98% of BF16 accuracy for 7B–14B models; above 99% for large models (Llama-4-Scout, Qwen3-235B). **[V]** Red Hat, Feb 2026. NVIDIA reports 1% or less loss vs FP8 on DeepSeek-R1. **[V]** | Small models lose more | [Red Hat](https://developers.redhat.com/articles/2026/02/04/accelerating-large-language-models-nvfp4-quantization); [NVIDIA](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/) |
| NVFP4 vs BF16 throughput | Up to 3.13x on B200 and 3.93x on DGX Spark (hybrid 27B model); prefill 82.5k → 177k tok/s at batch 8 on Llama-3.1-8B (vLLM 0.28). Research papers, 2026 | — | [arXiv 2609.04098](https://arxiv.org/pdf/2609.04098); [arXiv 2610.08231](https://arxiv.org/pdf/2610.08231) |
| MXFP4 MoE experts on AMD MI355X | Switching experts from FP8 to native MXFP4 was the second-largest step in a more-than-100x throughput gain over one month on DeepSeek V4 Pro. **[I]**, May 2026 | — | [InferenceX, 2026-06-09](https://inferencex.semianalysis.com/blog/deepseekv4-16t-day-0-to-day-43-performance) |
| INT4 quantization-aware training of MoE weights (Kimi K2 Thinking, Nov 2025 — older) | About 2x generation speed; all published benchmarks run at INT4. **[V]** Moonshot | "Lossless" is a vendor claim; no independent full-precision comparison found | [Moonshot](https://www.kimi.com/en/blog/kimi-k2-thinking) |
| FP8 KV cache (vLLM) | Per-token KV memory down to 54% of BF16 in the best case; also speeds prefill and decode for head dimensions 64 and 128. **[V]** vLLM, 2026-04-22 | A 128k needle test fell from 91% to 13% on Hopper until a fix restored 89%; sliding-window layers gain almost nothing (inter-token latency slope about 96% of BF16) | [vLLM blog](https://vllm.ai/blog/2026-04-22-fp8-kvcache) |

- NVIDIA's GLM-5 NVFP4 checkpoint quantizes MoE weights only; "the KV cache stays FP8" — [InferenceX](https://inferencex.semianalysis.com/blog/b200-glm5-nvfp4-vs-h200-fp8-3-6x-perf-per-dollar).
- Meta's MTIA 450/500 are built around MX4 (6x the MX4 FLOPs of BF16 on MTIA 450) and "custom data types" **[V]** — [Meta, 2026-03-11](https://ai.meta.com/blog/meta-mtia-scale-ai-chips-for-billions/).

### Inferences
- For Muse the FP8 → FP4 gain is already banked (Meta recommends NVFP4). Incremental gain is roughly the KV-cache step: at about 250 KB per token, halving KV precision would nearly double sessions per GPU where memory is the limit, but the benefit is confined to the global-attention layers.

### Gaps
- No public accuracy data for NVFP4 Muse Spark Open versus a higher-precision reference. A paper titled ReQAT (arXiv 2606.15682) on 4-bit QAT for reasoning accuracy surfaced in search but was not opened.

## 2. Speculative decoding and multi-token generation

### Takeaway
Drafter-based decoding gives 3–5x at low concurrency and SemiAnalysis attributes a 3–5x cost-per-token reduction to it, but the gain shrinks under load: block-diffusion drafters keep about 2.3–2.9x at concurrency 32, EAGLE-3 can fall to 1.0x or below. It only reduces decode cost, which is a minority of tokens in an agent loop.

### Cited Findings
- DFlash (block-diffusion drafter, ICML 2026): Qwen3-8B, temperature 0, 4.86x speedup with acceptance length 6.49 versus EAGLE-3 at 1.76–2.02x (acceptance 2.96–3.40); at temperature 1 it drops to 4.03x. With thinking on: 4.2–4.6x. **[V]** authors, small models only (4B–30B) — [arXiv 2602.06036](https://arxiv.org/html/2602.06036v1).
- DFlash under batching (SGLang, one B200): Qwen3-8B speedup falls from 5.1x at concurrency 1 to 2.8x at 32; Qwen3-Coder-30B LiveCodeBench 2.6x → 2.3x; on Llama-3.1-8B, DFlash 2.4x → 1.6x while EAGLE-3 with 60 draft tokens goes 1.9x → 0.6x. The authors note large blocks raise verification cost in compute-bound settings **[V]** — [arXiv 2602.06036](https://arxiv.org/html/2602.06036v1).
- Follow-ups claim more: D2SD raises average acceptance length from 5.31 to 7.05 over DFlash **[V]** — [arXiv 2606.04446](https://arxiv.org/html/2606.04446).
- EAGLE-3 in vLLM for agent batches: over 2.5x at batch 1, slower than plain decoding above batch 32 (research, 2026; attribution from a search summary of [arXiv 2608.24004](https://arxiv.org/pdf/2608.24004), not opened). "Speculative Decoding: Performance or Illusion?" reaches the same conclusion for throughput-oriented serving — [arXiv 2601.11580](https://arxiv.org/html/2601.11580v1).
- Counter-example: EAGLE-3 on gpt-oss-120B in vLLM improved peak output throughput 27.2% (2,024 → 2,574 tok/s) at all concurrency levels **[V]** Red Hat, 2026-04-16 — [Red Hat](https://developers.redhat.com/articles/2026/04/16/performance-improvements-speculative-decoding-vllm-gpt-oss).
- Multi-token prediction (MTP) at rack scale: on DeepSeek R1 FP4, GB300 at 150 tok/s/user, MTP cut cost from about $2.35 to $0.11 per million tokens (21x at that high-interactivity point); B200 from $0.251 to $0.057 per million total tokens **[I]**, Feb 2026 — [InferenceX v2](https://inferencex.semianalysis.com/blog/inferencex-v2-nvidia-blackwell-vs-amd-vs-hopper).
- "MTP tends to deliver worse results at higher throughput … compute-bound large batch size decode jobs have an MTP cost that outweighs the benefit" **[I]** — [InferenceX, 2026-06-09](https://inferencex.semianalysis.com/blog/deepseekv4-16t-day-0-to-day-43-performance).
- "Speculative decoding leads to a ~3-5x reduction in cost per token" **[E]** SemiAnalysis — [InferenceX, 2026-08-25](https://inferencex.semianalysis.com/blog/openai-jalapeno-better-than-nvidia).
- OpenAI: draft-model improvements "increased token-generation efficiency by more than 15%" **[V]**, 2026-07-29 — [OpenAI](https://openai.com/index/gpt-5-6-frontier-intelligence-efficiency).
- Drafters now ship with open weights on day 0 (DeepSeek "DSpark", Kimi K3) — [InferenceX, 2026-08-03](https://inferencex.semianalysis.com/blog/kimi-k3-the-manos-the-mythos-the).

### Inferences
- Meta's 3.7x DFlash figure is a single-request number; at production batch sizes 1.5–2.5x on decode is more defensible, and near 1x at peak load on compute-bound hardware.

### Gaps
- No public acceptance-length or batched-throughput data for DFlash on an 800B-class MoE. SPEED-Bench ([arXiv 2604.09557](https://arxiv.org/abs/2604.09557)) has per-model tables that were not opened.

## 3. Caching

### Takeaway
In agent workloads cached input is most of the token volume, so cache hit rate and where the cache physically lives set the cost floor. Production hit rates of 85–96% are reported; cache-aware routing lifts hit rates by about 20 points and throughput 2–3x over round-robin; DRAM tiers help, SSD tiers measured so far do not.

### Cited Findings
- Reported hit rates: coding agents through the Requesty gateway ran 89.35% (Claude Code) to 95.63% (Kilo Code) in Nov 2026 **[V]** gateway data — [Requesty](https://www.requesty.ai/data/coding-agent-cache-hit-rate-nov-2026). Snap reports 75–80% with prefix-aware routing **[V]** customer quote — [Google Cloud](https://cloud.google.com/blog/products/containers-kubernetes/gke-inference-gateway-prefix-caching-accelerates-ai-inference).
- Routing: llm-d prefix-cache-aware scheduling gave about 3x output throughput and 2x faster TTFT versus round-robin (Llama 3.1 70B, 4x MI300X) **[V]** — [llm-d](https://github.com/llm-d/llm-d). Routing to the exact data-parallel rank raised decode cache hits from 56% to 76% on TPU v7 **[I]** — [InferenceX, 2026-11-05](https://inferencex.semianalysis.com/blog/tpu-strikes-the-king). NVIDIA Dynamo's agentic router preset cut p95 TTFT 43.1% and raised throughput 8.26% on 8x H200 **[V]** project PR — [InferenceX, 2026-08-24](https://inferencex.semianalysis.com/blog/agentx-inferencexv3-does-cuda-moat).
- HBM working set: on DeepSeek V4 Pro, B300 (384 concurrent agent traces) held a 43M-token KV working set with 91% HBM hit rate plus 1.36% from DRAM; B200 held 22M tokens, 73% HBM plus nearly 20% DRAM. DRAM offload works best when DRAM is 1.5–3x HBM KV capacity; H200 leaning on DRAM "leads to unreasonable latency" **[I]** — [InferenceX, 2026-08-25](https://inferencex.semianalysis.com/blog/deepseek-v4-pro-agentx-b200-vs-b300-kv-working-set).
- DRAM offload gains: Dynamo docs report 2.2x–12x TTFT improvement in a 20-conversation test **[V]** — [NVIDIA Dynamo docs](https://docs.nvidia.com/dynamo/v-0-9-0/design-docs/overall-architecture).
- SSD tier: in the one measured case (embedding tables, not KV, unoptimized vLLM fork on B200) DRAM gave 121M versus 52M total tokens per dollar; "SSD offloading is likely not worth the tradeoff" **[I]** — [InferenceX, 2026-09-18](https://inferencex.semianalysis.com/blog/engrams-embedding-entendre-codesign). NVIDIA claims "up to 5x" tokens per second and power efficiency for its BlueField-4 flash KV tier **[V]**, no baseline given — [NVIDIA](https://nvidianews.nvidia.com/news/nvidia-bluefield-4-powers-new-class-of-ai-native-storage-infrastructure-for-the-next-frontier-of-ai).
- Architecture effects: DeepSeek V4's compressed attention gives a 50x KV reduction at 1M context **[V]** — [InferenceX, 2026-06-09](https://inferencex.semianalysis.com/blog/deepseekv4-16t-day-0-to-day-43-performance). LMCache cut storage per token almost 20x by storing only the useful parts of hybrid groups and loads only the live sliding window — [InferenceX, 2026-08-24](https://inferencex.semianalysis.com/blog/agentx-inferencexv3-does-cuda-moat). vLLM selective retention kept prefix hit rate above 95% with fourteen 1M-token requests on hybrid-attention models — same source.
- Caveats: linear-attention state must be checkpointed (vLLM every 32K tokens and at prompt boundaries), so "they do not consume a constant amount of KV cache memory" — [InferenceX, 2026-08-03](https://inferencex.semianalysis.com/blog/kimi-k3-the-manos-the-mythos-the). Sparse attention "does not reduce the overall memory capacity usage" — [InferenceX, 2026-09-28](https://inferencex.semianalysis.com/blog/sparse-savings-persistent-demand-inside-glm53).
- Pricing signals: Anthropic cache reads bill at 0.1x input (0.05x listed for two newer models) **[V]** — [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing). OpenAI added discounts for shared prefixes reused within 30 minutes (Sept 2026) **[V]** — [OpenAI](https://openai.com/index/better-prompt-caching-for-gpt-6/).

### Inferences
- At about 250 KB per token, a median 142k-token agent context is roughly 35 GB of KV and a full 1M-token context roughly 250 GB — close to an entire 288 GB Rubin or GB300 GPU. Persistent per-user agents therefore make KV residency (HBM versus DRAM versus recompute) Muse's binding constraint, more than raw decode speed.
- Muse's sliding-window layers need only 2,048 tokens of KV each regardless of context, so tiering and FP8 only matter for the global layers; whether the 250 KB figure already nets this out could not be verified.

### Gaps
- No measured production figure for flash-tier KV at scale; no public Meta cache hit rate.

## 4. Serving architecture and Meta's published work

### Takeaway
Software maturation on fixed hardware is worth 1.5–3x within weeks of a model launch and continues at roughly 20% steps afterwards. Meta has published that it runs prefill/decode disaggregation with sticky routing in production; that lever is likely already in Muse's baseline.

### Cited Findings
- Meta (MLSys 2026): disaggregated serving gives 1.5–1.8x QPS for 70B models and 1.8–2.2x for 405B models; Llama serves nearly one billion monthly users **[V]** — [MLSys 2026](https://proceedings.mlsys.org/paper_files/paper/2026/hash/97dc07f1253ab33ee514f395a82fa7cc-Abstract-Conference.html).
- Meta/PyTorch/vLLM: disaggregation is "serving large-scale Meta traffic", with sticky routing to the same prefill host and asynchronous KV loading; disabling decode-side prefix cache stabilized inter-token time **[V]** (2025, older) — [PyTorch blog](https://pytorch.org/blog/disaggregated-inference-at-scale-with-pytorch-vllm/); tensor, context and expert parallelism described in [Meta Engineering, 2025-10-17](https://engineering.fb.com/2025/10/17/ai-research/scaling-llm-inference-innovations-tensor-parallelism-context-parallelism-expert-parallelism/).
- "For production inference, Meta uses SGLang for LLM inference and uses vLLM for RL training rollouts"; Meta already runs TPU v7 in production with SGLang-TorchTPU, and Muse Spark Open (NVFP4) is a launch model there — [InferenceX, 2026-11-05](https://inferencex.semianalysis.com/blog/tpu-strikes-the-king).
- Software-only gains: B200 on DeepSeek V4 Pro went from about 300k to about 500k tok/s per MW in six weeks (1.7x) **[I]**; fused "MegaMoE" grouped FP4 kernels gave 3x on B300 in under a week **[I]**; DeepSeek claims a theoretical 1.92x for MegaMoE over a naive kernel **[V]** — [InferenceX, 2026-06-09](https://inferencex.semianalysis.com/blog/deepseekv4-16t-day-0-to-day-43-performance).
- OpenAI: kernel work plus other efforts "reduced end-to-end serving costs by 20%" for GPT-5.6 **[V]** — [OpenAI, 2026-07-29](https://openai.com/index/gpt-5-6-frontier-intelligence-efficiency).
- Long context: context parallelism on AMD's ATOM gave 35–43% lower mean TTFT and up to about 49% more throughput at 64k input **[V]** project PR — [InferenceX, 2026-08-24](https://inferencex.semianalysis.com/blog/agentx-inferencexv3-does-cuda-moat).
- Disaggregation caveat: fixed prefill/decode pools strand capacity when the input/output mix moves through the day ("local utilization looks better, but global utilization can be bad"); sub-agent bursts cause cold prefills that hit TTFT — [InferenceX, 2026-08-25](https://inferencex.semianalysis.com/blog/openai-jalapeno-better-than-nvidia); [InferenceX](https://inferencex.semianalysis.com/blog/deepseek-v4-pro-agentx-gb200-vs-gb300-disagg).

### Gaps
- No Meta engineering post specific to Muse serving was found. No public data on expert pruning or expert caching in production.

## 5. Model routing, cascades, distillation, token budgets

### Takeaway
Evidence here is the weakest: benchmark and blog claims of 58–85% savings exist, but no audited production result at equal quality was found. Token-budget control is better supported: low reasoning effort retains most quality at a fraction of the cost.

### Cited Findings
- RouteLLM (2024, older): 85% cost saving on MT-Bench at 95% of GPT-4 quality, with about 14% of queries sent to the strong model (benchmark, as reported by secondary sources) — [guide](https://medium.com/@adnanmasood/right-sizing-the-frontier-a-guide-to-llm-routing-workload-to-model-matching-and-token-per-dollar-1032d3dbcb01).
- Factory's harness-side router: 58% lower cost with quality held on eight measures **[V]**, via a secondary article that also warns switching models mid-session breaks the prompt cache — [Towards Data Science](https://towardsdatascience.com/the-hidden-cost-of-llm-routing-why-switching-models-costs-more/).
- Route-then-escalate cascade matched its strong model "at a lower cost per token"; no figure in the abstract — [arXiv 2606.27457](https://arxiv.org/abs/2606.27457).
- Tiering by price: OpenAI's Luna is priced 80% below Sol; Terra matches GPT-5.5 at half the price **[V]** — [OpenAI](https://openai.com/index/gpt-5-6-frontier-intelligence-efficiency).
- Reasoning effort: maximum reasoning adds about 20% on coding/agentic benchmarks for 5–10x more output tokens **[E]** Cerebras — [Cerebras](https://cerebras.ai/blog/the-economics-of-ai-reasoning); frontier models at lowest effort "keep a majority of their performance at a fraction of the cost" **[I]** — [Vals AI](https://www.vals.ai/blogs/reasoning-effort).
- Harness controls: OpenAI caps tool output at 10,000 tokens by default and uses deferred tool discovery and append-only context to keep caches valid **[V]** — [OpenAI](https://openai.com/index/gpt-5-6-frontier-intelligence-efficiency).

### Gaps
- No measured cost reduction for distilling a large reasoning model into a product model was found. Router figures are not independently verified.

## 6. Batch and off-peak pricing

### Takeaway
The market price for deferrable work is a uniform 50% discount. Public utilization data suggest request volume is far more diurnal than GPU utilization, so the cost saving from shifting work is smaller than the price discount implies.

### Cited Findings
- Google Gemini: Flex 50% off, preemptible, synchronous; Batch 50% off; Priority 75–100% above standard **[V]** — [Google](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-flex-and-priority-inference/). OpenAI Flex is priced at Batch rates and stacks with caching **[V]** — [OpenAI](https://developers.openai.com/api/docs/guides/flex-processing). Anthropic Batch is 50% off input and output and stacks with cache multipliers **[V]** — [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing). AWS Bedrock has Flex and Priority tiers **[V]** — [AWS](https://aws.amazon.com/bedrock/service-tiers/).
- A two-week trace of a production general-agent platform (11.7M requests, over 10k GPUs): weekday-night arrivals fall to 17.6% of daytime while GPU utilization only falls from 74.8% to 61.4% (figures from a search summary of the paper body; the abstract confirms only the scale) — [arXiv 2609.34432](https://arxiv.org/abs/2609.34432).
- Microsoft Office 365 traces: routing and scaling changes simulate up to 25% GPU-hour savings **[E]** — [SageServe, arXiv 2502.14617](https://arxiv.org/html/2502.14617v3). ConServe (2024, older): over 70% of resources idle at average load in a benchmark — [arXiv 2410.01228](https://arxiv.org/pdf/2410.01228).
- SemiAnalysis models inference revenue at 60% utilization **[E]** — [InferenceX, 2026-09-14](https://inferencex.semianalysis.com/blog/vera-rubin-nvl72-agentic-inference). In agent traces only about 10% of inter-turn gaps exceed one minute — [InferenceX, 2026-08-24](https://inferencex.semianalysis.com/blog/agentx-inferencexv3-does-cuda-moat).

### Gaps
- No public figure for the share of personal-agent work that is deferrable, and no Meta fleet utilization figure.

## 7. Hardware

### Takeaway
Independent data show Rubin at 1.8–2.0x GB300 per dollar and per MW at 100 tok/s/user on agentic workloads, and Blackwell FP4 at roughly 3–12x Hopper. Rivals (TPU v7, Trainium3, MI355X) win or lose by 0.5–2.3x depending on model, precision and software maturity. Meta's MTIA has no public generative-inference benchmark.

### Cited Findings
| Platform | Result | Label / date |
|---|---|---|
| Vera Rubin NVL72 vs GB300 NVL72 | 1.81–2.03x tokens per $ and per MW at 100–120 tok/s/user on four models; up to about 10x at very high interactivity. Modelled cost $3.61 vs $2.31 per GPU-hour; 3.3 vs 2.12 kW per GPU | **[I]** throughput, **[E]** cost; [2026-10-19](https://inferencex.semianalysis.com/hardware/vera-rubin-nvl72-vs-gb300-nvl72-agentx-results) |
| Rubin throughput per MW | 84.6M tok/s/MW vs GB300 44.5M at 100 tok/s/user (DeepSeek V4 Pro); MI355X was 2.01M in the September run | **[I]**; same source and [2026-09-14](https://inferencex.semianalysis.com/blog/vera-rubin-nvl72-agentic-inference) |
| Rubin rental | Over $8.50 vs $5 per chip-hour (3-year commit, July 2026); 62% more tokens per rental dollar at 80 tok/s/user | **[E]/[I]**; [2026-09-14](https://inferencex.semianalysis.com/blog/vera-rubin-nvl72-agentic-inference) |
| GB300 MTP, DeepSeek V4 Pro | $0.156 per million output tokens at 50 tok/s/user (8k in / 1k out) | **[I]**; [2026-06-09](https://inferencex.semianalysis.com/blog/deepseekv4-16t-day-0-to-day-43-performance) |
| GB200 vs MI355X (GLM-5.3, AgentX) | About $0.044 vs $0.049 per million total tokens at 150 tok/s/user; MI355X has far better TTFT (about 1.2 s vs 14–19 s) | **[I]**; [2026-09-28](https://inferencex.semianalysis.com/blog/sparse-savings-persistent-demand-inside-glm53) |
| AMD MI355X day-0 gap | 2–4x worse per dollar than B200 a week after a model release; up to 42x worse on day 0 | **[I]**; [2026-09-18](https://inferencex.semianalysis.com/blog/engrams-embedding-entendre-codesign) |
| Google TPU v7 | $0.181 vs $0.222 (B200) and $0.276 (B300) per million tokens, FP8, Qwen3.5 at 100 tok/s/user; but 0.54x GB300 when GB300 runs FP4 (TPU v7 has no FP4); TPU 8i adds FP4 | **[I]**; [2026-09-07](https://inferencex.semianalysis.com/blog/tpu-inferencex-full-steam), [2026-10-19](https://inferencex.semianalysis.com/hardware/tpu-v7-ironwood-vs-gb300-nvl72-agentx-results) |
| TPU v7 on Muse Spark Open | "Competitive for decode performance per dollar" at Meta's purchase cost basis; prefill lags; Muse's 64 head dimension suits GPUs, not TPUs | **[I]** community submission; [2026-11-05](https://inferencex.semianalysis.com/blog/tpu-strikes-the-king) |
| AWS Trainium3 | Up to 2.28x tokens per modelled dollar vs GB300 in an AgentX preview; AWS claims over 2x | **[I]** preview via secondary report, **[V]**; [FourWeekMBA](https://fourweekmba.com/ai-amazons-trainium3-shows-2-28x-tokens-per-dollar-vs-nvidia/) |
| AMD MI450 "Helios" | Up to 30% more tokens per dollar than Rubin; up to 18x MI355X at high concurrency | **[V]** unverified, secondary; [Memeburn](https://memeburn.com/amd-ai-chip-turns-nvidia-rivalry-into-a-system-war/) |
| OpenAI "Jalapeño" ASIC | Beats Blackwell per MW without speculative decoding; level with Rubin per dollar | **[V]** OpenAI-supplied, lab-witnessed; [2026-08-25](https://inferencex.semianalysis.com/blog/openai-jalapeno-better-than-nvidia) |
| Cerebras/Groq class | Win at batch-1 speed; software (TileRT) on B200 reached 340 tok/s/user at 160 total tok/s per GPU versus 240 for the throughput-tuned GB300 point | **[I]**; [2026-08-10](https://inferencex.semianalysis.com/blog/ultra-high-interactivity-on-nvidia) |

- Meta MTIA: 300 in production (ranking); 400 tested, 72-accelerator rack; 450 (early 2027) and 500 (2027) are generative-inference-first; 300 → 500 is 4.5x HBM bandwidth and 25x FLOPs; six-month cadence; built with Broadcom; no cost or performance-per-watt numbers **[V]** — [Meta, 2026-03-11](https://ai.meta.com/blog/meta-mtia-scale-ai-chips-for-billions/). SemiAnalysis's view: Meta's ASIC program is "not getting off the ground" (opinion) — [InferenceX](https://inferencex.semianalysis.com/blog/openai-jalapeno-better-than-nvidia).
- Meta deals: AMD, up to 6 GW including a custom MI450-based accelerator, first gigawatt from 2H 2026 — [ServeTheHome](https://www.servethehome.com/amd-and-meta-announce-a-massive-6gw-deal/); NVIDIA, "millions" of Blackwell and Rubin GPUs (2026-02-17) — [NVIDIA](https://nvidianews.nvidia.com/news/meta-builds-ai-infrastructure-with-nvidia); Google TPU rental, multibillion, reported not confirmed — [SiliconANGLE](https://siliconangle.com/2026/02/26/google-meta-reportedly-strike-new-multibillion-dollar-ai-chip-deal/).
- Price decline: cost of a fixed capability level fell about 13x per year since 2023, slowing to about 4.7x per year two years after a capability debuts **[E]** — [Epoch AI](https://epoch.ai/publications/the-plunging-price-of-thought). Counterpoint: frontier-model running cost rose 3–18x per year from larger models and more reasoning — [Gundlach et al., arXiv 2511.23455](https://arxiv.org/abs/2511.23455).

### Inferences
- A realistic like-for-like hardware gain for Meta in 2027 is about 2x per dollar (Rubin or equivalent replacing Blackwell Ultra at agent-typical interactivity), plus 1.5–2x from software maturing on that hardware. Bigger multiples appear only at very high interactivity or against Hopper.

### Gaps
- No independent MI450 or MTIA results. The SemiAnalysis Trainium3 article was not opened; Trainium figures come from a secondary write-up.

## 8. Ranked levers for a Muse-like workload — this table is my inference, not a sourced result

### Takeaway
No single lever gives 10x; the largest incremental levers for Muse are model mix, the next hardware generation and software maturation, because quantization, drafting and caching are already in its baseline.

### Inferences
Savings are incremental to Muse's stated baseline (NVFP4 weights, DFlash drafter, 88–95% cache discounts), over roughly one year.

| Rank | Lever | Plausible saving (range) | Confidence | Dependency |
|---|---|---|---|---|
| 1 | Routing more turns to small models (Ember-class) and distilled product models | 1.5–3x blended | Medium-low (weak public evidence) | Router quality; cache loss on model switches |
| 2 | New hardware generation (Rubin, MI450, TPU 8i, MTIA 450) | 1.5–2x per dollar | Medium-high for Rubin; low for MTIA/MI450 | Supply timing; day-0 software on non-NVIDIA chips |
| 3 | Software maturation (fused MoE kernels, wide expert parallelism, router overheads) | 1.3–2x | High | Engineering effort; repeats per model release |
| 4 | Token-budget cuts (reasoning effort, tool-output caps, compaction) | 1.3–2x tokens per task | Medium | Quality monitoring |
| 5 | Cache residency: sticky routing, DRAM tier, FP8 KV on global layers | 1.2–2x on input cost | Medium | DRAM at 1.5–3x HBM; per-user affinity |
| 6 | Off-peak and deferrable work | 1.1–1.4x fleet-wide | Medium-low | Share of deferrable agent work (unknown) |
| 7 | Better drafters / multi-token prediction beyond DFlash | 1.1–1.5x on decode only | Medium | Gain fades under load |
| 8 | Further quantization (4-bit activations, sub-4-bit) | 1.0–1.3x | Low | Quality loss; hardware data types |
| 9 | KV-compressing attention in the next model | 2–10x KV memory | Medium, but long lead | New model generation |

- Multiplying the low ends of rows 1–6 gives about 5x and the midpoints about 20x. The levers overlap (several act only on the input share or only on the decode share, and rows 2 and 3 are partly the same gain), so the true combined figure sits between. Meta's "more than 10x in the next year" is therefore reachable only if model-mix and token-budget levers contribute; hardware plus software alone (rows 2 and 3) gives about 2–4x.

### Gaps
- The ranges are judgment calls built from the cited figures above; none is a measurement on Muse. Meta's actual fleet mix, cache hit rate and share of traffic already routed to Ember are not public.
