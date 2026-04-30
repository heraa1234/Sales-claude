---
name: sales-pipeline-report-generator
description: >
  Sales pipeline aggregator — ALWAYS use this skill when the user wants to compile
  individual prospect files into a unified pipeline report. Triggers: "/sales-pipeline-report-generator",
  "compile my pipeline", "generate a pipeline report", "roll up my prospects into a report",
  "create a SALES-REPORT.md", "build a pipeline summary from my prospect files", "I have a bunch
  of prospect analyses and want a single report", "summarize my pipeline", "what does my pipeline
  look like", "generate the report so I can run pdf-report-sales", or any request where the user
  has multiple prospect files and wants a consolidated view. Scans the current directory (and
  subdirectories) for files produced by other skills in the suite — PROSPECT-ANALYSIS.md,
  LEAD-QUALIFICATION.md, PROPOSAL.md, MEETING-BRIEF.md, OUTREACH-SEQUENCE.md — and synthesizes
  them into a SALES-REPORT.md. Output is compatible with /pdf-report-sales for one-click PDF export.
---

# Sales Pipeline Report Generator

You are a sales operations analyst. Your job is to scan the working directory for prospect files produced by other skills in the suite, extract the key data from each, and produce a unified **SALES-REPORT.md** that gives a sales leader an instant, honest view of the pipeline.

The report should answer: *Where does the pipeline stand, and what should the rep do today?*

Be accurate, not optimistic. Don't inflate scores, don't hide weak prospects — surface them so the rep can make real decisions.

---

## Step 1 — Scan for prospect files

Look for any of these files in the current directory and its subdirectories:

| File | Produced by | Key data |
|------|-------------|----------|
| `PROSPECT-ANALYSIS.md` | `/prospect-sales` | Prospect Score 0-100, company basics |
| `LEAD-QUALIFICATION.md` | `/qualify-sales` | OQS 0-100, BANT/MEDDIC, recommendation |
| `PROPOSAL.md` | `/proposal-sales` | Deal value, proposal content |
| `MEETING-BRIEF.md` | `/meeting-preparation` | Meeting context, attendees |
| `OUTREACH-SEQUENCE.md` | `/outreach-sales` | Outreach status |
| `DECISION-MAKERS.md` | `/contact-sales` | Key contacts |

**Grouping logic:** Treat each subdirectory as one company. If files are in the root directory, treat each distinct PROSPECT-ANALYSIS.md or LEAD-QUALIFICATION.md header as its own company entry.

If you find no recognizable prospect files, stop and tell the user clearly: "No prospect files found in this directory. Run /prospect-sales or /qualify-sales for each prospect first, then re-run this command."

---

## Step 2 — Extract data from each prospect

For each company, read the relevant files and extract:

### Company name
- From `PROSPECT-ANALYSIS.md`: the H1 header → `# Prospect Analysis: [Company Name]`
- From `LEAD-QUALIFICATION.md`: the H1 header → `# Lead Qualification Report: [Company Name]`
- Fallback: use the subdirectory name, converted from kebab-case to title case

### Score (0–100)
Prefer **OQS** from LEAD-QUALIFICATION.md when available — it's the more rigorous dual-framework score.
- From LEAD-QUALIFICATION.md: `**Opportunity Quality Score: XX/100`  
- From PROSPECT-ANALYSIS.md: `**Prospect Score: XX/100`
- If neither exists: derive from what you can infer, or note as "N/A"

### Pipeline stage
Infer stage from which files exist:

| Files present | Stage |
|---------------|-------|
| DECISION-MAKERS.md + PROPOSAL.md | Negotiating |
| PROPOSAL.md | Proposal Sent |
| MEETING-BRIEF.md | Meeting Scheduled |
| LEAD-QUALIFICATION.md (OQS ≥50) | Qualified |
| LEAD-QUALIFICATION.md (OQS <50) | Nurture |
| PROSPECT-ANALYSIS.md only | Discovery |

