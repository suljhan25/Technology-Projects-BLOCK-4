# Group Report — Industry Case Analysis

> Fill in every section. Be precise, cite where relevant, and keep it concise.

## 1) Group & Roles
- Group members: `Suljhan Sapkota`, `Raman  Yadav`, `Nabin Yadav`
- Roles (first half → second half):  
  - Research Lead: `Suljhan` → `Raman `  
  - Discussion Lead: `Raman` → `Nabin`  
  - Scribe & Synthesiser: `Nabin` → `Suljhan`

## 2) Case Summary (≤150 words)
- **Case title:** `**AI Hiring and Age Bias at BrightHire**`
- - List primary and secondary stakeholders and their interests
- **One-sentence summary:*BrightHire Ltd. used an AI tool to filter job applications, only to discover it was unfairly pushing aside older workers and career changers because it copied the company's past hiring habits.*  
- **Key context & facts (bullet points):**
  - Switching to remote work doubled job applications, so BrightHire brought in an AI tool to help recruiters screen CVs faster.This is the reason why they used it.
  - The AI learned from 10 years of past hires mostly younger graduates from a few select universities and started penalizing anyone who didn't fit that mold.Itis wrong here.
  - Over three hiring rounds, HR noticed applicants aged 45 and older were getting lower scores, and a rejected candidate filed a formal complaint. Where HR found the fault.
  - BrightHire must now decide whether to turn off the AI, keep using it with closer human checks, retrain it on fairer data, or try a completely different way to hire.Step to be needed faster.
-
##2) - Stakeholders
    Primary**`Job Applicants`
  - Secondary*`existing BrightHire Employees & Hiring Managers`
  -` BrightHire Clients`
  - `UK Regulators & Legal Bodies`
## 3) Issues Identified
- **Legal** (e.g., data protection, discrimination, safety, IP):
-  Under the UK Equality Act 2010, using a system that disproportionately screens out applicants aged 45+ is unlawful unless justified as a proportionate way to meet a legitimate business goal saving recruiter time does not qualify.(Indirect Age Discrimination)  
- : Under UK GDPR (Article 22), job applicants have the right not to be rejected solely by automated profiling without transparency, meaningful human review, and a way to challenge the decision.(Automated Decision-Making & Data Rights)
  - 
- **Ethical** (e.g., fairness, autonomy, accountability, transparency):  
- By learning from 10 years of past hires, the AI mistook old human habits for actual job ability, unfairly penalizing career changers and graduates from less-favored universities.(Fairness & Bias)
-  Applicants were judged by a "black box" system without knowing why they were ranked lower, blurring who is responsible when the software gets it wrong—BrightHire or the tech vendor.(Transparency & Accountability)
  -
- **Social** (e.g., societal impact, accessibility, digital divide, public trust):  
  -  Automated barriers like this make it harder for older professionals and career changers to re-enter or move up in the tech industry, reinforcing wider workplace inequality.(Exclusion of Older & Non-Traditional Workers)
  -Relying on biased hiring tools damages BrightHire's reputation as a fair employer and fuels public skepticism toward AI being used in everyday life decisions.( Loss of Public Trust)

## 4) Evidence from Sources
> Add brief notes + links. Prefer reputable sources (laws/regulations, ACM/IEEE codes, regulators, case law, academic articles, credible news).
- **Laws/Regulation:**  
  - UK Equality Act 2010 (Section 19 Indirect Discrimination): Prohibits applying a neutral-looking criterion or practice (such as an AI scoring model) that puts people with a protected characteristic including age at a particular disadvantage, unless the employer proves it is a proportionate means of achieving a legitimate aim.

  - UK GDPR (Article 22 / Articles 22A 22D via the Data (Use and Access) Act 2025) & ICO Guidance: Restricts solely automated decisions and profiling that have a "similarly significant effect" on individuals expressly including e-recruiting practices without meaningful human involvement requiring transparency, regular bias checks, and a clear route for candidates to request human review.
- **Professional codes (ACM/IEEE):**  
  - ACM Code of Ethics and Professional Conduct (Principle 1.4  Be fair and take action not to discriminate): Directs computing professionals to foster fair participation for all people, explicitly prohibiting prejudicial discrimination on the basis of age and requiring avenues to redress grievances (ACM Code of Ethics).

  - IEEE 7003-2024 (Standard for Algorithmic Bias Considerations) & Ethically Aligned Design: Establishes lifecycle governance methodologies for organizations and vendors to audit training data, detect proxy variables, and prevent unintended discriminatory harm in autonomous and intelligent systems (IEEE Standards Association).
- **Similar cases / precedents:**  
  - Homer v Chief Constable of West Yorkshire Police [2012] UKSC 15: Landmark UK Supreme Court ruling confirming that seemingly neutral credential or career-path requirements that disproportionately disadvantage older workers constitute unlawful indirect age discrimination unless objectively justified
  - Amazon’s AI Recruiting Tool (2018): Amazon scrapped an internal CV-screening algorithm trained on 10 years of historical resumes after discovering it penalized candidates whose profiles differed from its historic male-dominated tech hires demonstrating how historical hiring data codifies past bias.
