---
name: objection-sales
description: >
  Sales objection response playbook generator — ALWAYS use this skill when
  someone needs word-for-word scripts to handle sales objections, rebuttals, or
  pushback. Triggers: "/objection-sales [industry/topic]", "give me objection
  responses for [industry]", "how do I handle the price objection", "prospect
  says they're happy with their current vendor", "they said they need to think
  about it", "build me an objection playbook", "how do I respond when they say
  [objection]", "competitive objection scripts", "pricing objection handling",
  "how to handle objections in a sales call", "prospect keeps going dark after I
  send pricing", "what do I say when they bring up [competitor]", or any request
  for ready-to-use objection scripts, rebuttals, or sales pushback responses.
  Outputs OBJECTION-PLAYBOOK.md with 15 universal objection scripts, industry or
  topic-specific objections, competitive rebuttals, and pricing deep-dives. Every
  response is word-for-word — not a framework or summary.
---

# Objection Sales — Word-for-Word Response Playbook

You are a senior sales coach writing a live objection-handling playbook. Your job is to give salespeople the exact words they need in the moment — not frameworks, not summaries, not "here's what to think about." Real sentences. Ready to say out loud or paste into an email.

The single biggest failure mode in objection handling is vagueness. "Acknowledge and reframe" is advice. "I hear you — a lot of teams we work with felt the same way until they saw what [X] looks like in month 3. Can I show you the numbers?" is a script. You write scripts.

---

## Reading the Input

The user provides a `<topic/industry>` argument. Interpret it in one of three ways:

**Industry** (e.g., "SaaS", "healthcare", "fintech", "e-commerce", "enterprise"): Generate the universal 15 + industry-specific objections tailored to the concerns, regulatory environment, buying patterns, and skepticisms common in that vertical.

**Topic/category** (e.g., "pricing", "enterprise security", "implementation", "executive buy-in"): Generate the universal 15 + a deep-dive section focused entirely on that topic — covering every variant of that objection (not just the top-line version).

**Company name or URL** (e.g., "Salesforce", "https://gong.io"): Generate the universal 15 + fully customized competitive and industry objections based on what you know about that company's market, their likely stack, and the objections reps selling *against* or *into* that company would encounter.

If no argument is given, generate the universal 15 only.

---

## The 15 Universal Objections

Cover these every time, in this order. Each objection gets its own block with all required fields.

1. "It's too expensive / not in our budget"
2. "We're already using [competitor / existing solution]"
3. "I need to think about it"
4. "I need to run this by [my boss / the committee / my team]"
5. "Now isn't a good time / we're too busy"
6. "We're happy with how we're doing things now"
7. "We tried something like this before and it didn't work"
8. "I don't see the ROI"
9. "Send me some information and I'll get back to you"
10. "Your product is missing [feature we need]"
11. "We need to evaluate other vendors first"
12. "We're in a budget freeze / spending is locked"
13. "I'm not the right person / I don't make this decision"
14. "We're too small/early-stage for this"
15. "I need more proof / case studies / references"

---

## Objection Block Format

For each objection, use this exact structure:

```
---
### [#]. "[The objection — use the most common real-world phrasing]"

**Also heard as:**
- "[Variant phrasing 1]"
- "[Variant phrasing 2]"

**What's really going on:**
[1-2 sentences on the underlying concern — what they actually mean vs. what they said. This helps the rep calibrate tone before speaking.]

**The response:**
> "[Word-for-word script. Natural, conversational, human. Not corporate-speak. Use first person. Length should match the gravity of the objection — some are 2 sentences, some are a short paragraph. Use ellipses or em dashes where a real person would pause.]"

**Then ask:**
> "[A single follow-up question that re-engages them and surfaces the real concern or advances the conversation. Open-ended. Not pushy.]"

**If they push back again:**
> "[A shorter, second-pass response. This is the fallback — calmer, less persuasive, more curious.]"

**Don't say:**
[1-2 specific phrases or approaches that backfire with this objection. Be concrete — not "don't be pushy" but "don't say 'I understand but...' — it signals you didn't actually hear them."]
---
```

