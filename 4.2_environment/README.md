
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*
 - In 2025, Google maintained an industry-leading 1.09 Power Usage Effectiveness (PUE) and cut operational emissions by 2%, yet rapid AI expansion pushed its total electricity use to 43.6 TWh, its ambition-based emissions up 18% to 14.5 million tCO2e, and its water consumption up 34% to 10.9 billion gallons. Netflix reported 1,092,236tCO2e in total market-based emissions in 2025 (up from 1,037,226 tCO2e in 2024), with Scope 3 value-chain activities generating over 96% of its footprint and no public reporting on cloud-related water use.   For Google, the single most impactful improvement is publishing facility-level Water Usage Effectiveness (WUE) and peak-day summer water demand alongside native hourly carbon-aware scheduling in Google Cloud, allowing utilities and customers to avoid carbon-intensive and drought-stressed hours. For Netflix, the highest-leverage improvement is making carbon-aware time and region scheduling the default for non-urgent cloud video transcoding and analytics pipelines, cutting real-world grid emissions immediately with zero impact on viewer playback quality.

## 2) Case A — Data‑centre operator: <Google>

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*

- Example: "Scope 2 (location‑based) trend in region X …" (source)
- Example: "Water reporting / WUE (if published) …" (source)
 - Total electricity consumption: Google consumed 43,586,600 MWh (~43.6 TWh) of electricity across its global operations in 2025, with 43,476,000 MWh (99.75%) purchased from power grids and 110,600 MWh (0.25%) generated on-site.
 - Total GHG emissions (ambition-based): Google’s ambition-based carbon footprint reached 14.5 million tCO2e in 2025—an 18% year-over-year increase driven by AI infrastructure scaling faster than regional grids are decarbonizing.
 - Scope 1 & Scope 2 (LB vs. MB): Independently reviewed FY2025 figures show Scope 1 emissions of 86,100 tCO2e and Scope 2 emissions of 2,815,000 tCO2e  (market-based) versus 15,148,700 tCO2e  (location-based)—a 5.4x gap between contractual and physical grid accounting. Combined operational emissions (Scope 1 and market-based Scope 2) totalled 2,901,100 tCO2e , falling 2% year-over-year despite higher power demand.
 - Clean-power strategy & efficiency (PUE): Google signed contracts for over 12 GW of net-new clean energy in 2025 (its largest annual procurement to date) and integrated over 1 GW of demand-response capacity with U.S. utilities by early 2026. Its global data-centre fleet averaged a PUE of 1.09—using 83% less overhead energy for cooling and power distribution than the 1.54 industry average
 - Water consumption & replenishment: Google consumed 10.9 billion gallons (~41 billion litres) of water across data centres and offices in 2025, up 34% year-over-year. Through 165 watershed projects across 97 basins, it replenished roughly 7.7 billion gallons—about 78% of its 2025 freshwater consumption—toward a 2030 goal of 120% replenishment. While Google publishes per-facility water figures for individual U.S. and Canadian sites, it does not disclose a fleet-wide WUE score.
### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*
-Location-based (LB) accounting measures the actual physical carbon emissions gCO2e/kWh of the local power grid where electricity is consumed, whereas market-based (MB) accounting reflects emissions after applying contractual clean-energy purchases such as Power Purchase Agreements (PPAs) or Renewable Energy Certificates (RECs). Because buying a certificate on paper does not change which coal or gas power plants are running on the local grid at a given hour, LB is the right metric for engineering decisions—specifically choosing which cloud region and what time of day to run computing workloads. Google Cloud’s Carbon Footprint tool provides both hourly-derived location-based emissions and annual market-based emissions broken down by project, product, and region, allowing engineers to optimize workload placement using LB signals while sustainability teams use MB figures for annual reporting.

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*
- Siting data centres forces a direct trade-off between network latency and grid carbon intensity: latency-sensitive services often require facilities near major population hubs, yet once a site is built, operators have little control over the local grid’s power mix. As global data-centre electricity demand climbed to roughly 485 TWh in 2025—and is projected by the International Energy Agency (IEA) to roughly double to 950 TWh by 2030—grid connection bottlenecks are pushing some developers toward carbon-intensive on-site natural gas, whereas locating latency-tolerant workloads on cleaner grids can cut induced emissions by up to half. Cooling design creates a parallel energy-versus-water dilemma: evaporative cooling achieves the lowest electrical draw (best PUE) by evaporating up to 85% of withdrawn water—consuming roughly 1.0–1.3 million gallons per day for a 100 MW facility—while air, dry, or refrigerant-based chiller systems minimize on-site water use at the expense of higher electricity draw and higher location-based emissions on fossil-heavy grids. Because cooling intensity climbs sharply during extreme summer heatwaves, evaporative plants risk severe peak-day water spikes exactly when local watersheds face drought stress, whereas dry systems trigger heavy chiller loads right when regional power grids peak—underscoring why annual averages conceal acute local water and grid risks.

---

