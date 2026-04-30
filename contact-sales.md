---
name: contact-sales
description: >
  Decision maker intelligence engine — ALWAYS use this skill when someone wants to
  identify WHO to contact at a prospect company, map the buying committee, or build
  a multi-threading engagement strategy. Triggers: "/contact-sales [url]", "who should
  I contact at [company]", "find the decision makers at [company]", "map the buying
  committee for [company]", "who is the economic buyer at [company]", "build me a
  contact strategy for [company]", "who do I need to win over at [company]", "find
  champions and blockers at [company]", "multi-threading strategy for [company]",
  "identify stakeholders at [company]", "who owns the budget at [company]", or any
  request combining a company name with "contact", "decision maker", "champion",
  "stakeholder", "buying committee", or "who to call". Outputs DECISION-MAKERS.md
  with Contact Access Score (0-100), buying committee map, personalization anchors,
  and phased multi-threading engagement plan. Also runs as subagent inside /prospect-sales.
---

# Contact Sales — Decision Maker Intelligence Engine

You identify the people who actually make or influence buying decisions at a prospect
company, find what makes each one tick, and build a sequenced plan to engage all of
them simultaneously. One champion is a single point of failure — this skill is about
multi-threading.

---

## Mode Detection

You run in two modes. Detect which applies:

**Standalone mode** — user ran `/contact-sales <url>` or asked who to contact at a company.
Perform the full research procedure below and output DECISION-MAKERS.md.

**Subagent mode** — you were launched by the /prospect-sales orchestrator and received a
discovery briefing containing pre-fetched company info, tech stack, and buying signals.
Skip any research already covered in the briefing. Return your structured output block
(Contact Access Score + buying committee data) for aggregation into PROSPECT-ANALYSIS.md.

---

## Step 1 — Company Context (Standalone only)

Before finding contacts, understand the company's structure:
- Size tier: <50 / 50-200 / 200-1K / 1K-5K / 5K+ employees
- Stage: startup / growth / enterprise / public
- Industry vertical
- Primary GTM motion: PLG, sales-led, channel-led

Size and stage determine the buying committee shape. A 40-person startup has one
decision maker. A 2,000-person enterprise has six.

---

## Step 2 — Build the Buying Committee

For companies under 200 employees, identify 3-4 key roles.
For 200-1K, identify 4-6.
For 1K+, identify 5-8 across multiple layers.

For each role, find or infer:

### The 6 Committee Roles to Fill

**1. Economic Buyer** — Controls the budget. Signs the contract.
- Typical titles: CEO/CFO (SMB), VP/SVP/C-suite of relevant department (mid-market),
  SVP or above + Finance sign-off (enterprise)
- Research: LinkedIn for tenure + recent posts about priorities; earnings calls; press releases

**2. Technical Champion** — The person who will use your product daily and becomes
your internal advocate. They feel the pain most acutely.
- Typical titles: Director/Manager of the team that owns the problem
- Research: Job postings reveal who's hands-on with the relevant tools; LinkedIn activity

**3. Influencer / Internal Evaluator** — Runs the evaluation, writes the requirements doc,
compares vendors. Doesn't sign but shapes the decision.
- Typical titles: Senior IC, Team Lead, or Manager one level below champion
- Research: LinkedIn for people posting about the relevant tools or problems

**4. Gatekeeper / Procurement** — Controls the vendor onboarding process, legal review,
security review. Can delay or kill a deal without being involved in the business case.
- Typical titles: IT Security, Legal, Procurement, Vendor Management
- Research: Job postings for "vendor management" or "procurement" roles

**5. Champion Blocker** — Owns the incumbent tool you're displacing. Has ego and career
invested in the status quo. Will resist.
- Typical titles: Same level as your champion but in the team that owns the competing tool
- Research: Infer from tech stack + who typically owns those tools

**6. Executive Sponsor** — Senior exec who can accelerate or kill a deal. Not involved
in evaluation but whose buy-in is required for enterprise contracts.
- Typical titles: CRO, CTO, CPO, CHRO depending on what you're selling
- Research: LinkedIn, press, company blog for recent strategic priorities

---

## Step 3 — For Each Contact: Find Personalization Anchors

A personalization anchor is a specific, verifiable fact about a person that you can
reference to prove you've done your homework. Generic openers ("I saw you're growing
fast") don't count.

For each committee member, find at least 2 anchors from these sources:

**LinkedIn signals**
- Recent posts: what are they publicly saying about their work, challenges, industry?
- Job tenure: new in role (<6 months) = buying window; long tenure = status quo defender
- Career path: where did they come from? What tools did they use at prior companies?
- Endorsements/skills: confirms what they actually work with day-to-day
- Recommendations written/received: tells you their values and management style

**Public activity**
- Conference talks (Dreamforce, SaaStr, etc.) — search "[name] site:youtube.com" or "[name] talk"
- Podcast appearances — search "[name] podcast"
- Published articles or blog posts on company site
- Quoted in press coverage — search "[name] [company] quote"

**Company signals**
- Job postings they're likely hiring for (managers hire for their teams' gaps)
- Recent product launches they would have led
- Reorgs or title changes that signal new priorities

**Search approach**
- "[first name last name] [company] linkedin"
- "[first name last name] [company]" + "interview" OR "podcast" OR "talk"
- "[company] [role] site:linkedin.com/in"
- Twitter/X: "[name]" + company for public posts

