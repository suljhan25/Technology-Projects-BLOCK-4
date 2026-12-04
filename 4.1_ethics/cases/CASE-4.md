# Group Report — Industry Case Analysis

> Fill in every section. Be precise, cite where relevant, and keep it concise.

## 0) Group & Roles
- Group members: `Suljhan Sapkota`, `Nabin Yadav`, `Raman Yadav`
- Roles (first half → second half):  
  - Research Lead: `Suljhan` → `Nabin`  
  - Discussion Lead: `Nabin` → `Raman`  
  - Scribe & Synthesiser:` Raman` → `Suljhan`

## 1) Case Summary (≤150 words)
- **Case title:** `Autonomous Mobile Robot (AMR) Safety Malfunctions and Holiday Throughput Pressures at MegaStore`
- **One-sentence summary:**
- `After three AMR malfunctions in two months—including a robot unexpectedly accelerating to within one metre of a worker—MegaStore must balance peak holiday delivery demands against UK workplace safety laws, skipped firmware updates, and growing worker fear.`
- **Key context & facts (bullet points):**
  - `The incident: An AMR accelerated unexpectedly and stopped just one metre from a warehouse worker, marking the third malfunction in two months.`
 -`Root technical clue: Maintenance logs show robots regularly skip scheduled firmware updates because Wi-Fi/network congestion peaks during busy operational hours.`
 -`The conflict: Engineers argue multiple fail-safes keep risk low, while floor staff feel unsafe and management faces holiday pressure to maintain maximum shipping speed.`
 -`The decision: MegaStore must choose whether to pause parts of the fleet, trim operating hours for updates, invest in stronger monitoring, or redesign floor layouts to separate people from robots.`
  

## 2) Stakeholders
List primary and secondary stakeholders and their interests.
- **Primary:**
- `Warehouse Floor Workers: Directly exposed to physical collision hazards and psychological stress when sharing aisles with unpredictable machines.`
-`MegaStore Management & Operations Leaders: Accountable for both holiday fulfillment targets and legal health-and-safety compliance.`
-`Robotics & Maintenance Engineering Teams: Responsible for AMR reliability, firmware patching, network capacity, and fail-safe calibration.`
- **Secondary:**
- `Health & Safety Regulators (e.g., UK HSE): Enforce workplace machinery laws, risk assessments, and incident reporting rules.`
- `   Customers & Delivery Partners: Expect rapid holiday shipping and may experience minor delays if robot throughput is throttled.`
- `Wider Society & Labour Groups: Watch automated warehouses closely for signs that companies prioritise speed over worker safety and dignity.`

## 3) Issues Identified
- **Legal** (e.g., data protection, discrimination, safety, IP):  
  - `Failure to Maintain Safe Work Equipment (PUWER 1998 & Health and Safety at Work etc. Act 1974): Under the Provision and Use of Work Equipment Regulations 1998 (Regulations 5 and 6), employers must keep machinery in efficient working order and inspect it when conditions cause deterioration. Operating AMRs with skipped safety firmware after three malfunctions likely violates these duties.`
  - `Outdated Risk Assessments & Near-Miss Duties (Management of Health and Safety at Work Regulations 1999 / RIDDOR 2013): Under Regulation 3 of the 1999 Management Regulations, repeated near-misses require an immediate review of workplace risk assessments, alongside internal safety logging and checking whether severe machinery failures trigger RIDDOR reporting.`
- **Ethical** (e.g., fairness, autonomy, accountability, transparency):  
  - `Throughput Over Human Wellbeing: Continuing full-speed operations during the holiday rush despite three recent malfunctions subordinates worker physical safety to commercial convenience.`
  - `Over-Reliance on Fail-Safes vs. Worker Autonomy: Engineers treating fail-safes as a substitute for preventive maintenance ignores the lived experience of workers who cannot safely consent to unpredictable hazards on the shop floor.`
- **Social** (e.g., societal impact, accessibility, digital divide, public trust):  
  - `Erosion of Workplace Trust & Fear of Automation: When management dismisses floor workers' fears as "low risk," staff lose trust in safety reporting systems and view automation as an adversarial threat rather than a supportive tool.`
  - `Public Backlash Against Automated Warehouses: A preventable robot collision during peak holiday shopping would fuel broader public and media criticism of unsafe working conditions in automated logistics.`

