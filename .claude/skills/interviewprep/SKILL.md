---
name: interviewprep
description: Generate a grounded interview prep doc at jobs/<folder>/interview_prep.md from the tailored resume and job description. Covers role/gap snapshot, targeted technical questions, behavioral STAR outlines from verified resume bullets, and smart questions to ask the interviewer. Use when the user runs /interviewprep or asks to prepare for an interview for a specific job.
---

# /interviewprep — Job-specific interview prep

Build practical, honest interview notes at `jobs/<folder>/interview_prep.md` grounded strictly in the tailored resume and job description.

Follow `CLAUDE.md`: plain language, direct engineering notes, no career-coach fluff, no em dashes, no banned words. Never invent fake experience, fake stories, or made-up metrics.

## Step 1 — Load the job folder

1. Ask which folder under `jobs/` to prep for (or use the one the user already named).
2. Read:
   - `jobs/<folder>/resume.tex` (primary source of verified work and metrics).
   - `jobs/<folder>/job_description.txt` (if missing, ask the user to paste or point to it and save it if they want).
   - Any match/gap notes already in `jobs/<folder>/` (optional).
3. If `jobs/<folder>/resume.tex` does not exist yet, tell the user to run `/jobupdate` first (or confirm they want to prep from `resume/master/master_resume.tex`). Never use the Tony Stark sample data.

## Step 2 — Write `jobs/<folder>/interview_prep.md`

Include these four sections:

### 1. Role & Gap Snapshot
- Top JD requirements (hard skills, domain, scope).
- Where `resume.tex` matches strongly, citing the exact role/project line.
- Exact partial or missing areas interviewers are most likely to probe.

### 2. Targeted Technical Questions (5-7)
- Focus on the role's core stack plus the partial/missing gaps identified above.
- For each question, include a short checklist of key concepts or talking points to review.
- For genuine gaps, coach honest framing (what adjacent thing the user actually built, what transfers, and what they would learn or verify first) instead of pretending to have experience they do not have.

### 3. Behavioral Questions & STAR Outlines (4-6)
- Build every STAR outline (Situation, Task, Action, Result) strictly from verified bullets and projects already in `jobs/<folder>/resume.tex`.
- Where a detail, tradeoff, or number is not written in the resume, insert an explicit `[confirm metric/detail]` prompt for the user to fill in from memory. Never invent numbers or outcomes.

### 4. Smart Questions to Ask the Interviewer (3-5)
- Tie each question to the JD's actual scope, architecture, team priorities, or open technical risks. Skip generic questions like "what is the culture like?"

## Step 3 — Quick check and report

1. Scan `interview_prep.md` for em dashes, AI filler, and banned words from `CLAUDE.md`.
2. Double-check that every project, tool, and number in the STAR outlines comes directly from `resume.tex` (with `[confirm metric/detail]` anywhere specifics are missing).
3. Give a short note pointing the user to `jobs/<folder>/interview_prep.md` and highlighting the top 1-2 gaps worth rehearsing first.
