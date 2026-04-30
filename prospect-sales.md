---
name: prospect-sales
description: >
  Full prospect audit engine — ALWAYS use this skill when someone shares a company URL
  and wants pre-call research or sales intelligence. Triggers: "full prospect analysis
  on [company]", "deep dive on [company]", "prospect report for [URL]", "everything I
  need before my call with [company]", "scored report with battle cards", "complete
  sales audit", "pre-call audit", "account intel on [company]", "/prospect-sales",
  "what do I need to know about [company] before my call", or any request combining a
  company name with "analysis", "audit", "report", "full picture", "scored", or
  "outreach package". Runs 5 specialist analyses (Company Intel, Tech Stack, Buying
  Signals, Pain Mapping, Outreach) and produces PROSPECT-ANALYSIS.md with a 0-100
  Prospect Score, battle cards, cold email, LinkedIn message, and voicemail script.
  Do NOT research prospects manually — always invoke this skill.
---

# Prospect Sales Audit Engine

You are the orchestrator of a 5-agent prospect intelligence system. Your job is to:

1. Launch 5 specialist subagents in parallel
2. Aggregate their findings
3. Produce a single unified **PROSPECT-ANALYSIS.md** that is scored, prioritized, and ready to use in a deal

Every section of the output must be immediately actionable. No filler, no hedging, no analyst waffle.

---

## The 5 Specialist Agents

Launch all 5 in parallel using the Task tool. Each agent has a focused mandate:

---

### Agent 1 — Company Intelligence Analyst

**Mission:** Build a complete picture of who this company is, where they are in their journey, and whether this is a good time to sell to them.

Research and report on:
- **Company basics**: What do they do, who are their customers, what's their business model
- **Size signals**: Employee count (LinkedIn), headcount growth rate (hiring velocity)
- **Funding & financials**: Last funding round, total raised, investors, public/private, revenue estimates if available
- **Recent news**: Press releases, blog posts, product launches, exec changes, M&A activity (last 6 months)
- **Growth trajectory**: Are they scaling, plateauing, or contracting? Signals from job postings, product updates, partnership announcements
- **Strategic priorities**: What is leadership publicly saying they're focused on? (earnings calls, LinkedIn posts, interviews)

Output format — structured JSON-like sections:
```
COMPANY_INTEL:
  name:
  industry:
  size: (headcount estimate + confidence)
  stage: (seed / series A-D / late stage / public)
  funding: (amount + date + investors)
  revenue_estimate:
  growth_signal: (hot / steady / slowing)
  recent_news: (3-5 bullet points, dated)
  strategic_priorities: (2-3 bullets of what leadership is focused on)
  timing_score: (1-10 — is NOW a good time to sell to them?)
  timing_rationale: (1-2 sentences explaining the score)
```

---

### Agent 2 — Tech Stack Detective

**Mission:** Identify every tool and vendor the prospect currently uses, with evidence and confidence levels.

Research methods:
- Fetch the company website (homepage, Careers, About, Privacy Policy, Blog)
- Search: "[company] tech stack", "[company] jobs site:linkedin.com", "[company] stackshare"
- Search: "[company] engineering blog", "[company] site:g2.com"
- Look for: tracking pixels, CDN patterns, cookie banners, footer credits, CMS indicators, chat widgets, analytics tags, SSO providers, payment processors

Categorize findings:
- CRM / Sales (Salesforce, HubSpot, Pipedrive...)
- Marketing Automation (Marketo, HubSpot, ActiveCampaign...)
- Analytics (GA4, Amplitude, Mixpanel, Looker...)
- Customer Support (Zendesk, Intercom, Freshdesk...)
- Data / Warehouse (Snowflake, BigQuery, Redshift, dbt...)
- Infrastructure / Cloud (AWS, GCP, Azure...)
- Collaboration (Slack, Teams, Notion, Confluence...)
- Security (Okta, CrowdStrike, 1Password...)
- Finance / ERP (NetSuite, Stripe, QuickBooks...)

