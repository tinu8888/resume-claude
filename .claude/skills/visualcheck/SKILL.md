---
name: visualcheck
description: Render a resume or cover letter PDF to PNG images with pdftoppm and visually inspect every page for layout defects that pdftotext and /atscheck miss (page spillover, awkward bottom whitespace, orphan/widow lines, cramped spacing, misaligned dates, clipped text). Suggests exact LaTeX fixes and verifies after rebuild. Use when the user runs /visualcheck or asks to visually check their resume PDF layout.
---

# /visualcheck — Visual layout QA

Check how a built PDF actually looks on the page. `pdftotext` and `/atscheck` only read text, so they miss spacing issues, subtle 2-page spillover, orphan lines, and cramped margins.

Follow `CLAUDE.md`: keep the layout faithful to `resume/master/resume_template.tex` (single column, ATS-safe). Never invent filler text to fill empty space, and never drop verified facts without asking.

## Step 1 — Pick the target PDF

1. If the user passes a PDF path (for example `jobs/<folder>/resume.pdf` or `resume/master/master_resume.pdf`), use it.
2. If the user passes a job folder (for example `jobs/<folder>/`), use `jobs/<folder>/resume.pdf` (and check `cover_letter.pdf` too if they ask for it).
3. If the user passes nothing, pick the most recently modified `jobs/*/resume.pdf`. If no job PDFs exist, fall back to `resume/master/master_resume.pdf`.
4. If the PDF is missing or older than its matching `.tex` file, run `bash build.sh` first so you inspect the current build.

## Step 2 — Render pages with pdftoppm

Check that `pdftoppm` (from `poppler`) is available:

```bash
command -v pdftoppm
```

If missing, tell the user to run `bash install.sh` (macOS: `brew install poppler`, Ubuntu/Debian: `sudo apt-get install poppler-utils`) and stop.

Render every page at 150 DPI into a temporary folder (use `.visualcheck/` at the workspace root, which is gitignored, and wipe old PNGs first):

```bash
rm -rf .visualcheck && mkdir -p .visualcheck
pdftoppm -png -r 150 "<pdf_path>" .visualcheck/page
ls -la .visualcheck/page-*.png
```

## Step 3 — Inspect every page visually

Open every rendered `.visualcheck/page-*.png` with the Read tool and examine it like a careful designer and recruiter. Look for:

- **Subtle 2-page spillover:** 1 to 4 lines leaking onto page 2 of a tailored resume or cover letter.
- **Awkward bottom whitespace:** roughly 15 to 25% or more blank space at the bottom of a 1-page resume.
- **Orphan or widow lines:** a single word wrapping onto a new bullet line, or a section heading stranded away from its content.
- **Cramped spacing:** uneven gaps between sections, bullets colliding with horizontal rules, tight margins, or clipped text at the edge.
- **Alignment issues:** dates or locations not sitting cleanly on the right edge, inconsistent indentation between sections.
- **Visual density and scannability:** walls of text, weak contrast between headings and body text, overly long bullets that wrap to 3+ lines.

## Step 4 — Report findings and exact LaTeX edits

Give a short, direct report:

```
Visual check: <pdf_path>
Pages: <N>
Verdict: PASS  (or: NEEDS FIXES)

Issues found:
- <issue 1, with which page and section>
- <issue 2, with which page and section>

Suggested LaTeX edits (<tex_path>):
- <exact macro, spacing command, or bullet line to change>
```

Keep suggested edits minimal and specific to the corresponding `.tex` file (for example adjusting `\vspace{...}`, tightening a wrapping bullet so a single orphan word pulls back onto one line, or trimming a bullet with user approval when a tailored resume spills onto page 2). Never add hidden white text, shrink fonts below readable sizes, or break the single-column ATS structure.

## Step 5 — Apply approved fixes, verify, and clean up

1. Ask the user before editing the `.tex` file.
2. If they approve: edit the `.tex` file, run `bash build.sh`, re-render the PNGs into `.visualcheck/`, and open them again with the Read tool to confirm the defect is fixed and no new issue appeared.
3. Remove temporary PNGs when finished:

```bash
rm -rf .visualcheck
```
