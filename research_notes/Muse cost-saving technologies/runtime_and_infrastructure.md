# Runtime and infrastructure cost levers for a per-user agent sandbox (Muse-like fleet)

Research date: 2026-12-10. Number labels: **[V]** published by the vendor or project; **[I]** independently measured (third party or academic); **[S]** secondary summary of a primary source, not re-checked; **[E]** my estimate or arithmetic from cited list prices. Retail prices are what vendors charge customers, not Meta's cost; they are used as a proxy for relative economics.

## 1. Suspend, snapshot and scale-to-zero for microVMs

### Takeaway
Every major agent-sandbox product now bills near zero for an idle sandbox by snapshotting memory and disk to storage and resuming in roughly 0.2–2 s; Cloud Hypervisor gained userfaultfd on-demand restore in 2026 (2 GB guest: 7.1 s to 83 ms). With about three quarters of Muse agents unused on a given day, this is the largest single lever, but it collides with second-granularity cron and with SEV-SNP.

### Cited Findings

| Product | Idle model | Resume | Price while running (list) | Label |
|---|---|---|---|---|
| Alibaba ACS Agent Sandbox (Kimi) | Light hibernation: no vCPU charge, memory still billed. Deep hibernation: no vCPU or memory charge, pay storage = memory size + disk size | "within 1 ms" from light hibernation, Performance class only; Kimi blog says "seconds" | Mainland Economy CNY 0.060/vCPU-h, 0.030/GiB-h, disk 0.0021/GiB-h | [V] |
| E2B (Firecracker) | Pause saves memory + filesystem; paused not billed; kept indefinitely | Pause ~4 s per GiB RAM, resume ~1 s [V]; 0.21 s median resume after 1 h [I] | $0.0504/vCPU-h, $0.0162/GiB-h | [V]/[I] |
| Fly Sprites | Pauses ~30 s after idle; storage only while asleep | 1.72 s median [I] | $0.0385/CPU-h, $0.021875/GB-h, used only | [V]/[I] |
| Vercel Sandbox (Firecracker) | Filesystem snapshot only; memory lost | 0.85 s [I] | $0.128/active CPU-h, $0.0212/GB-h | [V]/[I] |
| Cloudflare Sandbox | Container sleeps after `sleepAfter` (10 min default [S]); CPU billed on active use since Nov 2025 | 0.86 s restore (files) [I] | $0.072/vCPU-h, $0.009/GiB-h | [V]/[I] |
| Modal Sandboxes (gVisor) | No pause; snapshot starts a new sandbox; memory snapshots alpha [S] | 1.04 s [I] | $0.1419/core-h, $0.024/GiB-h | [V]/[I] |
| Daytona | Stopped: disk only; archived: free | 2.38 s memory snapshot restore [I] | $0.0504/vCPU-h, $0.0162/GiB-h | [V]/[I] |
| AWS AgentCore Runtime | I/O wait and idle CPU free; v2 reclaims idle memory after 120 s | n/a | v1 $0.0895/vCPU-h, $0.00945/GB-h; v2 $0.1276, $0.0169 [S] | [V]/[S] |

