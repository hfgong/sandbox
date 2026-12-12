# Meta Platforms AI compute: size, power, owned vs rented, vendor token costs, allocation, capex

Notes compiled 2026-12-12. Extends (does not repeat) `Meta Muse app technologies/infrastructure_and_systems.md` and `Muse cost-saving technologies/inference_and_hardware.md`.

Evidence tags used in every cell:
- **[M]** Meta statement or SEC filing (primary; I read the transcript PDF or filing text myself unless marked "via press")
- **[P]** press report (anonymous sourcing unless stated)
- **[R]** research-firm estimate (Epoch AI, SemiAnalysis, Omdia, TrendForce, sell-side)
- **[C]** commentary / low-reliability secondary
- **[calc]** my arithmetic on cited numbers (not a published figure)
- **(snippet)** seen only in a search-result summary, page not opened

Primary documents read in full text this session: Meta Q4 2025, Q1 2026, Q2 2026, Q3 2026 earnings-call transcripts and the four follow-up-call transcripts (s21.q4cdn.com PDFs); Q3 2026 10-Q financial-statement notes (MD&A section could not be retrieved); Epoch AI downloadable datasets (AI Chip Owners, AI Chip Users, AI Data Centers CSVs).

---

## Table 1. Accelerators by type and year

Meta has published no fleet count since January 2025. Everything dated after that is a third-party estimate.