## 3) Case B — Digital platform: <Netflix>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*
- Total GHG emissions (location-based vs. market-based): In its 2025 Environmental, Social & Governance (ESG) Report (published June 2026), Netflix disclosed total location-based emissions of 1,373,907 tCO2e for FY2025 (up 21.7% from 1,129,124 tCO2e in 2024), and total market-based emissions of 1,092,236 tCO2e (up 5.3% from 1,037,226 tCO2e in 2024)
- Scope 1 (direct fuel): 38,379 tCO2e , down 24% from 50,488tCO2e in 2024.Scope 2 (purchased electricity): 41,284 tCO2e  on a location-based basis (up from 40,684tCO2e in 2024), versus 160 tCO2e  on a market-based basis (up from 0 tCO2e in 2024) due to clean-electricity matching.
- Scope 3 (value chain): 1,294,244 tCO2e location-based (94.2% of the LB total) and 1,053,697 tCO2e market-based (96.5% of the MB total).
- Emissions by business activity: Across Scopes 1–3 combined, corporate operations were Netflix’s largest emissions source in 2025, followed by content production and then streaming infrastructure; within direct operations (Scopes 1 and 2), content production remained the majority share.
- Science-based targets: Netflix holds Science Based Targets initiative (SBTi) validated 2030 targets (from a 2019 baseline) for a 46% absolute reduction in Scopes 1 and 2 emissions and a 55% intensity reduction in Scope 3 emissions per million USD of value added.
- Decarbonization, electricity matching, and assurance: By deploying electric vehicles, mobile batteries, and hydrogen-battery generators on productions, Netflix avoided over 400,000 gallons of fossil fuel in 2025. To match electricity and residual emissions, it retired 258,639 MWh of carbon-free Energy Attribute Certificates (EACs)—covering 82,888 tCO2e  across Scope 2 and Scope 3 data-centre electricity use (Open Connect and AWS)—alongside 1,087,936 metric tons of verified carbon credits. Ernst & Young (EY) provides limited assurance over both Netflix’s location-based and market-based 2020–2025 GHG inventories.  


### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*
 -Netflix’s infrastructure splits into two distinct workload layers across more than 191 billion annual viewing hours (~21.8 million average concurrent streams in 2025): latency-sensitive video delivery served by its custom Open Connect content delivery network—where ISP-embedded appliances sustain over 95% local traffic offload—and heavy back-end computing running on Amazon Web Services (AWS) for video transcoding, catalogue re-encoding, analytics, and recommendation systems. Research by the Carbon Trust and DIMPACT (funded by Netflix) estimates that one hour of European video-on-demand streaming emits roughly 55 gCO2e, with end-user viewing devices generating over 50% of emissions, networks around 10%, and data centres less than 1%. While live playback cannot be delayed without degrading user experience, Netflix’s back-end overnight video transcoding, catalogue re-encoding, and recommendation-model retraining are delay-tolerant batch workloads. A realistic way to cut physical location-based (LB) emissions at zero cost to Quality of Experience (QoE) is carbon-aware time- and location-shifting for these non-urgent AWS pipelines—deferring jobs into low-carbon local grid hours or routing them to clean-grid regions (just as Open Connect already schedules off-peak overnight cache fills). Industry benchmarks show that shifting a transcoding pipeline to a low-carbon regional grid can cut LB emissions by up to 50x, while carbon-aware batch scheduling alone reduces emissions by 18–25% with zero extra completion time—and over 50% when modest schedule slack is allowed—without affecting playback latency, buffering, or picture quality.

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*
 - Netflix does not operate first-party hyperscale data centres; instead, its video delivery relies on compact Open Connect Appliances inside third-party ISP facilities, while its back-end computing runs on Amazon Web Services (AWS). In its 2025 ESG Report, Netflix publishes no operational water consumption metrics, cooling-water dependencies, or cloud-attributed Water Usage Effectiveness (WUE) figures. Although AWS achieved a global average data-centre WUE of 0.12 L/kWh in 2025—roughly seven times more efficient than the 0.84 L/kWh industry withdrawal average—it still relies on evaporative cooling during extreme summer heat (such as 3.3% of the year in Northern Virginia in 2025), exposing Netflix’s indirect footprint to peak-day summer water spikes in water-stressed regions. To close this transparency gap, Netflix should request region-level water intensity data from AWS and report its estimated annual cloud-attributed water consumption (in litres), the share of back-end workloads executed in water-stressed basins, and peak-day summer cooling risk across its primary transcoding regions.
---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

- For the operator (Google): This year, Google should publish clear water efficiency scores (WUE) and peak summer water use for every data centre around the world, rather than only sharing combined regional numbers . This will help local towns and cloud customers see where water supplies are under the most pressure . Google Cloud should also add a built-in "green hours" setting to its computing tools (Cloud Batch and GKE) that uses its existing grid data to automatically run flexible tasks when local electricity is cleanest.

- For the platform (Netflix): This year, Netflix should run its behind-the-scenes work, like getting videos ready to stream, when local power is cleanest . This cuts pollution without hurting video quality for viewers. Netflix should also report how much water its cloud servers use next year .
---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. Google (2026). 2026 Environmental Report. https://sustainability.google/files/google-2026-environmental-report.pdf (Reports hub: https://sustainability.google/reports/)
2. Google Cloud (2025). Carbon Footprint Reporting Methodology. https://docs.cloud.google.com/carbon-footprint/docs/methodology
3.International Energy Agency — IEA (2025). Energy and AI: Energy Demand from AI. https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai
4.Netflix (2026). 2025 Environmental, Social & Governance (ESG) Report. https://s22.q4cdn.com/959853165/files/doc_downloads/2026/6/2025-Netflix-Environmental-Social-Governance-Report.pdf (ESG hub: https://ir.netflix.net/governance/ESG/default.aspx)
5.The Carbon Trust & DIMPACT (2021). Carbon Impact of Video Streaming. https://www.carbontrust.com/our-work-and-impact/guides-reports-and-tools/carbon-impact-of-video-streaming

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