- **Academic or news articles:**  
  - IEEE Computer Society  Human AI Collaboration Ethics (Harris, 2024/2025): Examines how AI hiring tools introduce age bias through historical training data, graduation-year proxies, and generational CV keyword differences, evaluating human-in-the-loop and fairness toolkit interventions (IEEE Computer Society).
  - Barocas & Selbst (2016)  Big Data's Disparate Impact (California Law Review): Foundational legal-technical paper explaining how machine learning models trained on historical employment records reproduce systemic discrimination through proxy variables (such as university prestige) even without explicit protected-attribute labels (California Law Review).

## 5) Analysis & Trade-offs
Address:
- Where does existing law provide clarity or constraints?  
- What ethical tensions remain after legal compliance?  
- Short- and long-term social consequences?

**Your analysis (8–12 bullet points):**
- Clear legal boundary on age bias: UK law (Equality Act 2010) makes it clear that an AI tool cannot unfairly screen out people aged 45+, and simply wanting to save recruiters' time is not a valid legal excuse.

- Clear rules on automated rejections: Under UK data protection rules (UK GDPR), BrightHire cannot let an algorithm reject candidates on its own without real human review and clear communication with applicants.

- Legal grey area around hidden clues: While the law clearly protects age, it does not directly cover university names or career gaps—making it harder to prove discrimination when the AI uses those details as hidden stand-ins for age.

- Shared blame with the software vendor: Even though an outside company built the tool, BrightHire is still legally responsible as the employer, creating friction between fixing the harm quickly and holding the vendor accountable.

- Speed vs. fairness: Even if BrightHire follows the letter of the law, leadership still faces a tough trade-off between handling twice as many remote applications quickly and giving every person a genuinely fair look.

- The trap of "human oversight": Keeping the AI and just telling recruiters to double-check its work rarely fixes the problem, because busy staff tend to trust the computer's ranking rather than question it.

- Past habits vs. future potential: Trying to retrain the AI on past hires creates an ethical catch-22: historical data only shows who BrightHire hired before, not how well older workers or career changers would actually perform.

- Openness vs. secrecy: Job seekers deserve to know why they were turned down, yet software vendors often hide how their algorithms work behind trade secrets.

- Short-term social impact: Right now, keeping the tool shuts qualified people out of jobs, hurts BrightHire's reputation, and puts HR staff in the uncomfortable position of defending an unfair system.

- Long-term social impact: Over time, tools like this quietly push older workers and career changers out of the tech industry altogether, leaving companies less diverse and making the public distrust AI.


## 6) Recommendation (4–6 bullets)
Each bullet should name the issue and the action, with brief justification.

- **R1 —* Indirect age & career-changer discrimination: Immediately suspend the AI resume-screening tool and manually re-review rejected applications from the past three cycles continuing to use a tool known to penalize applicants aged 45+ exposes BrightHire to direct legal liability under the UK Equality Act 2010 and harms qualified candidates.* 
- **R2 —*Reliance on biased historical CV data: Replace resume-matching AI with anonymous, skills-based work-sample tests scored against a clear rubric judging actual coding ability without names, ages, or university titles removes historical bias while still filtering high remote-application volumes efficiently.* 
- **R3 —*Lack of transparency and human review: Update privacy notices and introduce a mandatory human sign-off plus a clear appeals process for any automated screening step this satisfies UK GDPR Article 22 obligations and rebuilds trust with job applicants.* 
- **R4 —*Weak governance and vendor accountability: Conduct an independent algorithmic fairness audit and enforce strict anti-bias standards in vendor contracts ensuring third-party tools are tested for hidden proxy bias before deployment prevents future legal and reputational damage.* 
- *(optional)* **R5 —** 
- *(optional)* **R6 —** 

## 7) Implementation Notes (optional, ≤120 words)
- Risks, mitigations, and any monitoring/assurance you propose.
- Key Risks: Pausing the AI will cause a short-term spike in HR workload, while shifting to skills tests could slow down hiring and risk losing top candidates to faster competitors.

- Mitigations: Use temporary freelance recruiters to clear the immediate CV backlog, and keep new coding assessments brief (under 60 minutes) and clearly communicated so applicants stay engaged.

- Monitoring & Assurance: Track pass rates by age bracket and educational background every quarter to spot emerging bias early, log all human override decisions for UK GDPR compliance, and run an annual independent audit on any future recruitment software.
## 8) Team Reflection (≤120 words)
- What worked in collaboration and where you’d improve.
- What worked well: Breaking the analysis into legal, ethical, and social lenses helped us look past technical efficiency and see the real human impact on applicants. Combining UK legal frameworks with practical HR workflow changes also kept our recommendations realistic rather than purely theoretical.

- Where we would improve: Earlier in our review, we focused heavily on compliance risks before fully weighing how long manual screening would delay hiring. Next time, we would map out short-term HR capacity constraints and engage technical vendor details sooner to build an even smoother transition plan.
---

### References
UK Equality Act 2010 (Section 19)
UK GDPR Article 22 (ICO Guidance)
ACM Code of Ethics (Principle 1.4)
IEEE Std 7003-2024 (Algorithmic Bias)
Homer v Chief Constable of West Yorkshire Police [2012] UKSC 15
Amazon AI Recruiting Bias (Reuters, 2018)
Mobley v. Workday, Inc. (Forbes, 2026)
Barocas & Selbst (2016)  Big Data's Disparate Impact
Gemini
