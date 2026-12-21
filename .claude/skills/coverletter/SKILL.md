---
name: coverletter
description: Write a tailored, single-page, 300-400 word LaTeX cover letter matching the resume typography and compiled via build.sh. Grounded strictly in verified facts from jobs/<folder>/resume.tex and master_resume.tex, following CLAUDE.md and humanizer rules. Use when the user runs /coverletter or asks for a cover letter for a job.
---

# /coverletter — Write a tailored cover letter

Write a short, plain-language cover letter matched to the resume's layout and saved to `jobs/<folder>/cover_letter.tex`. Build it to a 1-page PDF with `bash build.sh`.

Follow every hard rule and writing rule in `CLAUDE.md` and apply the full pattern check from `.claude/skills/humanizer/SKILL.md`. Never invent projects, tools, metrics, or stories.

## Step 1 — Pick the job and load sources

1. Ask which folder under `jobs/` to write for (or use the one the user already named).
2. If no job folder exists yet, ask for the company name, role title (and optional job ID), and the job description. Create `jobs/<folder>/` using the same naming convention as `/jobupdate` and save `job_description.txt`.
3. Read:
   - `jobs/<folder>/resume.tex` (primary source for facts, contact details, and matched keywords).
   - `jobs/<folder>/job_description.txt` (if missing, ask the user to paste or point to it).
   - `resume/master/master_resume.tex` only if you need extra verified context for a specific JD priority.
   - `resume/master/cover_letter_template.tex` (exact LaTeX structure and font setup to mirror).
4. If `jobs/<folder>/resume.tex` does not exist yet, tell the user to run `/jobupdate` first (or confirm they want the letter grounded strictly in `master_resume.tex`). Never use the Tony Stark sample data.

## Step 2 — Draft the cover letter (300-400 words)

Write `jobs/<folder>/cover_letter.tex` mirroring the header, font auto-selection, and clean single-column layout in `resume/master/cover_letter_template.tex`. Fill the contact header from `resume.tex` so the resume and cover letter look like a matched pair.

Structure:

1. **Opening (1-2 sentences):** Name the role, company, and the concrete overlap between your background and what the team needs.
2. **Body paragraph 1 (short):** Map 1-2 verified projects or roles from `resume.tex` directly to the JD's top technical or scope priorities. Use exact tools and numbers already on the resume.
3. **Body paragraph 2 (short):** Cover another verified result or area of fit from `resume.tex` (or confirmed extra context from `master_resume.tex`).
4. **Closing (1-2 sentences):** Direct, calm close expressing interest in discussing the role.

Target **300 to 400 words** in the letter body (not counting the header/signature).

## Step 3 — Strict honesty and humanizer pass

Before writing or reporting the file, scan the full letter text:

- **Every claim is verified.** Every project, company, tool, and number appears in `resume.tex` / `master_resume.tex` (or was explicitly confirmed by the user). If the JD highlights a requirement not in the sources, ask instead of claiming it.
- **No AI clichés or filler.** Cut lines like "I am thrilled to apply," "uniquely positioned," "passionate about," "tapestry," "delve," "leverage," "seamless," "robust," and rule-of-three padding.
- **No em dashes, en dashes, or semicolons.** Replace them with periods or commas.
- **Check the banned-word list in `CLAUDE.md`.** Replace every hit.
- **Escape LaTeX special characters** (`%`, `&`, `_`, `#`, `$`).

## Step 4 — Build and enforce 1 page

1. Run `bash build.sh` from the workspace root. It picks up `jobs/<folder>/cover_letter.tex` automatically and prints the page count.
2. Fix any LaTeX compile error and rebuild.
3. Verify `jobs/<folder>/cover_letter.pdf` is **1 page**. If it spills onto page 2, tell the user what pushed it over, propose specific trims, and rebuild after they approve.
4. Report briefly: path to `jobs/<folder>/cover_letter.pdf`, approximate word count, page count, and which resume projects/results you used.
