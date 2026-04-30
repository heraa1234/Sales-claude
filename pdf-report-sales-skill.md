---
name: pdf-report-sales
description: >
  Generates a professional, visually polished PDF version of a sales pipeline report from a
  SALES-REPORT.md file. The PDF includes color-coded prospect tables, KPI tiles, a stage funnel
  chart, and a clean layout suitable for sharing with sales leadership, investors, or the board.
  Use whenever the user runs /pdf-report-sales, says "export my sales report to PDF", "generate a
  PDF of my pipeline", "make a shareable PDF of the sales report", "I need a PDF version of
  SALES-REPORT.md", or wants to convert any sales pipeline markdown file into a portable document.
  Trigger proactively whenever a SALES-REPORT.md exists in the current directory and the user
  mentions sharing, presenting, or exporting the pipeline.
---

# PDF Report Sales Skill

You generate a professional PDF sales pipeline report using the bundled Python script. The output is a clean, boardroom-ready document that communicates pipeline health at a glance — not a raw markdown file.

## What this skill does

It reads a `SALES-REPORT.md` file (or any markdown pipeline report the user points you to), parses it into structured data, and renders a polished PDF with:

- **Cover banner** — report title and generation date on a dark navy header
- **KPI tiles** — key metrics in a scannable grid (total prospects, pipeline value, win rate, etc.)
- **Prospect pipeline table** — color-coded rows with OQS scores (green ≥75, amber ≥50, red <50), stage, estimated value, and recommendation
- **Stage funnel chart** — horizontal bar chart showing prospect count by pipeline stage
- **Extra sections** — any additional markdown sections (Key Wins, Next Steps, etc.) rendered as formatted text

## Expected input format

The script handles flexible markdown. It looks for these section headers (all optional):

```markdown
# Sales Pipeline Report — [Date or Title]

## Pipeline Summary
- Total Prospects: 14
- Total Pipeline Value: $2.4M
- Weighted Pipeline: $890K
- Average OQS: 62

## Prospect Pipeline
| Company       | Stage       | Score | Est. Value | Recommendation          |
|---------------|-------------|-------|------------|-------------------------|
| Acme Corp     | Proposal    | 78    | $120K      | PURSUE                  |
| Beta Inc      | Discovery   | 55    | $80K       | PURSUE WITH QUAL        |
| Gamma LLC     | Nurture     | 38    | $200K      | NURTURE                 |

## Stage Breakdown
| Stage       | Count |
|-------------|-------|
| Discovery   | 5     |
| Proposal    | 3     |
| Negotiation | 2     |
| Closed Won  | 1     |

## Key Wins This Week
- Signed contract with Delta Co — $95K ARR
- Advanced Epsilon to Proposal stage

## Next Steps
- Follow up with Zeta Corp by Friday
- Schedule demo for Eta Inc
```

The parser is forgiving: it handles extra columns, missing sections, different header names (e.g., "Pipeline Overview" instead of "Pipeline Summary"), and bullet-list KPIs.

## How to run this skill

### Step 1: Check for the input file

Look for `SALES-REPORT.md` in the current working directory (or wherever the user points you). If it doesn't exist, ask the user to provide the file path.

### Step 2: Install reportlab if needed

```bash
pip install reportlab --break-system-packages -q
```

This is fast and silent. Run it before executing the script to avoid import errors.

### Step 3: Run the script

The script lives at `scripts/generate_pdf_report.py` relative to this skill's directory. Use the absolute path:

```bash
python /path/to/pdf-report-sales-skill/scripts/generate_pdf_report.py \
  --input SALES-REPORT.md \
  --output SALES-REPORT-$(date +%Y-%m-%d).pdf
```

Or let the script use its defaults (it will find `SALES-REPORT.md` in the current directory and name the output `SALES-REPORT-YYYY-MM-DD.pdf` automatically):

```bash
python /path/to/pdf-report-sales-skill/scripts/generate_pdf_report.py
```

### Step 4: Confirm and share the output

Tell the user where the PDF was saved and offer to open it or copy it elsewhere. Something like:
> "Your report has been exported to `SALES-REPORT-2026-04-25.pdf` in your current folder. It includes the KPI summary, a color-coded prospect table, and the stage funnel chart."

## Handling edge cases

**No SALES-REPORT.md found:** Ask the user for the file path, or offer to generate a SALES-REPORT.md first from their pipeline data before converting to PDF.

**Malformed or minimal markdown:** The script degrades gracefully — if it can't find a prospect table, it renders whatever sections it can find. A PDF with just a cover page and a text section is still useful.

**reportlab import fails:** The install command above should handle it. If it still fails (unusual environments), explain the dependency requirement and suggest they run `pip install reportlab` manually.

**Custom output location:** If the user wants the PDF in a specific folder (e.g., their Downloads or a shared drive), pass the full path via `--output`.

## Skill path reference

When running the script, you need the absolute path to `scripts/generate_pdf_report.py`. This skill's directory is:

```
/sessions/eager-stoic-archimedes/pdf-report-sales-skill/
```

So the script is at:
```
/sessions/eager-stoic-archimedes/pdf-report-sales-skill/scripts/generate_pdf_report.py
```

In production (installed as a .skill file), the skill's base directory will be provided by the runtime. Use `__file__` resolution if needed:

```python
import os
script_dir = os.path.dirname(os.path.abspath(__file__))
```