| Date | What | Units | H100e | B300e [calc, ÷2.527] | Source, tag |
|---|---|---|---|---|---|
| End-2024 | Owned Nvidia (A100 119k; H100/H200 488k; B200 31k) | 640k | 606k (459k–794k) | 240k | [R] [Epoch AI Chip Owners](https://epoch.ai/data/ai-chip-owners), generated Apr 15 2026 |
| End-2024 | Owned AMD (MI300X) | 127k | 168k (125k–224k) | 66k | [R] same |
| 2024 purchases | Nvidia Hopper bought in 2024: 224k; AMD MI300: 173k | 397k | not given | — | [R] Omdia, via [DCD](https://www.datacenterdynamics.com/en/news/microsoft-bought-twice-as-many-nvidia-hopper-gpus-as-other-big-tech-companies-report) and [heise](https://heise.de/-10215630) (snippet) |
| End-2025 target | "more than 1.3 million GPUs" by end of 2025; "~1GW of compute" online in 2025 | >1.3M | not given | — | [M via press] Zuckerberg post Jan 24 2025, [TechCrunch](https://techcrunch.com/2025/01/24/mark-zuckerberg-says-meta-will-have-1-3m-gpus-for-ai-by-year-end/) |
| End-2025 | Owned Nvidia total | 1,195k (915k–1,550k) | 1,842k (1,426k–2,384k) | 729k | [R] Epoch AI Chip Owners |
| | of which A100 | 119k | 38k | 15k | [R] same |
| | of which H100/H200 | 594k | 594k | 235k | [R] same |
| | of which B200 (GB200) | 278k | 704k | 278k | [R] same |
| | of which B300 (GB300) | 200k | 504k | 200k | [R] same |
| End-2025 | Owned AMD total (MI300X 208k; MI325X 39k; MI350X 32k; MI355X 21k) | 303k (226k–407k) | 460k (345k–612k) | 182k | [R] same (AMD rows generated Apr 3 2026) |
| End-2025 | **Total owned Nvidia + AMD** | ~1.50M | **2.30M** (1.87M–2.84M) | **~0.91M** | [R] Epoch Chip Owners; Chip Users file gives 2.31M median |
| End-2025 | Operational share of owned fleet 74% → operational fleet | — | 1.72M (1.31M–2.29M) | 0.68M | [R] [Epoch AI Chip Users](https://epoch.ai/data/ai-chip-users), generated Sep 9 2026 |
| End-2025 | Rented cloud compute (attributed to MSL) | — | 91k (0–279k) | 36k | [R] same |
| End-2025 | Share of world AI compute owned by Meta: "roughly 10%" (excl. MTIA) | — | — | — | [R] [Epoch, May 20 2026](https://epoch.ai/gradient-updates/frontier-labs-dont-use-most-ai-compute) |
| Q1 2026 (incomplete: Nvidia fiscal quarter to Jan 25 2026) | Owned Nvidia: B200 294k, B300 227k, H100/H200 594k, A100 119k | 1,237k | 1,950k | 772k | [R] Epoch AI Chip Owners, flagged "Incomplete" |
| Mar 2026 | MTIA: "hundreds of thousands" deployed for inference | not published | not published | — | [M] [Meta, Mar 11 2026](https://ai.meta.com/blog/meta-mtia-scale-ai-chips-for-billions/) (in earlier notes) |
| Apr 2026 | "rolling out more than 1GW of our own custom silicon" with Broadcom, plus "significant amounts of AMD chips" and new Nvidia systems | not published | — | — | [M] Zuckerberg, [Q1 2026 call](https://s21.q4cdn.com/399680738/files/doc_financials/2026/q1/META-Q1-2026-Earnings-Call-Transcript.pdf) |
| Late 2025–2026 | Meta ASIC shipments 1.0–1.5M units | 1.0–1.5M | not given | — | [R] Nomura via X post (snippet, low reliability) |
| Dec 12 2026 ("today") | Sum of the 14 Meta sites Epoch tracks as operating; Epoch assumes B300 at almost all of them (B200 at Rosemount, H100 at Hillsboro). Excludes rented cloud capacity and untracked sites | ~1.1M B300-class [calc] | **2.83M** | **1.12M** | [R] [Epoch AI Data Centers](https://epoch.ai/data/ai-data-centers) CSVs, summed by me [calc] |
| | of which Prometheus (Nov 30 2026) | ~305k B300 [calc] | 770k | 305k | [R] [Epoch Prometheus page](https://epoch.ai/data/ai-data-centers/directory/meta-prometheus) |
| Oct 2026 | Prometheus: "hundreds of thousands of GPUs", toward "roughly 1 million" | — | — | — | [M] already in earlier notes |
| End-2026 | Epoch tracked sites incl. two "speculative" Meta-attributed QTS sites (Cedar Rapids, Eagle Mountain) | — | 3.57M | 1.41M | [R] Epoch timelines, summed [calc] |
| End-2027 | Epoch tracked sites, confident-attribution only | — | 3.54M | 1.40M | [R] Epoch timelines, summed [calc] |
| End-2027 | Same plus speculative QTS sites (Cedar Rapids assumes 197k Rubin) | — | 6.14M | 2.43M | [R] Epoch timelines, summed [calc] |
| End-2028 / end-2029 | Hyperion alone: 321k Rubin → 593k Rubin | 321k / 593k | 2.84M / 5.24M | 1.12M / 2.07M | [R] [Epoch Hyperion page](https://epoch.ai/data/ai-data-centers/directory/meta-hyperion), updated Nov 27 2026 |
| 2026–2027 | Nvidia: "millions" of Blackwell and Rubin GPUs (multi-year) | "millions" | not published | — | [M/vendor] Feb 17 2026 (in earlier notes); [Axios](https://www.axios.com/2026/02/17/meta-nvidia-gpu-cpu-deal) |
| H2 2026 onward | AMD: up to 6 GW of Instinct (MI450-based), first GW shipping from H2 2026 | not published | not published | — | [M] Feb 24 2026 (in earlier notes) |
| 2026 | Google TPU v7 in production use at Meta (rented) | not published | — | — | [R] SemiAnalysis InferenceX Nov 5 2026 (in earlier notes); deal reports in Table 3 |
| End-2026 | "Meta will have more AI compute than both OpenAI and Anthropic by the end of this year" | not in free text | not in free text | — | [R] [SemiAnalysis, Jul 9 2026](https://newsletter.semianalysis.com/p/the-future-of-meta-superintelligence) (numbers paywalled) |

Counts by type for GB300 vs Rubin vs MI450 vs MTIA generations vs TPU at end-2026 and end-2027: **not published** by Meta or by any free research source I could open.

### Conversion ratios (published)

| Chip | H100e (Epoch, peak dense 8-bit ops) | B300e [calc] | TDP used by Epoch | Source |
|---|---|---|---|---|
| A100 | 0.32 | 0.12 | 400 W | [R] [Epoch chip-type file](https://epoch.ai/data/ai_chip_sales_chip_types.csv) |
| H100 / H200 | 1.00 | 0.40 | 700 W | [R] same |
| B200 (as shipped in GB200) | 2.53 | 1.00 | 1,200 W | [R] same |
| B300 (GB300, Blackwell Ultra) | 2.53 | 1.00 | 1,400 W | [R] same. Epoch gives B200 and B300 the same compute; they differ in memory (186 vs 288 GB) and power |
| R200 (Vera Rubin VR200) | 8.84 | 3.50 | 2,300 W | [R] same |
| AMD MI300X / MI325X / MI350X / MI355X | 1.32 / 1.31 / 2.33 / 2.54 | 0.52 / 0.52 / 0.92 / 1.01 | 750–1,400 W | [R] Epoch Chip Owners (ratio = H100e ÷ units) |
| Google TPU v7 / TPU v8i | 2.33 / 5.10 | 0.92 / 2.02 | 960 W / n.a. | [R] Epoch chip-type file |
| MTIA (any generation), AMD MI450 | not published | — | — | Epoch excludes MTIA ("relatively low volume" in 2025) |

Other published ratios for cross-checking:
- Nvidia's own spec: Rubin GPU 50 PFLOPS NVFP4 inference (5x Blackwell) and 35 PFLOPS NVFP4 training (3.5x Blackwell); baseline reported as GB200 by most outlets, GB300 by one. [Vendor claim] — [Tom's Hardware, Jan 2026](https://tomshardware.com/pc-components/gpus/nvidia-launches-vera-rubin-nvl72-ai-supercomputer-at-ces-promises-up-to-5x-greater-inference-performance-and-10x-lower-cost-per-token-than-blackwell-coming-2h-2026); [Nvidia](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72) (snippet)
- Measured: Rubin NVL72 is 1.81–2.03x GB300 NVL72 in tokens per MW and per dollar at 100–120 tok/s/user, with 3.3 vs 2.12 kW per GPU, i.e. roughly 2.8–3.2x per GPU [calc]. [R] SemiAnalysis InferenceX, Oct 19 2026 (in earlier notes). MLPerf Training v6.1: up to 2x per GPU vs GB300 [C] (snippet).
- Power-to-compute densities implied by Epoch's site models [calc]: B300 site ≈ 1,140 H100e per MW of IT power (Prometheus 770k ÷ 676 MW); Rubin site ≈ 2,540 H100e per MW (Hyperion 5.24M ÷ 2,064 MW).
- Epoch's rental-price assumption: $1.20–1.50 per H100e-hour (median $1.34). [R] [Epoch methodology](https://epoch.ai/data/ai-chip-users-documentation/methodology)

---

## Table 2. Power (GW) by site and year

| Site | Now (Dec 2026) | End-2026 | End-2027 | Later / plan | Source, tag |
|---|---|---|---|---|---|
| **Company total (Meta's own words)** | "~1GW of compute" online in 2025 | not published | not published | "tens of gigawatts this decade" | [M via press] Jan 2025 [TechCrunch](https://techcrunch.com/2025/01/24/mark-zuckerberg-says-meta-will-have-1-3m-gpus-for-ai-by-year-end/); Jan 2026 (earlier notes) |
| **Company total (leaked memo)** | 1 GW added in H1 2026 | plans to "deploy" **7 GW** in 2026 | **14 GW** in 2027 | — | [P] Reuters, Jul 9 2026, via [The Star](https://www.thestar.com.my/tech/tech-news/2026/07/09/exclusive-meta-to-put-ai-chip-into-production-in-september-as-it-looks-to-double-computing-capacity-memo-shows). Meta declined comment. Definition of GW (contracted / energized / IT / total) not stated |
| **Company total (Epoch tracked sites, IT power)** | 2.54 GW IT (3.32 GW facility) | 3.19 GW IT incl. speculative QTS sites | 3.16 GW (confident) to 4.59 GW (incl. speculative) | 7.17 GW IT by end-2029 | [R] Epoch AI Data Centers timelines, summed [calc]. End-2025 on same basis: 0.54 GW |
| Company total, chip TDP only | — | — | — | End-2025: 1.34 GW of chip TDP owned (Nvidia 1,079 MW + AMD 260 MW) | [R] Epoch AI Chip Owners |
| Contracted through third parties | ">5GW" of cloud and colo contracted in H1 2026; "nearly 10GW of deals signed since early 2024" | — | — | — | [R] [SemiAnalysis, Jul 2 2026](https://newsletter.semianalysis.com/p/meta-compute-everyone-wants-to-be) |
| **Prometheus**, New Albany OH | "roughly 1 GW in 2026" [M, earlier notes]; 676 MW IT at Nov 30 2026 [R Epoch] | 676 MW [R] | 868 MW by Jul 2027 [R] | 1,022 MW by Jul 2028 [R Epoch]; plan grown "from an initial ~1GW to now >3GW within two years", 27 data centers on 6 campuses [R SemiAnalysis] | [Epoch](https://epoch.ai/data/ai-data-centers/directory/meta-prometheus); [SemiAnalysis Jul 9 2026](https://newsletter.semianalysis.com/p/the-future-of-meta-superintelligence) |
| Prometheus tents | South tent set (bldgs 7–12) operational Aug–Nov 2026; north tent set (16–21) operational by Nov 30 2026; third set (22–27) projected Jul 2028 | — | — | — | [R] Epoch (satellite/drone). Meta wording: "industrial-grade rapid-deployment structures" [M] |
| Prometheus on-site gas | Socrates South: 10 turbines, ~200 MW nameplate, 139 MW observed running Aug 2026; Socrates North operating by Nov 30 2026 | — | — | "Socrates the Younger" up to 250 MW by Q3 2028 | [R] Epoch; two 200 MW plants with Williams [R] [SemiAnalysis Jul 2025](https://newsletter.semianalysis.com/p/meta-superintelligence-leadership-compute-talent-and-data) |
| **Hyperion**, Richland Parish LA | 0 operating; 1.5 GW under construction (3 × 400 MW + 3 × 100 MW buildings) | 0 [R Epoch] | 0 [R Epoch]; SemiAnalysis (Jul 2025) expected it to be Meta's largest campus by end-2027 | 1,117 MW IT end-2028, 2,064 MW IT end-2029 [R Epoch]; ~2 GW by 2030 [M spokesperson]; 5 GW plan [M] | [Epoch](https://epoch.ai/data/ai-data-centers/directory/meta-hyperion); [SemiAnalysis Jul 9 2026](https://newsletter.semianalysis.com/p/the-future-of-meta-superintelligence) |
| Hyperion gas (Entergy) | — | — | — | Two gas facilities totalling 1,508 MW by end-2028, third in 2029 [R Epoch from Entergy filing]; 10 plants, >7 GW overall [P, earlier notes] | same |
| **El Paso**, TX | under construction | 0 | 0 | 1 GW; "begin bringing this capacity online in 2028" | [M] [Meta, Jul 28 2026](https://about.fb.com/news/2026/07/meta-announces-new-venture-with-blackrock-to-develop-data-center-in-el-paso/) |
| **Lebanon**, IN | broke ground Feb 2026 | 0 | "operational at the end of 2027 or in early 2028" | 1 GW, >$10B | [M] [Meta, Feb 2026](https://about.fb.com/news/2026/02/metas-new-data-center-lebanon-indiana-marks-milestone-ai-investment/) (snippet) |
| **Iowa** (QTS Cedar Rapids, leased) | "full GW under construction" | 448 MW IT [R Epoch, speculative attribution] | 1,133 MW IT [R Epoch] | 1 GW lease | [R] SemiAnalysis Jul 9 2026; Epoch tags owner "Meta #speculative" |
| **Crusoe** Childress TX + Warrenton MO (rented) | — | not published | not published | ~1.6 GW combined | [P] Bloomberg via [TNW, Jun 19 2026](https://thenextweb.com/news/meta-signs-new-ai-computing-deals-with-data-centre-firm-crusoe) |
| Bowling Green, OH | 0 | 0 | 163 MW IT | 422 MW IT in 2028 | [R] Epoch |
| Kansas City, MO | operational; first "AI-optimized" design due 2026 | not published | not published | MW not published | [M] [Meta, Aug 2025](https://about.fb.com/news/2025/08/metas-kansas-city-data-center/) (snippet) |
| Other sites Epoch models as AI capacity (IT MW now): Rosemount 178, Jeffersonville 178, Temple 178, Hillsboro-QTS 180, Montgomery 153 (358 by Feb 2027), Kuna 152, Cheyenne 152 (207 by Feb 2027), Huntsville 146, Eagle Mountain 133, Aiken 129, Los Lunas 118, Gallatin 87, Sarpy 80 | 1,864 MW | — | — | — | [R] Epoch data_centers.csv |
| "Titan" clusters | five 1 GW+ clusters being built at once: Prometheus, Hyperion, El Paso, Iowa, Indiana | — | — | — | [R] SemiAnalysis Jul 9 2026 |

Power contracts (generation, not IT load):

| Counterparty | MW | Term / start | Source, tag |
|---|---|---|---|
| Constellation, Clinton (IL) nuclear | 1,121 MW (+30 MW uprate) | 20 years from June 2027 | [M/vendor] Jun 3 2025, [DCD](https://www.datacenterdynamics.com/en/news/meta-signs-20-year-ppa-with-constellation-for-entire-output-of-illinois-nuclear-power-plant/) (snippet) |
| Vistra, Perry + Davis-Besse (OH) | >2,100 MW | 20 years; start date not stated | [M] [Meta, Jan 9 2026](https://about.fb.com/news/2026/01/meta-nuclear-energy-projects-power-american-ai-leadership/) |
| Vistra uprates (Perry, Davis-Besse, Beaver Valley) | 433 MW | early 2030s | [M] same |
| Oklo, Pike County OH | up to 1,200 MW | as early as 2030 | [M] same |
| TerraPower Natrium | up to 690 MW (2 units) by 2032; rights to 6 more units (2.1 GW) by 2035 | — | [M] same |
| Total of the Jan 2026 nuclear deals | "up to 6.6 GW" by 2035 | — | [M] same; names Prometheus as a beneficiary |
| Entergy gas for Hyperion; Williams gas for Prometheus | see rows above | — | [R]/[P] |

---

## Table 3. Third-party compute deals, financing vehicles and commitments

| Counterparty | Size | Term | Start | Status / tag |
|---|---|---|---|---|
| Google Cloud (servers, storage, networking) | ≥$10B | 6 years | Aug 2025 signing | [P] Bloomberg / The Information; "a source close to Google confirmed" per [TechRadar](https://www.techradar.com/au/pro/meta-clinches-mega-usd10-billion-cloud-deal-with-google); not confirmed by Meta |
| Google Cloud TPU rental | "multibillion-dollar" | not stated | not stated | [P] The Information via [SiliconANGLE, Feb 26 2026](https://siliconangle.com/2026/02/26/google-meta-reportedly-strike-new-multibillion-dollar-ai-chip-deal/): rental reported as agreed; separate talks to buy "millions" of TPUs not agreed |
| Crux AI (Blackstone/Alphabet) TPU lease + second Google Cloud deal | ~375 MW of TPUs; each deal "tens of billions" | 5 years | 2027 | [P] Bloomberg Dec 2 2026 via [TNW](https://thenextweb.com/news/meta-google-tpu-crux-ai-blackstone-lease-bloomberg): "nearing", not signed as of the latest report I found |
| CoreWeave #1 | $14.2B | through Dec 2031 | Sep 2025 signing; still ramping in Q1 2026 (≤~$0.8B annualized) | [P]/[R] [Epoch methodology](https://epoch.ai/data/ai-chip-users-documentation/methodology) citing CoreWeave filings |
| CoreWeave #2 | ~$21B | 2027–2032 | 2027 | [P] [TNW, Apr 9 2026](https://thenextweb.com/news/meta-coreweave-21-billion-ai-cloud-deal); total ~$35B, about 40% of CoreWeave backlog [C] [TIKR](https://www.tikr.com/blog/jpmorgan-sees-metas-2027-capex-hitting-255-billion-up-78-thats-a-big-problem-for-its-free-cash-flow) |
| Nebius #1 | $3B | 5 years | Nov 2025 | [P] Reuters via [Yahoo](https://finance.yahoo.com/news/nebius-signs-ai-capacity-deal-100907683.html) (snippet) |
| Nebius #2 | up to $27B: $12B dedicated + up to $15B of capacity Meta buys if Nebius does not sell it to others | 5 years | dedicated capacity from early 2027 | [P] [Bloomberg, Mar 16 2026](https://www.bloomberg.com/news/articles/2026-03-16/meta-to-spend-up-to-27-billion-on-ai-infrastructure-from-nebius) (snippet); Reuters via Yahoo (snippet) |
| Oracle | ~$20B | multiyear | talks, Sep 19 2025 | [P] [Bloomberg](https://www.bloomberg.com/news/articles/2025-09-19/oracle-in-talks-with-meta-on-20-billion-ai-cloud-computing-deal) (snippet); no report of signing found |
| Crusoe | ~1.6 GW, two sites | not disclosed | not disclosed | [P] Bloomberg via [TNW, Jun 19 2026](https://thenextweb.com/news/meta-signs-new-ai-computing-deals-with-data-centre-firm-crusoe); unconfirmed by either company |
| QTS (Iowa) | 1 GW lease | not disclosed | under construction 2026 | [R] SemiAnalysis Jul 9 2026 (counterparty named only as "a leading datacenter operator"; Epoch attributes QTS Cedar Rapids to Meta as speculative) |
| AWS | "tens of millions" of Graviton5 CPU cores (not accelerators) | not disclosed | Apr 24 2026 | [M] [Meta newsroom](https://about.fb.com/news/2026/04/meta-partners-with-aws-on-graviton-chips-to-power-agentic-ai/) (snippet); "multibillion" per TNW [P] |
| Microsoft Azure | no compute-capacity deal found; Meta buys third-party model access through Azure Foundry (see Table 4) | — | — | [P] |
| Blue Owl JV (Hyperion) | ~$27B; Blue Owl 80% / Meta 20%; Meta leases | 4-year initial lease terms | Oct 2025 | [M] earlier notes; $27B committed funding restated in Q3 2026 10-Q |
| BlackRock JV (El Paso) | ~$14B; BlackRock funds 80% / Meta 20%; $12.5B debt financing; residual value guarantee ~$13B declining over time | 4-year initial lease + four extension options (up to 20 years) | capacity from 2028 | [M] [Meta, Jul 28 2026](https://about.fb.com/news/2026/07/meta-announces-new-venture-with-blackrock-to-develop-data-center-in-el-paso/) |

Aggregate commitments (Meta filings):

| Date | Non-cancelable contractual commitments | Leases signed, not yet commenced | Source, tag |
|---|---|---|---|
| Sep 30 2025 | $81.19B | not captured | [C] fourweekmba (snippet) |
| Mar 31 2026 | "+$107 billion step up" in the quarter from "multi-year cloud deals and our infrastructure purchase agreements"; a "$238B in commitments" figure attributed to Morgan Stanley appears in a Jul 9 2026 relay, which I take to be the Mar 31 total (date is my inference) | not captured | [M] Li, [Q1 2026 call](https://s21.q4cdn.com/399680738/files/doc_financials/2026/q1/META-Q1-2026-Earnings-Call-Transcript.pdf); $238B is [C] via ZeroHedge |
| Jun 30 2026 | $349.3B, "mostly related to third-party cloud deals, servers and network infrastructure" | $347B (see Conflicts) | [P] [Bloomberg, Jul 30 2026](https://news.bgov.com/artificial-intelligence/meta-reports-279-billion-in-future-data-center-leases-for-ai) |
| Sep 30 2026 | **$454.52B** (about $45.85B due in the rest of 2026, $121.41B in 2027), mostly third-party cloud capacity, servers and network, energy service agreements, Reality Labs hardware | **$355.73B**, commencing 2026–2036, terms 1–30 years (data centers, energy infrastructure, colocation, network) | [M] [Q3 2026 10-Q, Note 10](https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm) |
| Sep 30 2026 | Plus contingent obligation to buy up to $14.72B of cloud capacity over five years, reducible if the provider sells it to others | — | [M] same |

Owned vs rented share and cloud spend:
- Share of compute that is leased: **not published.** Li, Oct 21 2026: "I don't think we've specified the mix." [M] [Q3 2026 follow-up call](https://s21.q4cdn.com/399680738/files/content_files/META-Q3-2026-Follow-Up-Call-Transcript.pdf)
- Third-party cloud spend per quarter or year: **not published.** Meta only names it as a driver: "higher depreciation, cloud spend" (Q4 2025), "third party cloud spend" (Q1, Q2, Q3 2026). [M]
- Estimates: Epoch models Meta's cloud-rental run rate at end-2025 as median $1.06B/yr (0–$3.3B) and says the 2025 deals sum to roughly $7–8B/yr once fully ramped (CoreWeave ~$2.3B, Google ~$1.6B, Nebius ~$0.6B, Oracle if signed). [R] [Epoch methodology](https://epoch.ai/data/ai-chip-users-documentation/methodology)
- Meta on why it rents: "a lot of that CapEx is for capacity that doesn't come online until 2027 or beyond. So, we have been signing cloud deals to enable us to bring capacity online more quickly this year"; own data centers give "greater customization and efficiency". [M] Li, [Q4 2025 follow-up](https://s21.q4cdn.com/399680738/files/doc_financials/2025/q4/META-Q4-2025-Follow-Up-Call-Transcript.pdf). Cloud contracts are "multi-year contracts that will come online progressively over the course of 2026 and 2027, and the capacity will primarily support AI workloads." [M] Heaton, [Q1 2026 follow-up](https://s21.q4cdn.com/399680738/files/doc_financials/2026/q1/META-Q1-2026-Follow-Up-Call-Transcript.pdf)
- SemiAnalysis: "Most recent capacity additions come through third parties." [R] Jul 2 2026

The reverse direction (Meta as seller):
- "we're getting a lot of offers for compute at a significant premium over what we paid for it"; "there's a big opportunity obviously to sell compute as well", but "significantly higher margin on selling intelligence rather than selling compute directly"; "it would be foolish to basically just sell all of the compute". [M] Zuckerberg, [Q2 2026 call](https://s21.q4cdn.com/399680738/files/doc_financials/2026/q2/META-Q2-2026-Earnings-Call-Transcript.pdf), Jul 29 2026
- "we're really focused on using the compute for our own training and inference use cases first"; offers are "at multiples of what we paid"; "we don't have a more definitive timeline to share". [M] Li, [Q2 2026 follow-up](https://s21.q4cdn.com/399680738/files/doc_financials/2026/q2/META-Q2-2026-Follow-Up-Call-Transcript.pdf)
- Enterprise offerings "have the potential to take multiple forms... agentic tools, our API, or monetizing compute directly given outsized market demand." [M] Li, Q2 2026 call
- Model access already sold: Meta Model API (Muse Spark 1.1, public preview Jul 8 2026; pricing in earlier notes), Muse Spark on OpenRouter for US developers, enterprise opening "soon" [M] Q2 2026 call; Meta Enterprise Platform under CJ Desai, with API and Muse Code [M] Q3 2026 call.
- Anthropic: early talks to lease up to $10B of Meta compute over two years, proposed by Anthropic in June 2026, either side able to exit. [P] NYT, Jul 17 2026, via [TNW](https://thenextweb.com/news/anthropic-meta-10-billion-compute-deal-talks) and [SiliconANGLE](https://siliconangle.com/2026/07/17/anthropic-meta-reportedly-discussing-10b-data-center-leasing-deal/). No signing reported in anything I found. SemiAnalysis's rule of thumb for such deals: ~$50B of annual revenue per GW, so 200 MW ≈ $10B/yr. [R]
- Bloomberg (Jul 1 2026) cloud-business plan: in earlier notes. Revenue from selling compute or API: **not published.**

---

## Table 4. AI vendor token costs

| Item | Figure | Date | Source, tag |
|---|---|---|---|
| Meta's wording | Q2 2026: expense growth "primarily driven by increases in employee compensation, infrastructure costs, legal-related costs, and third-party AI token costs" | Jul 29 2026 | [M] Q2 2026 call |
| Meta's wording | Q3 2026: "primarily driven by legal-related costs, infrastructure costs, and third-party AI token costs" | Oct 21 2026 | [M] [Q3 2026 call](https://s21.q4cdn.com/399680738/files/content_files/META-Q3-2026-Earnings-Call-Transcript.pdf) |
| First appearance | Not in Q4 2025 or Q1 2026 remarks (Q1: "driven mainly by infrastructure costs and employee compensation") | — | [M] transcripts compared |
| Q2 10-Q | Cost increase attributed to compensation incl. severance, infrastructure incl. third-party cloud services, legal, and "third party AI token costs" | Jul 30 2026 | [C] [sec-api.io analysis](https://sec-api.io/insights/financial-analysis-of-meta-platforms-the-quarter-to-30-june-2026-against-the-fy2025-record) (snippet) |
| Dollar amount disclosed by Meta | **not published** | — | — |
| Anthropic (Claude, Claude Code) | Internal projection of up to $10B a year at one point in 2026; after cuts still "hundreds of millions of dollars a month" | Aug 27 2026 | [P] NYT via [TNW](https://thenextweb.com/news/meta-anthropic-10bn-spending-projection); both companies declined comment |
| Internal AI usage, all vendors | On track for "billions" in 2026; memo to ~6,000 staff flags "exponential increase" | Jun 2026 | [P] The Information via [The Decoder, Jun 13 2026](https://the-decoder.com/meta-shifts-from-tokenmaxxing-to-token-managing-as-internal-ai-costs-reportedly-hit-billions/) |
| Token volume | 60.2 trillion tokens in 30 days (later 73.7 trillion) on the internal "Claudeonomics" leaderboard, since removed | early 2026 | [P] The Information via [Contrary Research, Apr 11 2026](https://research.contrary.com/report/metas-claude-problem); [Fortune, Apr 9 2026](https://fortune.com/2026/04/09/meta-killed-employee-ai-token-dashboard/) (snippet) |
| Per-employee | ~$50,000 per employee per year at list prices | Feb 2026 | [R] SemiAnalysis estimate, relayed by [Crypto Briefing](https://cryptobriefing.com/meta-50000-per-employee-ai-tokens/) (low reliability relay) |
| Curbs | From late June 2026 Meta restricted Claude Code and OpenAI Codex; Claude Code users ~60,000 → ~30,000; staff steered to MetaCode / Muse Code | Oct 5 2026 | [C] [Crypto Briefing](https://cryptobriefing.com/meta-reportedly-halves-claude-users/), original outlet not named |
| Microsoft Azure Foundry (resold OpenAI and other models, used to evaluate Meta's own models) | "hundreds of millions of dollars a year"; "trillions of tokens" a week | Aug 20 2026 | [P] Bloomberg via [TNW](https://thenextweb.com/news/meta-microsoft-azure-foundry-ai-model-spending); single anonymous source |
| OpenAI direct, Google Gemini | **not published**; no report found | — | — |
| Midjourney licence (Aug 22 2025) | terms undisclosed | — | [P] [TechCrunch](https://techcrunch.com/2025/08/22/meta-partners-with-midjourney-on-ai-image-and-video-models) (snippet) |
| Scale AI | ~$14B investment (2025); not a token cost | — | [P] TechCrunch (snippet) |
| Data vendors (Surge, Mercor etc.) | **not found** | — | — |
| Offsetting trend | Moving content-understanding to first-party Muse models cut per-unit cost >80% | Oct 21 2026 | [M] earlier notes |

---

## Table 5. Allocation statements

| Date | Speaker | Statement | Tag, source |
|---|---|---|---|
| Feb 2024 | Li | Basically all AI capacity was going to ads, feeds and Reels | [M] (snippet, older) |
| Q1 2025 call | Li | "the majority of overall CapEx" supports the core business | [M] quoted in [SemiAnalysis Jul 2025](https://newsletter.semianalysis.com/p/meta-superintelligence-leadership-compute-talent-and-data) |
| Mid-2025 | analyst remarks | 50–60% of Meta's GPUs on recommenders | [R] cited in Epoch methodology |
| 2025 | SemiAnalysis | Roughly half of Meta's 2025 compute additions attributed to MSL | [R] cited in Epoch methodology |
| End-2024 / end-2025 | Epoch | Frontier-lab share of Meta's operational fleet: median 45% (25–80%) at end-2024; 52% (33–81%) at end-2025; Epoch calls the input "pretty rough". MSL compute end-2025: 996k H100e (606k–1.64M), vs 248k at end-2024 | [R] [Epoch AI Chip Users](https://epoch.ai/data/ai-chip-users) |
| Jan 28 2026 | Li | "we do continue to be capacity constrained... demands for compute resources across the company have increased even faster than our supply"; "likely still be constrained through much of 2026 until additional capacity from our own facilities comes online later in the year" | [M] [Q4 2025 call](https://s21.q4cdn.com/399680738/files/doc_financials/2025/q4/META-Q4-2025-Earnings-Call-Transcript.pdf) |
| Jan 28 2026 | Li | 2026 capex growth "driven by increased investment to support our Meta Superintelligence Labs efforts and core business"; MTIA extended in Q1 2026 to core ranking and recommendation training "in addition to the inference workloads it currently runs"; Andromeda now runs on Nvidia, AMD and MTIA; GPUs used to train GEM doubled in Q4 | [M] same |
| Mar 4 2026 | Li (Morgan Stanley TMT) | LLM architectures "not a big part" of core ranking yet; compute is the limiter; capacity thought adequate two years earlier proved badly short; much new build not online until 2027 or later; servers housed in tents | [P] [Digiday](https://digiday.com/media/not-a-big-part-of-the-work-metas-llm-bet-has-yet-to-touch-its-core-ads-business/) (snippet; no transcript found) |
| Apr 29 2026 | Li | Investments "will support our training needs for future models, and most importantly, provide us the inference capacity necessary to deliver personal and business agents to billions of people" | [M] Q1 2026 call |
| Apr 29 2026 | Li | "we have continued to underestimate our compute needs" | [M] Q1 2026 call |
| Jul 2 2026 | SemiAnalysis | "the bulk of incremental capacity still goes to Meta Superintelligence Labs"; Meta aims to scale ads recsys complexity >10x | [R] [SemiAnalysis](https://newsletter.semianalysis.com/p/meta-compute-everyone-wants-to-be) |
| Jul 9 2026 | SemiAnalysis | "a meaningful portion of this compute will be used for recommendation systems (RecSys) and generative ads"; no percentage | [R] [SemiAnalysis](https://newsletter.semianalysis.com/p/the-future-of-meta-superintelligence) |
| Jul 29 2026 | Zuckerberg | "a substantial amount of the compute goes towards training models to be a leading lab... the rest of it goes towards a set of different products and revenue opportunities" (core business, consumer products, API, business agents, developer tools) | [M] Q2 2026 call |
| Jul 29 2026 | Li | "we are today, and expect to be in the sort of foreseeable future, supply constrained, and that really includes our core business, too"; plans "geared towards maximizing 2026 and 2027 capacity"; "near term capacity is more valuable than long term capacity"; "industry capacity is going to remain tight" | [M] Q2 2026 call |
| Oct 21 2026 | Zuckerberg | "since training is a large fixed cost... we want to serve as much high-margin inference demand as possible"; "we have not yet found the limit of how effectively we can apply compute to accelerating our own core business"; Muse not launched globally because it is compute-intensive | [M] Q3 2026 call |
| Oct 21 2026 | Li | "Our current capacity and what is scheduled to come online gives us the flexibility to allocate resources across model training, core business growth, and the development and support of new products." | [M] Q3 2026 call |
| Oct 21 2026 | Li | Landscape "remains pretty constrained"; infrastructure built "with fungibility in mind. So we can flex our capacity where we think that it will be put to best use"; pre-training depends on large clusters, post-training runs "on smaller clusters" | [M] Q3 2026 follow-up call |

Not published by anyone: a numeric generative-AI vs ranking split for 2026 or a forecast for 2027; training vs inference split; share of compute serving Muse / Meta AI; MTIA's share of ranking and recommendation inference.

---

## Table 6. Capex, depreciation, expense guidance

Capex = "capital expenditures, including principal payments on finance leases", $B.

| Quarter | Capex | Source, tag |
|---|---|---|
| Q1 2024 | 6.72 | [M] Meta release; individual quarter from memory of the release, sum check below |
| Q2 2024 | 8.47 | [M] via Nasdaq copy of release (snippet) |
| Q3 2024 | 9.20 | [M] as Q1 2024 |
| Q4 2024 | 14.84 (FY 2024: 39.23) | [M] [Q4 2024 release](https://investor.atmeta.com/investor-news/press-release-details/2025/Meta-Reports-Fourth-Quarter-and-Full-Year-2024-Results/default.aspx) (snippet). Check: 39.23 − 14.84 − 8.47 = 15.92 = 6.72 + 9.20 [calc] |
| Q1 2025 | 13.69 | [M] [Q1 2025 release](https://investor.atmeta.com/investor-news/press-release-details/2025/Meta-Reports-First-Quarter-2025-Results/default.aspx) (snippet) |
| Q2 2025 | 17.01 | [M] [Q2 2025 release](https://investor.atmeta.com/investor-news/press-release-details/2025/Meta-Reports-Second-Quarter-2025-Results/default.aspx) (snippet) |
| Q3 2025 | 19.37 | [C] secondary (snippet); consistent with 10-Q nine-month figure: 48.31 + 1.77 = 50.08 = 13.69 + 17.01 + 19.37 [calc] |
| Q4 2025 | 22.14 (FY 2025: 72.22) | [M] "$22.1 billion", Q4 2025 call; FY from earlier notes |
| Q1 2026 | 19.84 | [M] "$19.8 billion", Q1 2026 call |
| Q2 2026 | 31.08 | [M] "$31.1 billion", Q2 2026 call |
| Q3 2026 | 34.91 | [M] Q3 2026 8-K (earlier notes); nine months 2026 = 83.06 + 2.77 = 85.82 per 10-Q [calc] |
| Q4 2026 implied | 49.2–59.2 | [calc] from $135–145B guidance less 85.82 |

Guidance and outlook:

| Item | Value | Source, tag |
|---|---|---|
| 2026 capex guidance path | $115–135B (Jan 28) → $125–145B (Apr 29; "higher component pricing... and, to a lesser extent, additional data center costs to support future year capacity"; Zuckerberg: "Most of that is due to higher component costs, particularly memory pricing") → $130–145B (Jul 29) → $135–145B (Oct 21) | [M] the four call transcripts |
| 2026 total expenses guidance | $162–169B (Jan, Apr) → $165–169B (Jul, adds $2.4B legal) → $175–179B (Oct, includes $9.9B legal charge) | [M] call transcripts |
| Quarterly total expenses | Q4 2025 $35.1B (+40%); Q1 2026 $33.4B (+35%); Q2 2026 $42.0B (+55%); Q3 2026 $51.6B (+68%) | [M] call transcripts |
| 2026 expense drivers | "The majority of expense growth will be driven by infrastructure costs, which includes third party cloud spend, higher depreciation, and higher infrastructure operating expenses" | [M] Q4 2025 call |
| "Notably larger" | Said in Oct 2025 about **2026**: "capital expenditures dollar growth will be notably larger in 2026 than 2025"; total expenses to grow "at a significantly faster percentage rate in 2026" | [M] Q3 2025 release (snippet). Not said about 2027 |
| 2027 official | No capex or expense number. "we expect to continue investing aggressively"; "we are quite early in developing our budget and capacity plans for next year"; guidance due on the Q4 call. Plans "geared towards maximizing 2026 and 2027 capacity"; 2028+ kept flexible ("land and power", server decisions later). Li also: "We expect that our capacity needs will continue to grow until next year" | [M] Q2 and Q3 2026 calls and follow-ups |
| 2027 total expense guidance | **not published** | — |
| Depreciation of property and equipment | Q3 2026 $6.81B vs $4.76B in Q3 2025 (+43% [calc]); nine months $18.49B vs $12.88B (+44% [calc]); total D&A nine months $19.51B vs $13.21B | [M] [Q3 2026 10-Q](https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm) |
| Depreciation forecast | Rising from ~9% to ~19% of revenue by FY2028 | [R] Morgan Stanley, relayed by [ZeroHedge](https://zerohedge.com/markets/meta-slides-leaked-memo-shows-ai-capacity-doubling-14-gigawatts) (low reliability relay) |
| Cash and debt | Q3 2026 free cash flow −$2.1B; cash $82.4B; debt $83.7B | [M] Q3 2026 call |
| Analyst 2027 capex | Consensus ~$210B; JPMorgan $255B; Wells Fargo $250B (needing $60–80B extra financing); Wedbush $249B (from $210B) | [R] via [TIKR, Nov 30 2026](https://www.tikr.com/blog/jpmorgan-sees-metas-2027-capex-hitting-255-billion-up-78-thats-a-big-problem-for-its-free-cash-flow); [Blockspace](https://blockspace.media/short/wells-fargo-cuts-meta-price-target-after-q3-earnings-expects-250b-capex-in-2027/) (snippet); [Webull](https://www.webull.com/news/15793566577601536) (snippet) |
| Analyst 2027 FCF | Consensus about −$49B, still negative in 2028 | [R] via TIKR |
| SemiAnalysis | "Capex in 2027 will be shockingly high." | [R] Jul 2 2026 |
| Cost per GW | 2026 capex ÷ 7 GW ≈ $20B/GW vs $50–60B/GW rule of thumb; gap attributed to leases and rented compute off the capex line | [C] ZeroHedge arithmetic |

---

## Inferences (mine; not published figures)

- The memo's 7 GW (2026) and 14 GW (2027) cannot be reconciled with Epoch's 2.5–3.2 GW of IT power at tracked sites unless the memo counts something broader: rented cloud capacity (SemiAnalysis: >5 GW contracted in H1 2026), non-AI data centers, facility rather than IT power, or contracted rather than energized capacity. If the Zawya version (2.5 GW added in H2) is right, 7 GW reads as a year-end installed base (≈3.5 GW at end-2025 + 1 + 2.5). If The Star's version (5.5 GW) is right, 7 GW reads more like capacity added during 2026. The source does not say.
- Rough ceiling conversion, for orientation only: 7 GW of IT power filled entirely with GB300 at Epoch's density would be about 8M H100e (≈3.2M B300e); 14 GW half B300 and half Rubin would be about 26M H100e. Real figures would be lower because the fleet includes CPUs, older GPUs, MTIA and facility overhead. No source publishes this.
- Zuckerberg's ">1.3M GPUs" target for end-2025 and Epoch's ~1.5M owned Nvidia+AMD units (about 74% operational, so ~1.1M running) are broadly consistent.
- Epoch's site models assign GB300 to conventional Meta data centers by assumption. Those sites also run CPUs, MTIA and AMD, so the per-site H100e figures are best read as "if this power were all GB300".
- The 10-Q's $14.72B contingent cloud obligation, "reduced if the provider sells that capacity to other customers", matches the reported structure of the Nebius deal's optional ~$15B tranche. The filing does not name the provider.
- "Third-party AI token costs" first appears as a named expense driver in Q2 2026, the same quarter the press reported Anthropic spend peaking and Meta imposing caps. At "hundreds of millions of dollars a month" the Anthropic line alone would be several billion dollars annualized, i.e. roughly 1–4% of 2026 total expenses of $175–179B if "hundreds of millions" means $200–600M a month [calc]. Meta has not quantified it.
- Meta's stated ordering of uses in 2026: model training first ("substantial amount"), then core ranking/ads, then new products and enterprise; external compute sales only after internal needs. No percentages exist in primary sources; the only numeric splits are Epoch's (about half to the frontier lab, 33–81% interval) and the analyst remarks Epoch cites.
- "Iris", the chip the Reuters memo says enters production in September 2026, is probably MTIA 400 (MTIA 300 was already in production in March 2026; MTIA 450 is reported under a different codename). Reuters does not give the technical name.

---

## Conflicts

1. **Reuters memo, H2 2026 additions.** The Star's copy says Meta forecasts adding "another 5.5 gigawatts by the end of the year"; Zawya's copy of the same Reuters story says 2.5 GW. Both say 1 GW added in H1, 7 GW for 2026 and 14 GW for 2027. I could not open reuters.com to settle it.
2. **Memo GW vs observed GW.** 7 GW (memo, 2026) vs Epoch's 2.54 GW IT now and ~3.2 GW by end-2026 at tracked sites, and vs Meta's own "roughly 1 GW in 2026" for Prometheus. Different bases; see Inferences.
3. **Prometheus size.** Meta: ~1 GW in 2026. Epoch: 676 MW IT (878 MW facility) at Nov 30 2026, 1,022 MW IT only by mid-2028. SemiAnalysis: plan grown to >3 GW across six campuses. Epoch's own files disagree on chip count: the chip-quantities file still lists 166,015 B300 at Nov 30 2026 while its 770k H100e implies ~305k.
4. **Hyperion timing.** SemiAnalysis (Jul 2025): largest campus by end-2027; SemiAnalysis (Jul 2026): 1.5 GW under construction. Epoch: zero IT power until gas plants arrive, 1.1 GW at end-2028. Meta spokesperson: ~2 GW by 2030. An earlier Epoch page had 3.7M H100e by Jan 2028; the current page has 2.84M at end-2028.
5. **Leases not yet commenced at Jun 30 2026.** Bloomberg text says $347B; the article's URL slug and a third-party summary of the Q2 10-Q say ~$279B. Sep 30 2026 is firmly $355.73B from the 10-Q itself.
6. **MSL vs core share.** SemiAnalysis: bulk of incremental capacity to MSL (2026). Meta Q1 2025: majority of capex to core. Epoch: about half. Different years and different bases (incremental vs installed, capex vs compute).
7. **2025 capex.** $72.22B including finance-lease principal (Meta's headline definition) vs $69.7B purchases of property and equipment only (TIKR).
8. **Rubin vs Blackwell ratio.** Epoch 3.5x per chip (8-bit ops; B200 = B300); Nvidia 5x inference / 3.5x training (baseline GB200 or GB300 depending on outlet); SemiAnalysis measured ~1.8–2.0x per MW and per dollar, ~3x per GPU; MLPerf training up to 2x.
9. **AMD share.** Omdia: 173k MI300 bought in 2024; Epoch: 127k MI300X owned at end-2024.
10. **Anthropic spend.** "$10B a year" is an internal projection at peak, not actual spend; actual run-rate after cuts is "hundreds of millions a month" (NYT). User counts (60k → 30k) come from an unnamed-source aggregator.
11. Earlier notes already flag the S&P "$165–169B capex" error (that range is the July total-expense guidance, confirmed in the Q2 transcript).

## Not found (searched, nothing published or nothing retrievable)

- Any Meta-stated fleet count after January 2025; any Meta-stated total GW online in 2026; Meta confirmation of the 7 GW / 14 GW memo.
- Accelerator counts by type for end-2026 or end-2027 (GB300, Rubin, MI450, MTIA generations, TPU). Epoch's by-type data stops at Q1 2026 (Nvidia only) and excludes MTIA and TPUs.
- Omdia or TrendForce buyer-level shipment estimates for 2025 or 2026. Found only Omdia 2024 and TrendForce's market-level 2026 mix (Blackwell 71%, Rubin 22%, Hopper 7% of Nvidia high-end shipments; ASIC servers 27.8% of AI servers; a bulletin headline that "Meta's in-house chip delays boost GPU demand") — [R] [TrendForce, Apr 8 2026](https://www.trendforce.com/presscenter/news/20260408-13003.html) (snippet).
- Any estimate in "B300 equivalents" or "GB300 equivalents"; no source uses that unit. Ratios are given above.
- New Street or Bernstein compute or capex estimates for Meta; Morgan Stanley figures seen only through a low-reliability relay.
- SemiAnalysis numeric GW-by-year and accelerator forecasts for Meta (behind paywall; only the free text is quoted).
- Third-party cloud spend in dollars per quarter or year; share of compute leased; dollar value or start dates of the Crusoe and QTS Iowa contracts; whether the Oracle, Crux/TPU or Anthropic-as-customer deals were signed.
- Dollar amount of third-party AI token costs from Meta; MD&A text of the Q3 2026 10-Q (the fetch returned only the financial-statement notes); OpenAI-direct, Gemini, Midjourney and data-vendor payments.
- Numeric split of compute between generative AI and ranking, training and inference, MSL's share for 2026–2027, Muse / Meta AI serving share, MTIA share of ranking inference.
- Official 2027 capex or total-expense guidance (expected on the Q4 2026 call, late January 2027).
- Kansas City and Lebanon MW online dates beyond Meta's one-line statements; El Paso phases before 2028.
- Any compute news dated December 2026 other than the Dec 2 Bloomberg TPU report.

## Source reliability flags

- **Low reliability, used only as relays:** ZeroHedge, Crypto Briefing, tech-insider.org, aiweekly, fourweekmba (403 on fetch; figure from snippet), Blockspace, Webull.
- **Snippet-only (page not opened):** Digiday (Li, Mar 4 2026), Fortune token dashboard, Bloomberg Nebius/Oracle articles, TechRadar Google Cloud, Meta Lebanon and Kansas City posts, Meta AWS post, Constellation coverage, Q1–Q3 2025 and Q4 2024 Meta releases, TrendForce, Omdia 2024 coverage, Nomura ASIC estimate, sec-api.io.
- **Model-based estimates with wide error bars:** all Epoch figures (90% intervals shown where given; site-level chip types are assumptions); Epoch itself calls the MSL-share input "vibe-sy".
- **Anonymous-source press:** Reuters memo, NYT Anthropic spend and compute talks, The Information token figures, Bloomberg Crusoe / Azure Foundry / TPU-Crux reports. Meta declined comment in each case.
