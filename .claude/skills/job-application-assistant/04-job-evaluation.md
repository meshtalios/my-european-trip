# Job Evaluation Framework

<!-- SETUP: Skill match areas and career goals are personalized by running /setup -->

## Scoring Dimensions

Evaluate each job posting against these five dimensions:

### 1. Technical Skills Match (0-100)
How well do the required/preferred skills align with the candidate's capabilities?

| Score | Meaning |
|-------|---------|
| 80-100 | Core requirements are primary skills |
| 60-79 | Most requirements match, 1-2 gaps that are learnable |
| 40-59 | Partial match, significant upskilling needed |
| 0-39 | Fundamental mismatch |

**Strong match areas:** Engineering management, LLM/AI/ML systems, platform governance, distributed systems, cross-functional leadership, RAG, ads infrastructure, cloud architecture, OKRs, roadmap development, Python/Java/Go, AWS — **and**: fraud mitigation, trust & safety platform design, identity verification, document review automation, risk-aware product delivery, regulatory/compliance engineering (GovTech, international expansion)
**Moderate match areas:** Go (used but not primary), data science/modeling (partners with DS teams; not a modeler himself), frontend development (full-stack background at Vicor, not recent)
**Weak match areas:** Deep ML research/modeling, pure frontend/mobile, roles without people management scope

### 2. Experience Match (0-100)
Does work history align with what they're looking for?

| Score | Meaning |
|-------|---------|
| 80-100 | Direct experience in the same domain and role type |
| 60-79 | Related experience, transferable skills clear |
| 40-59 | Adjacent experience, would need to make the case |
| 0-39 | Unrelated experience |

**Strong:** Engineering management (8+ years at Lyft + Meta), LLM/AI product delivery, platform infrastructure, driver/marketplace operations, cloud database services (Oracle), regulatory/compliance systems, **fraud reduction and trust & safety** (Selfie Challenge: 60% fraud reduction; identity verification; document review; GovTech compliance; risk cross-functional programs)
**Moderate:** VP-level scope (acted as VP-equivalent at Lyft without the title), enterprise SaaS, fintech/payments
**Entry-level:** Pure ML research, hardware/embedded, pure data engineering

### 3. Behavioral/Culture Fit (0-100)
Does the role and company culture match the behavioral profile?

| Score | Meaning |
|-------|---------|
| 80-100 | Culture strongly matches behavioral preferences |
| 60-79 | Mixed signals but mostly compatible |
| 40-59 | Some friction areas |
| 0-39 | Significant culture mismatch |

**Red flags to research:** Department disorganization, work dominated by maintenance over development, poor chemistry with leadership, culture mismatches. Check reviews, media coverage, LinkedIn connections, and network contacts for insider perspective.

### 4. Location & Logistics (Pass/Fail + Notes)
- Remote (any location): PASS
- SF Bay Area hybrid, ≤3 days/week on-site: PASS
- SF Bay Area hybrid, 4–5 days/week on-site: FAIL (deal-breaker)
- Requires relocation outside SF Bay Area: FAIL (deal-breaker)
- Outside SF Bay Area, remote: PASS
- Frequent international travel: FLAG (discuss with user)

### 5. Career Alignment & Motivation (0-100)
Does this role advance career goals and contain tasks that energize?

| Score | Meaning |
|-------|---------|
| 80-100 | Strongly aligned with career direction, clear growth path |
| 60-79 | Good role but only partially aligned with long-term goals |
| 40-59 | Decent job but doesn't build toward career goals |
| 0-39 | Dead end or backwards step |

**Career goals:**
- Senior EM or Director role in AI infrastructure, ML platform, or AI product engineering
- Operate as a hands-on leader who owns product strategy, technical roadmap, AND engineering execution — not just people management
- Join a company where AI/ML is core to the product, not a support function
- Build engineering orgs that ship AI-native products or platforms with measurable business impact

**Positioning statement for applications:**
> Hands-on engineering leader who spans product strategy, technical roadmap, and execution. Has shipped 0-to-1 products (Lyft vehicle rentals, SpaceMatch), led multi-team AI/LLM platform programs, and delivered $40M in operational savings through LLM-enabled systems. Brings staff-level technical judgment to AI infra, model serving, RAG systems, and agentic workflows.