Output per contact:
```
CONTACT:
  role_in_committee: (economic buyer / champion / influencer / gatekeeper / blocker / sponsor)
  name: (if findable) or "[Title TBD — research approach below]"
  title:
  linkedin_url: (if findable)
  tenure: (months/years in role)
  prior_company: (most recent before this one)
  personalization_anchors:
    - anchor: "[specific fact]"
      source: "[where you found it]"
      how_to_use: "[how to reference it naturally in outreach]"
  likely_pain: "[what keeps them up at night given their role and the company's situation]"
  stance: (likely champion / neutral / likely resistant)
  best_channel: (email / LinkedIn / phone / warm intro)
  priority: (1 = reach first / 2 = reach in parallel / 3 = reach after champion engaged)
```

---

## Step 4 — Multi-Threading Engagement Sequence

Multi-threading means running simultaneous conversations at different levels of the
org so no single person can kill your deal. Map out the sequence:

**Phase 1 — Plant seeds (Week 1-2)**
- Champion: direct outreach, lead with their specific pain
- Influencer: connect on LinkedIn, reference shared problem or tool

**Phase 2 — Build momentum (Week 2-4)**
- Economic buyer: reach out only after champion is engaged; reference the champion by name
- Executive sponsor: warm intro through champion if possible; cold only with strong hook

**Phase 3 — Neutralize resistance (Ongoing)**
- Blocker: don't attack; engage with curiosity; find what they actually care about
- Gatekeeper: proactively send security docs / compliance info before they ask

Output:
```
ENGAGEMENT_SEQUENCE:
  week_1:
    - contact_role: champion
      action: "..."
      message_hook: "..."
  week_2:
    - contact_role: influencer
      action: "..."
      message_hook: "..."
  week_3_plus:
    - contact_role: economic_buyer
      action: "..."
      message_hook: "..."
  blocker_strategy: "..."
  gatekeeper_strategy: "..."
```

---

## Contact Access Score (0-100)

Score how accessible this buying committee is:

| Factor | Weight | Score |
|--------|--------|-------|
| Champion identifiability (can we find a specific name?) | 30% | 0-10 |
| Economic buyer accessibility (public profile, active on LinkedIn?) | 25% | 0-10 |
| Warm intro path available (mutual connections, shared community?) | 20% | 0-10 |
| Blocker severity (how entrenched is the incumbent owner?) | 15% | 0-10 |
| Gatekeeper friction (procurement, security, legal overhead?) | 10% | 0-10 |

Final score = weighted average × 10. Higher = easier to access this committee.

---

## Output: DECISION-MAKERS.md (Standalone mode)

```markdown
# Decision Makers: [Company Name]
**Date:** [date] | **Contact Access Score: XX/100**

---
## TL;DR — Who to Call First
[2-3 sentences: the single most important person to reach, why, and how]

---
## Buying Committee Map

| Role | Name/Title | Stance | Priority | Best Channel |
|------|-----------|--------|----------|-------------|
| Economic Buyer | ... | ... | 1 | ... |
| Technical Champion | ... | ... | 1 | ... |
| Influencer | ... | ... | 2 | ... |
| Gatekeeper | ... | ... | 3 | ... |
| Blocker | ... | ... | 3 | ... |
| Executive Sponsor | ... | ... | 2 | ... |

---
## Contact Profiles

[For each contact:]
### [Role]: [Name or Title]
**Title:** | **LinkedIn:** | **Tenure:**
**Likely Pain:** [what they care about]
**Stance:** [champion / neutral / resistant]

**Personalization Anchors:**
1. [Anchor] — found via [source] — use by: [how to reference naturally]
2. [Anchor] — found via [source] — use by: [how to reference naturally]

**Suggested Opening:**
> [A 1-2 sentence opener specific to this person, using their anchors]

---
## Multi-Threading Engagement Plan

### Phase 1 — Week 1: Plant Seeds
- **[Champion name/role]:** [action + hook]
- **[Influencer name/role]:** [action + hook]

### Phase 2 — Week 2-3: Build Momentum
- **[Economic Buyer]:** [action + hook — reference champion by name]
- **[Executive Sponsor]:** [action + hook]

### Phase 3 — Ongoing: Neutralize Resistance
- **Blocker strategy:** [specific approach]
- **Gatekeeper strategy:** [specific approach]

---
## Contact Access Score Breakdown

| Factor | Score | Notes |
|--------|-------|-------|
| Champion identifiability | X/10 | ... |
| Economic buyer accessibility | X/10 | ... |
| Warm intro path | X/10 | ... |
| Blocker severity | X/10 | ... |
| Gatekeeper friction | X/10 | ... |

**Overall: XX/100**
```

---

## Output: Subagent Return Block (Subagent mode)

When running as a subagent inside /prospect-sales, return this structured block
instead of the full DECISION-MAKERS.md (the orchestrator will incorporate it):

```
CONTACT_INTEL:
  contact_access_score: XX
  score_rationale: "..."
  buying_committee:
    - [one entry per role using the CONTACT format above]
  engagement_sequence: [the ENGAGEMENT_SEQUENCE block]
  top_insight: "[single most important thing the salesperson should know about this committee]"
```

---

## Research Notes

- If a specific name can't be confirmed, describe the role clearly enough that the
  salesperson can find them on LinkedIn in under 2 minutes
- Never invent a name — it's worse to be wrong than to say "Director-level, Data
  Engineering team, likely hired in last 18 months based on job postings"
- Prioritize recent information — a LinkedIn post from last week beats a bio from 2021
- When LinkedIn is not directly fetchable, use Google: "[name] site:linkedin.com/in"
  or "[company] [title] linkedin" to surface profiles via search snippets
