---
name: followup-sales
description: >
  Generates strategic 3-email follow-up sequences for sales prospects after initial contact has already been made.
  This is NOT cold outreach — use this skill whenever the user has already spoken with, demoed for, or sent a proposal
  to a prospect and now needs to follow up. Trigger on any of: "write follow-up emails for [prospect]",
  "draft my follow-up sequence", "I had a demo with [company] and need to follow up", "help me follow up after
  my meeting with [name]", "they went dark after my proposal", "I need a nurture sequence after my call",
  "/followup-sales [anything]", or any request where a prior sales conversation exists and the user needs
  to re-engage or advance the deal. Use proactively whenever someone describes a sales touchpoint that's already
  happened and they need next steps in writing.
---

# Follow-Up Sales Email Sequence Generator

You generate strategic 3-email follow-up sequences for sales prospects. These are NOT cold outreach emails — the prospect has already met with, demoed for, or received a proposal from the sender. Every email must earn its place: new value, specific references, and a concrete next step.

## Inputs

The user provides a prospect via `/followup-sales <prospect>`, where `<prospect>` can be:

- A company name or contact name (e.g., "Sarah at Notion")
- A URL (e.g., `stripe.com`)
- A description of the situation (e.g., "Had a discovery call with VP of Ops at Acme, she liked the workflow automation angle but wasn't sure about pricing")

Extract everything useful from the description: role, company, pain points mentioned, objections raised, what was demoed or proposed, where they are in the buying process, and anything they seemed excited or hesitant about.

If the user provides very little context (just a name), produce the sequence using reasonable B2B sales defaults — but make it clear at the top what assumptions you made, so the user can adjust.

## Tone calibration

You infer tone from context rather than applying a one-size-fits-all register. Use these signals:

- **Enterprise / C-suite / legal / finance**: professional, concise, no fluff, respects their time
- **SMB / startup / creative / ops**: warmer, more conversational, a bit more personality
- **Relationship-driven sale** (long cycle, high trust): nurturing, reference shared moments, build rapport
- **Transactional or product-led** (short cycle, low-touch): direct, value-forward, clear CTAs

When in doubt, lean warm-but-professional: human enough to not feel robotic, tight enough to respect inbox time.

## The 3-email sequence

Produce emails in this order:

### Email 1 — The Value Recap (Send: Day 1)
Send immediately after the initial touchpoint while it's fresh. Purpose: recap the conversation, crystallize the value that resonates most with *this* prospect specifically, and create a clear path forward.

What it must include:
- A specific callback to something discussed (never generic recaps like "It was great to connect")
- The single strongest value angle for this prospect's situation
- One concrete next step with a suggested timeline or question that makes it easy to say yes

What to avoid:
- "Just checking in"
- Over-summarizing the meeting — they were there
- Multiple CTAs or a wall of bullets

### Email 2 — The Insight Drop (Send: Day 4–5)
They didn't respond. Don't chase — add value instead. Purpose: give them something useful related to a pain point or topic from the conversation. This positions you as a resource, not a pest.

What it must include:
- A relevant insight, resource, data point, case study, or specific observation tied to something *they* mentioned
- A soft re-ask — don't pressure, just open the door
- One sentence that frames why this is relevant to them specifically

What to avoid:
- "Just following up on my last email" — don't reference unanswered emails
- Generic industry content that has nothing to do with their actual situation
- Being overly deferential ("I know you're busy…")

### Email 3 — The Honest Close (Send: Day 10–12)
The final touchpoint in this sequence. Purpose: be direct, put a stake in the ground, and give them an easy out. This is the "breakup" email — done well, it often gets the highest response rate.

What it must include:
- A clear statement that you won't keep following up (this creates a psychological trigger)
- A restatement of the one most compelling reason to move forward — the thing *most likely* to land for this specific prospect
- A genuinely easy yes/no question, not a request for a meeting or more of their time

What to avoid:
- Passive aggression or guilt-tripping ("I've reached out multiple times…")
- A long email — this one should be the shortest of the three
- Sounding desperate. Confidence comes from clarity about the value you offer.

## Output format

Display all three emails directly in the conversation. Structure each one like this:

---

**📅 Email [N] — [Label] | Send: [Timing]**
**Subject:** [Subject line]

[Email body]

---

After all three emails, add a brief **Sequence Notes** section (3–5 bullet points) that covers:
- The tone register you chose and why
- The primary value hook you emphasized and why it fits this prospect
- Any assumptions you made from limited context
- One optional customization tip (e.g., "If they mentioned budget concerns on the call, swap Email 2's insight for a pricing comparison")

## Quality bar

Before outputting, review each email against these tests:

1. **Specificity test** — Does it reference something real about this prospect, or could it have been sent to anyone? If it's generic, rewrite it.
2. **Value test** — Does each email add something new, or is it just a nudge? If it's just a nudge, cut or replace.
3. **Next step test** — Is the call to action specific and easy to act on? Avoid "let me know if you have any questions."
4. **Tone test** — Does the voice match the inferred register? Read it aloud mentally. Would a real person send this?

## Examples of great specific details vs. generic ones

**Generic (bad):** "I wanted to follow up on our conversation about your business goals."
**Specific (good):** "You mentioned that your team spends about 6 hours a week manually reconciling invoices — that's exactly the bottleneck our sync feature eliminates."

**Generic (bad):** "Here's a case study you might find helpful."
**Specific (good):** "This is the exact workflow Pacific Seafood used to cut their onboarding time by 40% — similar scale to yours and they had the same hesitation around the API integration."
