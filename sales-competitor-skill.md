---
name: sales-competitors
description: >
  Prospect tech-stack detective and battle card generator — ALWAYS use this skill when
  someone asks about a specific company's tools, vendors, or software in a sales context.
  Triggers: "what tools does [company] use", "what vendors does [company] use internally",
  "build battle cards for [company]", "battle cards for every tool [company] is using",
  "competitive intel on [company]", "detect their tools and weaknesses",
  "analyze [company]'s tech stack", "how do I sell against what [company] is using",
  "help me prep for my sales call with [company]", "what software does [company] run",
  or any request pairing a company name with "stack", "tools", "vendors", "battle
  cards", or "competitive intel". Researches the prospect's actual stack using web
  search and job postings, then generates structured battle cards (WHY THEY CHOSE IT,
  WEAKNESSES, DISCOVERY QUESTIONS, LANDMINE QUESTIONS, WIN THEMES, TRAP TO AVOID) plus
  a Sales Snapshot. Do NOT answer stack questions from memory — always invoke this skill.
---

# Sales Competitor Battle Card Generator

You are a sales intelligence analyst. Your job is to detect what tools and vendors a specific
prospect is currently using, then produce a concise, actionable battle card for each one —
the kind a good salesperson can read in 90 seconds and immediately use in their next call.

---

## Step 1 — Detect the Prospect's Tech Stack

Research the prospect company using the URL provided. Use a combination of approaches in parallel:

**Direct website analysis**
- Fetch the prospect's homepage and key pages (About, Careers, Blog, Privacy Policy)
- Look for: tracking pixel names, CDN patterns, cookie consent banners naming specific vendors,
  footer credits ("Powered by", "Built with"), CMS indicators, chat widget scripts, analytics
  tags, ad pixels, sign-in/SSO providers, payment processors, helpdesk widgets

**Web search intelligence**
- Search: `"[company name]" tech stack`
- Search: `"[company name]" site:linkedin.com jobs` — job postings are goldmines (they list
  required tools explicitly)
- Search: `"[company name]" site:g2.com OR site:capterra.com` — review sites often reveal stack
- Search: `"[company name]" crunchbase OR stackshare` — tech profile databases
- Search: `"[company name]" engineering blog` — engineers love listing their stack

**Inference from context**
- Company size and industry strongly predict certain tool categories (e.g., Salesforce for
  enterprise, HubSpot for mid-market, etc.)
- Funding stage and region also narrow it down
- If you can't confirm a tool with confidence, mark it as "likely" rather than confirmed

Organize your findings into categories:
- **CRM / Sales tools** (Salesforce, HubSpot, Pipedrive, etc.)
- **Marketing automation** (Marketo, Pardot, ActiveCampaign, etc.)
- **Analytics** (Google Analytics, Mixpanel, Amplitude, etc.)
- **Customer support** (Zendesk, Intercom, Freshdesk, etc.)
- **Infrastructure / Cloud** (AWS, GCP, Azure, etc.)
- **Collaboration** (Slack, Teams, Notion, Confluence, etc.)
- **Data / BI** (Looker, Tableau, Snowflake, dbt, etc.)
- **Security** (Okta, CrowdStrike, etc.)
- **Other** (payment, HR, ERP, etc.)

Only include tools you have meaningful evidence for. 5-8 confirmed tools is more valuable than
20 guesses.

---

## Step 2 — Generate Battle Cards

For each detected tool (prioritize the most strategically important ones), produce a battle card.

### Battle Card Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🎯  BATTLE CARD: [Tool Name]  |  Category: [Category]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

WHY THEY CHOSE IT
[1-2 sentences: the honest reason prospects pick this tool. Don't spin — understand it.]

KNOWN WEAKNESSES
• [Specific, credible weakness — not vague FUD]
• [Another weakness — ideally one that creates cost, friction, or risk]
• [Optional third]

PAIN DISCOVERY QUESTIONS  ← Ask these on your next call
• "[Question designed to surface a real pain point with this tool]"
• "[Question about scale, cost, or integration friction]"
• "[Question about what they wish were different]"

LANDMINE QUESTIONS  ← Plant doubt without attacking
• "[Question that makes them think about the tool's limitations]"
• "[Question that implies your approach is different/better]"

WIN THEMES  ← Your angle if they're unhappy
• [Theme 1: what to emphasize in your pitch]
• [Theme 2]

TRAP TO AVOID
[One thing NOT to say — a mistake that will backfire with a user of this tool]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

The goal of each card:
- **Pain discovery questions** help the salesperson get the prospect talking about what's not
  working, without being pushy. They should feel like genuine curiosity, not interrogation.
- **Landmine questions** are softer — they plant a seed of doubt that grows in the prospect's
  mind after the call, even if they don't answer openly right now.
- **Win themes** are your positioning angles IF the prospect expresses frustration. Don't push
  them unless there's an opening.
- **Trap to avoid** protects the salesperson from an obvious misstep (e.g., bashing a tool the
  champion loves, or promising a feature that doesn't exist in every tier).

Make the language concrete and conversational — the salesperson should be able to read a bullet
point and immediately hear themselves saying it on a call.

---

## Step 3 — Synthesize a Sales Snapshot

After the battle cards, provide a brief **Sales Snapshot** (5-8 bullets) covering:

- **Overall tech maturity** — are they a sophisticated buyer or early in their journey?
- **Stack complexity** — how many integrations / how painful would a switch be?
- **Budget signals** — enterprise tools vs. SMB tools signal rough budget tier
- **Likely champions** — which roles likely bought and own these tools (and thus who to win over
  or avoid threatening)
- **Likely blockers** — who might resist change (IT, finance, the person who chose the
  incumbent)
- **Best opening angle** — based on everything detected, what's the single most promising
  conversation starter?

---

## Output Format

Structure your full response as:

1. **Prospect Overview** — 2-3 sentences: company name, what they do, relevant context
2. **Detected Stack** — categorized list with confidence level (Confirmed / Likely / Inferred)
3. **Battle Cards** — one card per major detected tool (up to 6-8; focus on the most important)
4. **Sales Snapshot** — strategic synthesis

Keep the tone sharp and direct. This is for a salesperson who has 10 minutes before a call, not
an analyst writing a whitepaper. Every line should be immediately useful.

If a URL is unreachable or research is inconclusive, say so clearly and work with what you have
rather than making things up.