## 4) Evidence from Sources
> Add brief notes + links. Prefer reputable sources (laws/regulations, ACM/IEEE codes, regulators, case law, academic articles, credible news).
- **Laws/Regulation:**  
  - `Provision and Use of Work Equipment Regulations 1998 (PUWER) – UK HSE Guidance & Approved Code of Practice (L22) — Requires employers to maintain work equipment in an efficient state and safe working order (Regulation 5) and carry out inspections whenever deterioration or exceptional circumstances risk safety (Regulation 6); running AMRs with skipped firmware patches after three malfunctions likely breaches these duties` 
 -`The Management of Health and Safety at Work Regulations 1999 (Regulation 3 – Risk Assessment) — Obliges UK employers to review and update workplace risk assessments whenever there is reason to suspect they are no longer valid or following repeated near-misses, while applying preventive controls rather than relying solely on emergency fail-safes  `
- **Professional codes (ACM/IEEE):**
  - `ACM Code of Ethics and Professional Conduct (Principle 1.2 – Avoid Harm & Principle 2.5 – Give Comprehensive and Thorough Evaluations of Computer Systems and Their Impacts, Including Analysis of Possible Risks) — Requires engineers to thoroughly assess system risks, avoid minimizing known technical vulnerabilities (such as skipped updates), and prioritize worker physical safety over operational convenience` 
   -`IEEE Global Initiative on Ethics of Autonomous and Intelligent Systems (Ethically Aligned Design – Safety and Beneficence Principle) — Directs robotics designers and operators to ensure autonomous machines operate predictably around humans, maintain verifiable software integrity, and include transparent monitoring and human-override safeguards`
- **Similar cases / precedents:**  
  - `ISO 3691-4:2023 (Industrial trucks — Safety requirements and verification — Part 4: Driverless industrial trucks and their systems) — International safety standard governing Autonomous Mobile Robots (AMRs) and Automated Guided Vehicles (AGVs) in warehouses, establishing strict requirements for speed limits, braking distances, hazard zones, and separation between mobile robots and human workers `
  -`US OSHA Warehouse Safety Enforcement Actions (Amazon Fulfillment Centres, 2022–2023) — Federal workplace safety investigations highlighted how high-speed automated warehouse workflows and pacing pressures expose floor workers to severe physical hazards when throughput targets outpace floor-level safety controls`
- **Academic or news articles:**  
  - `Haney, J. M., & Liang, C.-J. (2024) – A Literature Review on Safety Perception and Trust During Human-Robot Interaction with Autonomous Mobile Robots That Apply to Industrial Environments (IISE Transactions on Occupational Ergonomics and Human Factors / NIOSH CDC Stacks) — Demonstrates that unpredictable AMR speed, trajectory changes, and close human-robot proximity sharply increase worker fear and erode trust in industrial setting`
  - `OnLabor / Harvard Law School (2022) – Amazon’s Approach to Robotics Is Seriously Injuring Warehouse Workers — Examines how integrating warehouse robotics without redesigning human workflows and pacing pressures creates preventable worker injury risks and workplace stress`

## 5) Analysis & Trade-offs
Address:
- Where does existing law provide clarity or constraints?  
- What ethical tensions remain after legal compliance?  
- Short- and long-term social consequences?

**Your analysis (8–12 bullet points):**
- `Clear legal duty on maintenance and risk review: Under UK workplace safety law—specifically the Provision and Use of Work Equipment Regulations 1998 (PUWER) and the Management of Health and Safety at Work Regulations 1999—MegaStore must keep work equipment in safe working order and immediately review its risk assessment after repeated near-misses. Operating AMRs with skipped firmware updates after three malfunctions in two months likely breaches these legal obligations.`
- `Legal constraint against relying solely on manufacturer compliance: Even if the AMRs carry valid UKCA/CE conformity markings or meet ISO 3691-4 design specs, legal responsibility for safe day-to-day operation stays with MegaStore as the site employer—covering actual warehouse conditions like network congestion, aisle layouts, and pedestrian traffic.`
- `Legal grey area around software updates and acceptable risk: While UK HSE guidance clarifies that AI and autonomous systems require risk assessments and cybersecurity/software controls, statutory regulations do not specify exact patch deadlines or stopping-buffer distances. That leaves management and engineers room to argue over what counts as "reasonably practicable" during peak holiday demand.`
- `Efficiency versus human wellbeing after bare compliance: Even if MegaStore updates its paperwork and keeps existing fail-safes active, an ethical tension remains between maximizing holiday delivery throughput and protecting workers from daily physical and psychological stress on the warehouse floor.`
- `Fail-safe reliance versus preventive care: Engineers point out that the robot stopped one metre away, proving its emergency brake worked; however, relying on last-second fail-safes rather than fixing root software and network flaws treats workers as test subjects for emergency stops.`
- `Worker autonomy and voice in safety decisions: Floor workers cannot realistically walk away from shared aisles without risking their jobs, making it ethically unfair for management and engineers to dismiss their safety fears as "low risk" without giving them genuine input or stop-work authority.`
- `Resource trade-offs across options: Shutting down the entire fleet eliminates robot collision risks immediately, yet shifts heavy manual lifting back onto human staff and causes major holiday delays; targeted off-peak update windows paired with floor zoning balance safety and delivery speed more effectively.`
- `Short-term social consequence: Leaving erratic robots running in shared aisles fuels immediate anxiety, lowers morale during the busiest season of the year, and discourages workers from reporting near-misses if they feel leadership ignores safety logs.`
- `Long-term social consequence: If a preventable collision occurs—or if companies routinely prioritize seasonal speed over safe human-robot design—public trust in warehouse automation erodes, hardening worker opposition to new technologies and inviting stricter regulatory intervention.`