- Alibaba billing rules, idle definition (CPU under 0.01 core, or network under 1,000 bytes/s, or no requests) and unit prices — [Alibaba Cloud billing overview](https://help.aliyun.com/en/agent-sandbox/product-overview/billing-overview)
- Kimi (March 12, 2026): microVM sandboxes on AMD EPYC; hibernation releases CPU and memory while keeping memory state, temp storage and IP; wake "in seconds" via K8s pod protocol, Sandbox CR or E2B SDK; memory checkpoints clone "thousands of replicas"; peak "tens of thousands of sandboxes per minute"; no cost percentage given — [Alibaba Cloud blog](https://www.alibabacloud.com/blog/deep-dive-how-kimis-ai-agent-runs-on-alibaba-cloud_602942)
- Vendor price table (rates checked Sep–Oct 2026, article updated Dec 6, 2026) — [Fly.io pricing comparison](https://fly.io/learn/ai-sandbox-pricing/)
- E2B pause/resume timings, 24 h continuous-run cap on Pro, `autoResume` defaults to false, services unreachable while paused — [E2B persistence docs](https://docs.e2b.dev/sandbox/persistence); paused not billed — [E2B billing](https://docs.e2b.dev/billing)
- Independent benchmark (updated Nov 27, 2026; 11 providers, 1,506 runs, 2 vCPU / 4 GiB): create medians 0.45–0.61 s; resume figures as in table — [AIMultiple](https://aimultiple.com/ai-agent-sandbox)
- Blaxel claims resume from standby in under 25 ms with memory and processes intact [V] — [Blaxel](https://blaxel.ai/blog/sandbox-snapshot-hibernate-resume-ai-agents). A third-party test surfaced in search reported 1,924 ms; I could not pin the source page, so treat as unverified.
- Cloud Hypervisor on-demand restore (PR #7800, userfaultfd): 2 GB guest on GCE n2-standard-8, eager copy 7,140 ms vs on-demand 83 ms; RSS after restore 2,048 MB vs 7 MB [I, PR author benchmark, March 2026] — [shayon.dev](https://shayon.dev/post/2026/65/linux-page-faults-mmap-and-userfaultfd), [PR #7800](https://github.com/cloud-hypervisor/cloud-hypervisor/pull/7800)
- Cloud Hypervisor 53 (July 2026) added an offloaded snapshot/restore daemon at parity with the internal implementation — [Phoronix](https://phoronix.com/news/Cloud-Hypervisor-53)
- Firecracker supports an external userfaultfd handler for snapshot resume; if the handler crashes the VM hangs on the next fault — [Firecracker docs](https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/handling-page-faults-on-snapshot-resume.md)
- Lazy restore pays in page faults: FaaSnap (EuroSys 2022, older) cuts end-to-end execution up to 3.5x versus prior snapshot approaches and is on average 3.5% slower than the ideal warm case [I] — [FaaSnap](https://www.sysnet.ucsd.edu/~voelker/pubs/faasnap-eurosys22.pdf); REAP (ASPLOS 2021, older) records the faulting working set and prefetches it — [REAP](https://infoscience.epfl.ch/record/283308/files/asplos21-reap.pdf)
- Modal function memory snapshots (Jan 2025): restore p50 about 1.05 s — [Modal](https://modal.com/blog/mem-snapshots)
- AgentCore: idle and I/O wait free "if no other background process is running" — [AWS pricing](https://aws.amazon.com/bedrock/agentcore/pricing/); v2 rates — [FourWeekMBA](https://fourweekmba.com/ai-aws-agentcore-runtime-v2-charges-79-more-per-gb-of-memory/)

### Inferences
- [E] Alibaba list prices: a 2 vCPU / 7.7 GiB sandbox with 10 GiB disk costs about CNY 0.351/h running and about CNY 0.037/h in deep hibernation (17.7 GiB × 0.0021), roughly 89% less. A 2 GB resident snapshot on object storage at about $0.02/GB-month costs about $0.04/month.
- Wake-on-schedule is nowhere a product feature of the sandbox itself: vendors wake on an inbound request or API call (Alibaba: K8s/E2B API; E2B: `autoResume`; Fly: next request). A Muse implementation needs the cron scheduler outside the VM, and a floor on cron frequency (per-second jobs make suspend pointless; AgentCore's "free only if no background process" rule shows the same constraint).
- A resident-set-only snapshot plus lazy restore (7 MB RSS right after restore) also shrinks the cost of the pre-booted pool.

### Gaps
- No vendor publishes how timers inside a sleeping sandbox are handled. No Morph Infinibranch or Lambda SnapStart figures were retrieved. Cloud Hypervisor snapshot compatibility across versions: a mirrored README says unsupported; not verified upstream.

## 2. Memory overcommit and density

### Takeaway
Host-side offload of cold memory is proven at Meta scale (20–32% of memory saved), and it applies to VM memory in principle, but every host-driven technique (swap, dedup, balloon, snapshot) depends on the hypervisor touching guest pages, which SEV-SNP is designed to prevent.

### Cited Findings
- Meta TMO (2022, older): saved 20–32% of total memory across millions of servers; 7–19% from application containers, about 13% from sidecars; SSD offload is under 1% of server cost and about 10x cheaper per byte than compressed memory [V] — [Meta Engineering](https://engineering.fb.com/2022/06/20/data-infrastructure/transparent-memory-offloading-more-memory-at-a-fraction-of-the-cost-and-power/), [ASPLOS'22 paper](https://www.pdl.cmu.edu/PDL-FTP/NVM/tmo_asplos22.pdf)
- Meta TPP for CXL tiering (ASPLOS 2023, older): up to 18% better than default Linux, under 1% gap to all-DRAM [V] — [arXiv 2206.02878](https://arxiv.org/abs/2206.02878); an independent study found 174% higher p99 latency on a Redis workload versus a static split [I] — [arXiv 2303.15375](https://arxiv.org/pdf/2303.15375)
- KSM merges identical pages and was built for KVM density, but scanning costs CPU and adds rmap metadata; kernel docs give no typical saving — [kernel docs](https://kernel.org/doc/html/latest/admin-guide/mm/ksm.html)
- Free-page reporting limit: a 2026 virtio proposal notes reported pages returned to guest free lists are "re-touched immediately" and fault back in, and proposes a bit to retain them — [virtio-comment mirror](https://ratatoskr.run/virtio-comment/2026/08/17462587)
- Firecracker: under 5 MiB VMM overhead per microVM, up to 150 microVMs/s per host [V, 2018–2020] — [AWS](https://aws.amazon.com/blogs/opensource/firecracker-open-source-secure-fast-microvm-serverless); design doc leaves CPU/memory oversubscription to the operator — [design.md](https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md)
- Confidential VM costs (SIGMETRICS, Dec 2024) [I]: SNP boot 102–231% longer than a normal VM at 64 GB; first-touch memory population +59%; memory benchmark overhead 7.29%; up to 431% slowdown for workloads with frequent vCPU sleep/wake (HLT); up to 60% network drop under high CPU from bounce buffers; "existing live migration techniques for regular VMs are not applicable"; as of July 2024 "no publicly available concrete software implementation of SEV-SNP live migration" — [Misono et al.](https://dse.in.tum.de/wp-content/uploads/2024/11/sigmetrics25summer-CVM-Explained.pdf)
- KubeVirt: live migration not supported for SEV-SNP VMs — [KubeVirt](https://kubevirt.io/user-guide/cluster_admin/confidential_computing/). IONOS: no live migration, no RAM change on a running confidential VM — [IONOS](https://docs.ionos.com/cloud/compute-services/compute-engine/confidential-computing-vm/overview/limitations)
- SNP private memory is managed through guest_memfd with explicit page-state changes — [LWN](https://lwn.net/Articles/970428/)

### Inferences
- Muse already banks the balloon saving (7.7 GiB to about 2 GB). The next step is host-side cold-page offload to NVMe; a TMO-like 20–32% of the remaining resident memory is a reasonable prior, not a measurement on VMs.
- Under SEV-SNP: KSM yields nothing (per-VM encrypted pages), host swap and host-taken memory snapshots need the hypervisor to read guest state, and ballooning needs cooperative page-state changes. This is reasoning from the sources above, not a documented statement.
- The 431% HLT penalty matters for a cron-heavy, mostly idle guest.

### Gaps
- No published measured KSM, virtio-mem or zswap savings for microVM fleets were found. No source explicitly documents balloon, free-page reporting or swap behaviour under SEV-SNP in Cloud Hypervisor.

## 3. Lighter isolation for a cheap tier

### Takeaway
Vendors split between Firecracker-class microVMs (E2B, Vercel, Fly, Alibaba, AWS) and gVisor (Modal, Google); the real saving for a cheap tier comes less from the isolation boundary than from dropping the always-present per-user guest OS and services.

### Cited Findings
- Isolation by vendor: E2B, Daytona, Vercel "Firecracker microVM"; Modal "gVisor or KVM VM"; Fly Sprites "hardware-isolated VM" — [AIMultiple](https://aimultiple.com/ai-agent-sandbox). Alibaba ACS: microVM — [Alibaba blog](https://www.alibabacloud.com/blog/deep-dive-how-kimis-ai-agent-runs-on-alibaba-cloud_602942)
- gVisor is near native for CPU work but pays on every syscall; microVMs favoured for adversarial code — [Fly.io](https://fly.io/learn/firecracker-vs-gvisor/), [Northflank](https://northflank.com/blog/kata-containers-vs-gvisor)
- Single-host blog measurement (indicative only; source attribution approximate): idle memory about 5.3 MiB runc pod, 30.9 MiB gVisor pod, 179.9 MiB Kata pod [I] — [ComputingForGeeks](https://computingforgeeks.com/?p=179575)
- Firecracker oversubscription: tested 20x, 10x in production [S, NSDI 2020, older] — [paper mirror](https://css.csail.mit.edu/6.566/2023/readings/firecracker.pdf); AWS 2026 test: p99 latency cliff at about 1.0 microVM per vCPU — [AWS Compute Blog](https://aws.amazon.com/blogs/compute/scaling-rl-rollouts-with-firecracker-on-amazon-ec2-metal/)

### Inferences
- A cheap tier could keep user state in shared multi-tenant services and run tools in short-lived gVisor or microVM tasks (container-per-task), paying memory only during activity. This is mutually exclusive with Confidential VM mode.

### Gaps
- No WASM or V8-isolate agent-sandbox density figures were retrieved. Daytona's isolation is reported inconsistently across sources.

## 4. Per-user database and services

### Takeaway
An idle Postgres server per VM is avoidable: embedded SQLite-class stores and scale-to-zero Postgres are both marketed as "a database per agent", but I found no measured idle-memory figure for a whole Postgres instance.

### Cited Findings
- Idle Postgres connection memory: about 1.5 MB (AWS test), 2–3 MB (Google), about 10 MB rule of thumb (Microsoft) — [AWS](https://aws.amazon.com/blogs/database/resources-consumed-by-idle-postgresql-connections), [Google Cloud](https://cloud.google.com/sql/docs/postgres/manage-memory-usage-best-practices), [Microsoft](https://techcommunity.microsoft.com/blog/adforpostgresql/analyzing-the-limits-of-connection-scalability-in-postgres/1757266)
- Neon: compute suspends after 5 min idle; restart 500 ms to a few seconds; scale-to-zero non-production workloads use 13.7x less compute and cost 7.5x less [V] — [Neon docs](https://neon.com/docs/introduction/scale-to-zero), [Neon FAQ](https://neon.com/faqs/best-postgres-databases-reduce-idle-compute-costs)
- Turso: unlimited databases on paid plans, storage overage $0.75/GB; site banner says it is joining Supabase "to give every agent its own database" [V] — [Turso pricing](https://turso.tech/pricing)
- Cloudflare Durable Objects: embedded SQLite per object, 10 GB per object, storage billing since Jan 2026 [V] — [Cloudflare](https://developers.cloudflare.com/durable-objects/platform/pricing)
- PGlite: Postgres in WASM under 3 MB gzipped, single connection [V] — [PGlite](https://github.com/electric-sql/pglite)
- Fly's own control plane keeps one SQLite database per account, replicated to object storage with Litestream — [Fly.io](https://fly.io/blog/design-and-implementation/)

### Inferences
- Moving the embedding model and reranker to a shared service removes model weights from every VM's page cache and working set; the saving is unquantified because no component breakdown of the 2 GB working set is public.

### Gaps
- No measured idle RSS for a Postgres instance with about 194 tables; no published cost for shared embedding services versus per-VM ONNX.

## 5. Browser cost

### Takeaway
Remote browsers retail at $0.09–0.12 per browser-hour; Chromium memory per session is poorly documented (blog estimates 100–500 MB), so launching on demand or pooling is the lever.

### Cited Findings
- Browserbase: $0.12/browser-h (Developer), $0.10 (Startup); X-Large size $0.48/$0.40, added Nov 2026 [V] — [Browserbase](https://browserbase.com/pricing), [docs](https://docs.browserbase.com/account/billing/plans)
- Cloudflare Browser Rendering: $0.09 per browser-hour after 10 included hours [V] — [Cloudflare](https://developers.cloudflare.com/browser-run/pricing/)
- Blog estimates: 100–300 MB baseline per headless instance plus 50–150 MB per page — [WebScraping.AI](https://webscraping.ai/faq/headless-chromium/what-are-the-resource-requirements-for-running-headless-chromium-at-scale); one browser per tab costs over 200 MB extra versus shared contexts — [DEV](https://dev.to/max_kurz/running-headless-chrome-at-scale-production-lessons-from-millions-of-renders-djg)

### Gaps
- No authoritative per-session Chromium memory number; no Steel pricing retrieved.

## 6. Storage

### Takeaway
Object storage as the root of the volume with a local NVMe cache (Fly Sprites) is the published pattern; cold storage is listed about 25x cheaper than hot.

### Cited Findings
- Fly Sprites: S3-compatible object storage is authoritative; JuiceFS-style chunks; sparse 100 GB NVMe volume as read-through cache; billed only for written blocks; hot $0.000683/GB-h, cold $0.000027/GB-h [V] — [Fly.io design post](https://fly.io/blog/design-and-implementation/), [pricing comparison](https://fly.io/learn/ai-sandbox-pricing/)
- Other list prices: EBS gp3 $0.08/GB-month — [AWS](https://aws.amazon.com/ebs/pricing); Vercel snapshots $0.08/GB-month, Modal volumes $0.09/GiB-month, Daytona $0.000108/GiB-h, Cloudflare disk $0.000252/GB-h — [Fly.io comparison](https://fly.io/learn/ai-sandbox-pricing/); Alibaba CNY 0.0021/GiB-h — [Alibaba](https://help.aliyun.com/en/agent-sandbox/product-overview/billing-overview)
- Alibaba uses disk-snapshot cloning and image caches to cut node initialisation "from minutes to seconds" [V] — [Alibaba blog](https://www.alibabacloud.com/blog/deep-dive-how-kimis-ai-agent-runs-on-alibaba-cloud_602942)

### Inferences
- [E] Fly hot is about $0.50/GB-month and cold about $0.02/GB-month. Per-user LUKS keys rule out cross-user dedup and compression below the encryption layer; thin provisioning and tiering still work on ciphertext blocks.

### Gaps
- No LUKS2/dm-crypt overhead measurement or S3 cold-tier price was retrieved.

## 7. Compute cost per vCPU

### Takeaway
ARM is no longer a clear win against current EPYC: independent mid-2026 tests put EPYC Turin ahead of Graviton5 on performance per dollar, so overcommit matters more than architecture.

### Cited Findings
- Phoronix (July 2026): m8a.4xlarge (Turin) 17% faster than same-size Graviton5 and best performance per dollar [I] — [Phoronix](https://phoronix.com/review/graviton5-epyc-xeon)
- AWS claims up to 40% better price-performance for Graviton [V]; Signal65 (Oct 2025) reported large Arm leads against older AMD parts — [The Register](https://www.theregister.com/2025/10/28/clouds_new_performance_leader/)
- Sandbox list prices span $0.0385–0.1419 per vCPU-hour and $0.009–0.024 per GiB-hour (section 1 table) — [Fly.io comparison](https://fly.io/learn/ai-sandbox-pricing/)

### Inferences
- [E] An always-on 2 vCPU / 7.7 GiB sandbox at E2B list rates is about $0.226/h (about $165/month); billing only 2 GiB of memory brings it to about $0.133/h.

### Gaps
- No Azure Cobalt or Google Axion data; no vendor publishes its CPU overcommit ratio.

## 8. Fleet operations

### Takeaway
Published practice is pre-staged pools, reserved capacity with serverless overflow, and restarting the inner container instead of the VM.

### Cited Findings
- Kimi: reserved node pool as baseline, overflow to ACS serverless when the pod queue passes a threshold (example 500) or waits past a timeout (example 30 s); "hot update" gives new sandboxes extra CPU/memory for the first seconds, cutting Python sandbox start by over 60% [V] — [Alibaba blog](https://www.alibabacloud.com/blog/deep-dive-how-kimis-ai-agent-runs-on-alibaba-cloud_602942)
- Fly Sprites: workers keep pools of empty standing-by Sprites; create takes "a second or two"; user code runs in an inner container so a Sprite can bounce without rebooting its VM; state on object storage makes host migration "trivial" [V] — [Fly.io](https://fly.io/blog/design-and-implementation/)
- Cloud Hypervisor 53 adds mutual TLS for live migration and VFIO migration v2 for same-host snapshot/restore — [Phoronix](https://phoronix.com/news/Cloud-Hypervisor-53)

### Inferences
- Muse's 40 s per-release outage could be cut by swapping the nspawn container rather than the VM. The gain is availability, not cost.

### Gaps
- No measured live-upgrade downtime for Cloud Hypervisor was found.

## 9. On-device offload

### Takeaway
Academic work says local models can answer most single-turn queries and an imperfect router can cut cloud cost by about 59%, but that evidence is for chat, not multi-step agent work, and Muse Glimmer 30B needs a 24–32 GB Mac or GPU PC, not a phone or glasses.

### Cited Findings
- Muse Glimmer (Aug 10, 2026): 30B parameters, Apache 2.0; quantised language model under 20 GB (17 GB variant), fits a 24 or 32 GB envelope; speculative decoding speedups 3.1x (RTX 5090), 1.8x (M5 Max), 1.5x (M4 Max); llama.cpp, MLX and ExecuTorch integrations; no phone variant, no hybrid-routing share stated [V] — [Meta](https://research.meta.ai/blog/introducing-muse-glimmer-open-agent-model)
- Intelligence per Watt (Stanford, Nov 2025): local models accurately answer 88.7% of single-turn chat and reasoning queries; oracle routing cuts energy 80.4%, compute 77.3%, cost 73.8%; an 80%-accurate router cuts cost 59.0% [I] — [arXiv 2511.07885](https://arxiv.org/abs/2511.07885); the authors' 2026 retrospective cites 60–80% — [Hazy Research](https://hazyresearch.stanford.edu/blog/2026-05-15-minions-to-openjarvis-retrospective)
- Apple: routing between on-device models and Private Cloud Compute is automatic and its thresholds unpublished; no on-device share published — [Apple](https://security.apple.com/blog/private-cloud-compute/), [SoftwareSeni](https://www.softwareseni.com/which-apple-ai-workloads-leave-the-device-and-what-they-cost/)

### Inferences
- Offload reduces inference spend, not sandbox spend, and is weakest exactly in the emerging-market tier (low-memory phones).

### Gaps
- No figures retrieved for Gemini Nano, Qualcomm or MediaTek NPUs, or for agentic (multi-step, tool-using) offload share.

## 10. Ranked table of cost levers (my inference, not a sourced finding)

### Takeaway
Ranking is my judgement from the findings above; ranges are order-of-magnitude priors for a Muse-like fleet, not measurements.

### Cited Findings
- None new; every row rests on the sources cited in sections 1–9.

### Inferences

| Rank | Lever | Plausible saving (range) | Confidence | Dependency | Conflict with Confidential VM (SEV-SNP) |
|---|---|---|---|---|---|
| 1 | Suspend idle VMs to NVMe/object storage with lazy restore | 50–75% of fleet RAM; 80–90% of an idle instance's cost | Medium-high | Scheduler outside the VM, cron frequency floor, on-demand restore, snapshot/version compatibility | High: host cannot read guest memory; no public SNP snapshot/migration; fallback is guest shutdown plus slower boot |
| 2 | Cheap tier with shared services and task-scoped sandboxes (gVisor or microVM per task) | 60–90% of per-user infrastructure cost in that tier | Medium | Re-architecture of state out of the VM; weaker isolation accepted | Mutually exclusive |
| 3 | Shrink the working set (embedded DB, shared embeddings/reranker, browser on demand) | 30–60% of the ~2 GB idle footprint | Medium-low (no component breakdown) | Data migration from Postgres; shared inference service | Low inside the VM; medium-high if user data goes to shared services |
| 4 | Host-side cold-memory offload to SSD (TMO-style) | 20–32% of resident memory | Medium | PSI-driven reclaim on VM memory, NVMe swap | High: host swap of private pages not available |
| 5 | CPU overcommit for bursty agents | Up to several-fold fewer cores per user | Medium | Tail-latency controls; cron spreading | Low, but SNP sleep/wake overhead up to 431% |
| 6 | Tier cold user volumes to object storage, thin provisioning | 60–95% of storage cost for inactive users | Medium-high | Chunked block store with NVMe cache | None (ciphertext blocks); no dedup |
| 7 | On-device offload of simple requests | Up to ~59% of inference cost for chat-like turns on capable devices; near zero on low-end phones | Low | Router quality; 24–32 GB device for Glimmer | None |
| 8 | Remote/pooled browsers | 100–500 MB per active session avoided; retail $0.09–0.12/browser-h | Low | Session state and login handling | Medium |
| 9 | Reserved-plus-overflow scheduling, bin-packing, pre-boot pool sized by lazy restore | 5–20% of compute | Low | Fleet scheduler | Low |
| 10 | ARM or custom CPUs | 0–20%, sign uncertain versus EPYC Turin | Low | Port of guest image | High: SEV-SNP is AMD-specific |
| 11 | KSM page dedup | Unquantified | Low | Scan CPU, side-channel risk | Total |
| 12 | Container bounce or live upgrade instead of VM replacement | Availability (40 s outage), negligible cost | Medium | Harness/VM decoupling | Live migration unavailable under SNP |

### Gaps
- Meta's actual per-user cost split (RAM, CPU, storage, inference) is not public, so percentages cannot be converted to dollars.