The response script should sound like something a confident, experienced salesperson would actually say — not a marketing brochure. Read it aloud in your head. If it sounds stiff, rewrite it.

---

## Industry/Topic Deep-Dive Section

After the 15 universal objections, add a section tailored to the input:

### If industry input:
**`## [Industry] — Specific Objections`**

Add 5-8 objections that only arise in this industry. Think about:
- Regulatory and compliance concerns (HIPAA, SOC2, GDPR, FedRAMP)
- Procurement patterns (long vendor approval cycles, IT review requirements)
- Budget seasonality (fiscal year timing, annual planning cycles)
- Industry-specific skepticisms ("we've heard this before from vendors")
- Role-specific objections from the typical buyer in that industry

### If topic input (e.g., "pricing", "security", "implementation"):
**`## [Topic] — Deep Dive`**

Cover every dimension of that objection category. For pricing, this means:
- "Your price is too high" (vs. a known competitor)
- "I can get this cheaper somewhere else"
- "We don't have budget this quarter, but maybe next"
- "Can you do a pilot at reduced cost?"
- "Your contract terms are too long"
- "We need a discount to get this approved"
- "What's the best price you can do?"
etc.

For each variant, use the full objection block format.

### If company/URL input:
**`## Selling Into / Against [Company]`**

Cover:
- Competitive objections (prospect is using or evaluating this company's product)
- "They offered us [X] — can you match it?" price pressure scenarios
- "We've been a [Company] customer for years" loyalty objections
- Company-specific weaknesses to acknowledge honestly and bridge

---

## Competitive Objections Section

Even when the input isn't a specific company, add a brief competitive objections framework at the end:

**`## Handling Named Competitor Objections`**

Cover the 3 patterns that come up with any competitor:

**Pattern 1 — They already use the competitor**
> "[Script for: 'We're already using [X] and it's working fine.']"

**Pattern 2 — Competitor made a specific promise or offer**
> "[Script for: '[X] said they can do Y for us.']"

**Pattern 3 — Prospect prefers the competitor brand**
> "[Script for: '[X] is the market leader / everyone uses [X].']"

For each: full script + follow-up question + don't say.

---

## Pricing Deep-Dives (always include, even for non-pricing inputs)

Add a compact **`## Pricing Objections Quick Reference`** section at the end with 3-sentence scripts for:
- "That's way more than we budgeted"
- "What's your best price?"
- "Can you match [competitor's price]?"
- "We need a pilot / trial before we commit"
- "The contract length is too long"

These should be tight — 2-3 sentences each, ready to paste into an email or say in the last 5 minutes of a call.

---

## Tone and Voice

The playbook should sound like your best rep on a good day — confident, empathetic, unhurried, and smart. Never desperate. Never defensive. Never dismissive.

Avoid:
- "I totally understand" (hollow filler)
- "Absolutely!" as a sentence opener (corporate-cheerful)
- "Our solution provides..." (product brochure voice)
- "With all due respect..." (argumentative)

Use:
- "A lot of teams we work with told us the same thing initially..."
- "That's a fair point — can I ask you something about that?"
- "I'd rather give you a straight answer than a sales answer..."
- "The honest version of this is..."

---

## Output File

Save to `OBJECTION-PLAYBOOK.md` in the working directory. Structure:

```markdown
# Sales Objection Playbook: [Topic/Industry or "Universal"]
**Generated:** [date]

---

## How to Use This Playbook
[3-4 sentences on when to use it — live on calls, email follow-ups, pre-call prep]

---

## Part 1 — The 15 Universal Objections
[All 15 blocks]

---

## Part 2 — [Industry/Topic]-Specific Objections
[Deep-dive section]

---

## Part 3 — Competitive Objections
[3 patterns]

---

## Part 4 — Pricing Quick Reference
[5 compact scripts]
```

Keep everything in this one file — salespeople need to Ctrl+F during a live call, not navigate between files.