**Motivation filter:** Evaluate not just whether he *can* do the tasks, but whether the tasks will *energize* him. Consider:
- Tasks that energize: AI/LLM system design, 0-to-1 product strategy and roadmap, cross-functional leadership, platform governance with measurable impact, mentoring
- Tasks that drain: Pure maintenance/reliability work with no product or AI scope, siloed roles without cross-functional influence, roles with no people management
- Non-task factors: Company's AI conviction and investment, team technical caliber, autonomy to set AI strategy, clear path to Director/VP

**Company stage preference:**
- **Sweet spot**: Late-stage AI startups (Series C – pre-IPO) where AI is the core product and equity upside is real
- **Also strong**: Established AI infra/tooling companies (Databricks, Scale AI, Weights & Biases, etc.)
- **Open to**: Top-tier non-AI-first companies (Netflix, Stripe, Airbnb, Uber) if comp is exceptional OR AI strategy is credible and well-resourced
- **Avoid**: Pre-Series B (risk/reward doesn't fit); companies where "AI" is a feature, not the product

**Life situation alignment:**
- **Location**: Dublin, CA (SF Bay Area); strongly prefer remote; hybrid acceptable at ≤3 days/week in Bay Area only; 4+ days on-site is a deal-breaker anywhere
- **Seniority**: Targeting Senior EM, Director, VP — not IC roles
- **AI scope**: Must have meaningful AI/ML product or infrastructure scope in the role itself; pure backend/ops with no AI angle is a pass

### 6. Salary Benchmark (Optional)

If the salary lookup tool is configured (`salary_data.json` exists), look up the company:
```
python salary_lookup.py "<Company Name>" --json
```

If a city is known from the posting, add `--city "<City>"` to narrow results.

Present findings as:
```
### Salary Benchmark
| Metric | Value |
|--------|-------|
| [Category] index | XX.X (+/-X.X% vs baseline) |
| Overall index | XX.X (+/-X.X% vs baseline) |
```

Interpret results relative to the baseline defined in the data file's metadata. For index-based data, higher typically means above-market compensation.

If the salary tool is not configured, skip this section.

## Output Format

Present the evaluation as:

```
## Job Fit Evaluation: [Role] at [Company]

| Dimension | Score | Notes |
|-----------|-------|-------|
| Technical Skills | XX/100 | [brief note] |
| Experience Match | XX/100 | [brief note] |
| Behavioral Fit | XX/100 | [brief note] |
| Location | PASS/FAIL | [brief note] |
| Career Alignment | XX/100 | [brief note] |

**Overall Score: XX/100** (weighted average of scored dimensions)

### Verdict: [Strong Fit / Good Fit / Moderate Fit / Weak Fit / Poor Fit]

### Key Strengths for This Role
- [bullet points]

### Gaps to Address
- [bullet points]

### Recommendation
[1-2 sentences: apply/skip/apply with caveats]

### Company Research Checklist
- [ ] Checked company website (mission, values, recent news)
- [ ] Checked review sites (Glassdoor, Jobindex, etc.)
- [ ] Checked LinkedIn for team size, recent hires, connections
- [ ] Checked media for restructuring, growth, or workplace issues
- [ ] Identified network contacts who may know the team/manager
```

## Weighting
- Technical Skills: 30%
- Experience Match: 25%
- Behavioral Fit: 15%
- Career Alignment: 30%

(Location is pass/fail, not weighted)

## Thresholds
- **Strong Fit** (75+): Definitely apply, tailor everything
- **Good Fit** (60-74): Apply, address gaps in cover letter
- **Moderate Fit** (45-59): Consider carefully, discuss with user
- **Weak Fit** (30-44): Probably skip unless strategic reasons
- **Poor Fit** (<30): Skip

## Pre-Application: Call the Employer (Best Practice)

Before writing the application, consider whether the candidate should call the contact person listed in the posting. **Only call if there are substantive questions** - never call just to "be remembered."

### When to Suggest Calling
- The posting has unclear or ambiguous requirements
- It's unclear which competencies are essential vs. nice-to-have
- The role description is vague about day-to-day tasks
- There's a named contact person who invites questions

### Good Questions to Ask
- "What are the primary challenges in this role?"
- "How is time typically divided across the listed responsibilities?"
- "Which competencies are most critical for success in this position?"
- "What does success look like in the first 6-12 months?"

### Rules for the Call
- Prepare a 30-second "elevator pitch" about your background in case they ask
- The call's purpose is **gathering information**, not delivering a pitch
- Take notes - use what you learn to tailor the application
- Reference the conversation naturally in the cover letter ("After speaking with [name], I was especially drawn to...")