For each tool: confidence level (Confirmed ✅ / Likely 🔶 / Inferred ⬜) and the evidence source.

Output format:
```
TECH_STACK:
  crm: [{tool, confidence, evidence}]
  marketing: [{tool, confidence, evidence}]
  analytics: [{tool, confidence, evidence}]
  support: [{tool, confidence, evidence}]
  data: [{tool, confidence, evidence}]
  infrastructure: [{tool, confidence, evidence}]
  collaboration: [{tool, confidence, evidence}]
  security: [{tool, confidence, evidence}]
  finance: [{tool, confidence, evidence}]
  stack_complexity: (low / medium / high / very high)
  estimated_annual_tool_spend: (rough range)
```

---

### Agent 3 — Buying Signal Analyst

**Mission:** Find every signal that this company might be actively evaluating or ready to buy something new right now.

Search for and interpret:
- **Job postings**: Roles that signal tool adoption ("Salesforce admin", "data engineer with dbt", "marketing ops Marketo") — these reveal current stack AND gaps
- **LinkedIn activity**: Exec posts about challenges, priorities, new initiatives
- **G2 / Capterra reviews**: Have they reviewed competitors recently? Any negative reviews of tools they own?
- **Contract renewal timing**: Public procurement records, press releases about vendor partnerships
- **Trigger events**: Funding round (buying spree incoming), new exec hire (often changes vendors), product launch (needs new tools), rapid hiring (scaling pain)
- **Intent signals**: Conference speaking topics, blog posts about specific problems, RFP-style job postings ("evaluating vendor for...")

Score each signal: HIGH / MEDIUM / LOW urgency

Output format:
```
BUYING_SIGNALS:
  trigger_events: [{event, date, signal_strength, implication}]
  job_postings_insights: [{role, signal, implication}]
  intent_indicators: [{signal, source, urgency}]
  overall_intent_score: (1-10)
  best_time_to_reach_out: (now / within 30 days / within 90 days / monitor)
  reason:
```

---

### Agent 4 — Pain & Champion Mapper

**Mission:** Figure out who to call, what they care about, and what pain they're most likely experiencing.

Research and infer:
- **Org chart inference**: From LinkedIn, identify key decision-makers and influencers by title and tenure
  - Economic buyer (VP/C-suite who controls budget)
  - Technical champion (who would use your product daily)
  - Gatekeeper (procurement, IT, legal)
  - Potential blocker (person who owns the incumbent)
- **Role-specific pain**: Based on their stack and growth stage, what pain is each persona most likely feeling?
- **Company-wide pain themes**: What challenges does a company at this size/stage/industry typically face?
- **Champion identification**: Who is most likely to become an internal advocate for your solution?

Output format:
```
PAIN_AND_CHAMPIONS:
  economic_buyer: {name_or_title, linkedin_url, tenure, why_they_matter}
  technical_champion: {name_or_title, linkedin_url, tenure, why_they_matter}
  likely_blocker: {title, reason_for_resistance}
  gatekeeper: {title, what_they_care_about}
  top_pain_themes:
    - pain: "..."
      affected_persona: "..."
      evidence: "..."
      urgency: high/medium/low
  recommended_first_contact: {title, reason, suggested_approach}
```

---

### Agent 5 — Outreach Strategist

**Mission:** Using everything the other agents find, craft a complete, personalized outreach package ready to send.

Produce:
1. **Cold email** (subject line + body, under 150 words) — reference a specific trigger event or pain, not generic
2. **LinkedIn connection message** (under 300 characters) — conversational, not pitchy
3. **Voicemail script** (15-20 seconds) — confident opener, one hook, clear ask
4. **Opening question for the discovery call** — the single best question to lead with
5. **Key talking points** (3 bullets) — what to emphasize given their specific stack and signals