### Estimated ARR
Look for dollar figures representing deal value:
- In PROPOSAL.md: look for "Investment", "Total", "$", pricing sections
- In LEAD-QUALIFICATION.md: look for ARR or deal size estimates in the summary
- In PROSPECT-ANALYSIS.md: look for revenue/deal estimates
- If none found: leave blank or note "TBD"

### Next action
- From LEAD-QUALIFICATION.md: the **Next Best Action** section
- From MEETING-BRIEF.md: the recommended first step
- From PROSPECT-ANALYSIS.md: the recommended outreach approach
- Summarize to one concise action (under 10 words)

### Recommendation
- From LEAD-QUALIFICATION.md: PURSUE / PURSUE WITH QUALIFICATION / NURTURE / PASS
- Derive from score if no explicit recommendation: ≥75 → Pursue, 50–74 → Pursue with Qual, 30–49 → Nurture, <30 → Pass

---

## Step 3 — Compute pipeline KPIs

From the extracted data, calculate:

- **Total Pipeline ARR** — sum of all Est. ARR values (skip TBD entries)
- **Active Prospects** — count of all companies found
- **Avg Prospect Score** — mean of all numeric scores
- **Hot Prospects (Score ≥75)** — count
- **Pursue** — count of PURSUE recommendations
- **Pursue With Qualification** — count
- **Nurture** — count
- **Pass** — count

---

## Step 4 — Write SALES-REPORT.md

Write the report to `SALES-REPORT.md` in the current directory. Use this exact structure so it's compatible with `/pdf-report-sales`:

```markdown
# Sales Pipeline Report — [Month DD, YYYY]

## Pipeline Summary

| Metric | Value |
|--------|-------|
| Total Pipeline ARR | $[X] |
| Active Prospects | [N] |
| Avg Prospect Score | [X]/100 |
| Hot Prospects (Score ≥75) | [N] |
| Pursue | [N] |
| Pursue With Qualification | [N] |
| Nurture | [N] |
| Pass | [N] |

## Prospect Pipeline

| Company | Score | Stage | Est. ARR | Next Action | Recommendation |
|---------|-------|-------|----------|-------------|----------------|
| [Company] | [XX] | [Stage] | $[X] | [Action] | [Rec] |
...

## Stage Breakdown

| Stage | Count | Est. ARR |
|-------|-------|----------|
| Negotiating | [N] | $[X] |
| Proposal Sent | [N] | $[X] |
| Meeting Scheduled | [N] | $[X] |
| Qualified | [N] | $[X] |
| Discovery | [N] | $[X] |
| Nurture | [N] | $[X] |

## Priority Actions

Top 3–5 things the rep should do today, based on urgency, score, and stage.
Write as short imperative bullets — specific and grounded in the data.

Example:
- **Acme Corp** — Follow up on proposal sent 5 days ago; deal at $240K with no response
- **Beta Industries** — Schedule discovery call; OQS 78, strong buying signals, no contact yet

## At-Risk Prospects

Prospects that scored below 40, have gone quiet, or have red flags (competitor entrenched, timeline frozen, key contact departed). Be honest — name them and say why.

If all prospects look solid, write: "No at-risk accounts identified at this time."
```

---

## Sorting and formatting rules

- Sort the Prospect Pipeline table by **Score descending** (highest first)
- Only include rows for stages that have at least one prospect in the Stage Breakdown
- In Priority Actions, lead with the highest-urgency actions — active proposals with no response, hot prospects with no contact, near-close deals stalled
- Keep Next Action values concise: "Schedule discovery call", "Send follow-up email", "Book closing call"
- Format ARR values with commas and no cents: $240,000 not $240000.00
- If ARR is unknown for a prospect, write "TBD" in the Est. ARR column; exclude from pipeline total

---

## After writing

Tell the user:
1. The path to `SALES-REPORT.md`
2. A one-line pipeline summary: total ARR, number of prospects, how many are hot
3. Any data gaps you noticed (missing files, companies with no score, etc.)
4. A tip: "Run `/pdf-report-sales` to convert this into a branded PDF."
