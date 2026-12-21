# Contributing

Thank you for helping improve `resume-claude`.

## Core principles

1. **Zero Python/Node dependencies.** The workspace relies only on bash, a TeX distribution (`xelatex`), and optional `poppler` (`pdftotext`, `pdfinfo`, and `pdftoppm` for `/visualcheck`). Do not introduce Python, pip, Node, or npm requirements.
2. **Honesty and anti-hallucination rules.** Follow every rule in [`CLAUDE.md`](CLAUDE.md): never invent experience, skills, projects, or metrics; ask when facts are missing; keep tailoring strictly grounded in the master resume.
3. **Single source of truth.** Edit skills only in `.claude/skills/<name>/SKILL.md` and house rules only in `CLAUDE.md`. Codex files (`AGENTS.md`, `.codex/prompts/*.md`) are generated from those sources by `codex-setup.sh` and should not be edited or committed directly.

## Local checks before opening a PR

**Shell syntax and linting:**

```bash
bash -n ./*.sh
shellcheck -S warning ./*.sh
```

**Codex converter (local install + uninstall):**

```bash
bash codex-setup.sh --local
bash codex-setup.sh --local --uninstall
rm -rf AGENTS.md .codex
```

**Environment check and PDF build (requires XeLaTeX):**

```bash
bash setup.sh
bash build.sh
```

If `pdftotext` is installed, verify the sample PDF extracts cleanly:

```bash
pdftotext resume/master/master_resume.pdf - | wc -w
```

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Keep changes focused and note any new LaTeX packages if you touch `resume_template.tex`.
3. Do not commit personal LinkedIn exports, private resumes, or generated `AGENTS.md` / `.codex/` files.