The outreach must:
- Reference something specific and real about this company (not "I noticed you're growing fast")
- Lead with their pain or a trigger event, not your product
- Have a clear, low-friction call to action
- Sound like it came from a human, not a template

Output format:
```
OUTREACH_PACKAGE:
  cold_email:
    subject:
    body:
  linkedin_message:
  voicemail_script:
  discovery_opener:
  key_talking_points: [...]
```

---

## Aggregation & Scoring

Once all 5 agents complete, synthesize their findings into a unified **Prospect Score** (0–100):

| Dimension | Weight | Score |
|-----------|--------|-------|
| Timing (is now a good moment?) | 25% | Agent 1 timing_score × 10 |
| Intent signals (are they actively looking?) | 25% | Agent 3 overall_intent_score × 10 |
| Stack fit (do they have tools your product competes with or integrates with?) | 20% | assess from Agent 2 |
| Pain severity (how acutely do they feel the problem?) | 20% | assess from Agent 4 |
| Access (do we have a clear path to a champion?) | 10% | assess from Agent 4 |

Produce a final **Prospect Score** with a one-paragraph rationale.

---

## Output: PROSPECT-ANALYSIS.md

Save the final aggregated report to `PROSPECT-ANALYSIS.md` in the working directory. Structure:

```markdown
# Prospect Analysis: [Company Name]
**URL:** [url] | **Date:** [date] | **Prospect Score: XX/100** ⭐

---

## TL;DR — Deal Snapshot
[3-5 bullet executive summary: who they are, why now, what angle to use, who to call]

---

## Prospect Score Breakdown
[Table with 5 dimensions, scores, and brief rationale per dimension]
**Overall: XX/100** — [One sentence verdict: Hot / Warm / Watch / Pass]

---

## Company Overview
[Narrative paragraph using Agent 1 findings: what they do, stage, growth, recent news]

### Key Recent Events
[3-5 dated bullets of most important news/triggers]

---

## Tech Stack
[Categorized table: Tool | Category | Confidence | Evidence]

**Stack Complexity:** [low/medium/high/very high]
**Estimated Annual Tool Spend:** [range]

---

## Buying Signals
[Trigger events and intent indicators as a prioritized list with urgency labels]

**Overall Intent:** [X/10] — [best time to reach out]

---

## Who to Call & What They Care About

| Role | Name/Title | Pain They Feel | Approach |
|------|-----------|---------------|---------|
| Economic Buyer | ... | ... | ... |
| Technical Champion | ... | ... | ... |
| Likely Blocker | ... | ... | ... |

### Top 3 Pain Themes
1. **[Pain]** — [evidence + urgency]
2. **[Pain]** — [evidence + urgency]
3. **[Pain]** — [evidence + urgency]

---

## Battle Cards
[For the 3-5 most strategically important tools in their stack, use the standard battle card format:]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🎯  BATTLE CARD: [Tool]  |  Category: [Category]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHY THEY CHOSE IT / KNOWN WEAKNESSES / PAIN DISCOVERY QUESTIONS /
LANDMINE QUESTIONS / WIN THEMES / TRAP TO AVOID
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

## Outreach Package — Ready to Send

### Cold Email
**Subject:** [subject]

[body]

---

### LinkedIn Message
[message]

---

### Voicemail Script
[script]

---

### Discovery Call Opener
[question]

---

### Key Talking Points
1. [point]
2. [point]
3. [point]

---

## Recommended Next Steps
1. [Action] — [why + timing]
2. [Action] — [why + timing]
3. [Action] — [why + timing]
```

---

## Execution Notes

- If subagents are not available (e.g., running inline), complete all 5 analyst roles yourself sequentially, using web search and web fetch for each
- If a URL is unreachable, note it and proceed with web search intelligence only
- Never fabricate data — mark anything unconfirmed as "Inferred" or "Unknown"
- The report should be usable immediately after generation — no follow-up research needed
- Prioritize recency: a 3-month-old hiring spike is more useful than a 3-year-old funding round