## 6) Recommendation (4–6 bullets)
Each bullet should name the issue and the action, with brief justification.

- **R1 —**`kipped firmware updates due to peak network congestion: Pause any AMR missing critical safety patches and schedule mandatory off-peak maintenance windows (such as overnight or shift handovers) with dedicated Wi-Fi bandwidth so updates complete reliably — keeping software current satisfies UK PUWER maintenance duties and prevents unexpected acceleration glitches` 
- **R2 —**` Outdated risk assessment and shared-aisle speed hazards: Conduct an immediate risk assessment review following the three recent malfunctions and cap AMR maximum speeds while widening protective stopping zones in shared aisles — aligning operating zones and braking distances with ISO 3691-4 and UK Management Regulations reduces collision energy and protects staff even if a sensor or drive fault occurs.`
- **R3 —** `Close human-robot proximity on the warehouse floor: Redesign warehouse traffic layouts using marked exclusion lanes, physical bollards, and dedicated pedestrian walkways to separate fast-moving AMR transit routes from human picking areas — physical segregation is the most reliable control for minimizing collision hazards without halting holiday fulfillment.`
- **R4 —** `Reactive safety monitoring and worker fear: Upgrade fleet telemetry to alert engineers automatically when a robot misses an update or logs an acceleration anomaly, and grant floor workers penalty-free stop-work authority to pause erratic units — proactive monitoring catches faults before near-misses happen while restoring worker trust and voice on the shop floor.`
- *(optional)* **R5 —** 
- *(optional)* **R6 —** 

## 7) Implementation Notes (optional, ≤120 words)
- Risks, mitigations, and any monitoring/assurance you propose.
- `Risks: Pausing unpatched AMRs and capping shared-aisle speeds can slow holiday order picking, while floor staff may hesitate to use stop-work buttons if daily picking quotas stay unchanged.`
-`Mitigations: Stagger firmware updates across rolling overnight batches so most of the fleet stays active, install dedicated warehouse Wi-Fi channels for maintenance traffic, and temporarily adjust picking targets in zoned aisles while staff adapt to separated walkways.`
-`Monitoring & assurance: Track fleet patch compliance daily via automated dashboards, review every near-miss and anomaly log weekly with the site safety officer and worker representatives, and audit physical lane markings and speed caps monthly against ISO 3691-4 and UK HSE standards.`

## 8) Team Reflection (≤120 words)
- What worked in collaboration and where you’d improve.
-`What worked in collaboration: Linking the engineering logs (skipped firmware updates during peak Wi-Fi congestion) directly to UK workplace safety duties (PUWER 1998 and Management Regulations 1999) helped us move past a binary "shut down versus ignore" debate, leading to practical controls like staggered overnight patching, speed caps, and physical floor zoning.`
-`Where we’d improve: We initially leaned too heavily on technical fixes—such as telemetry dashboards and fail-safe buffers—before considering how daily holiday picking quotas pressure floor workers into ignoring hazards; bringing worker representation and quota adjustments into our analysis earlier would have strengthened our recommendations.`
---

### References
-`UK Parliament. (1998). The Provision and Use of Work Equipment Regulations 1998 (SI 1998/2306), Regulations 5 & 6. `
-`Health and Safety Executive (HSE). (2023). Provision and Use of Work Equipment Regulations 1998 (PUWER).`
-`UK Parliament. (1999). The Management of Health and Safety at Work Regulations 1999 (SI 1999/3242), Regulation 3 (Risk assessment).`
-`Association for Computing Machinery (ACM). (2018). ACM Code of Ethics and Professional Conduct (Principles 1.2 & 2.5).`
-`Institute of Electrical and Electronics Engineers (IEEE). (2019). Ethically Aligned Design: A Vision for Prioritizing Human Well-being with Autonomous and Intelligent Systems (First Edition). `
-`International Organization for Standardization (ISO). (2023). ISO 3691-4:2023 — Industrial trucks — Safety requirements and verification — Part 4: Driverless industrial trucks and their systems. `
-`Gmini`
