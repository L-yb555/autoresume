---
name: resume-role-tailor
description: Tailor a resume for a specific role, company, industry, or JD. Use when the user wants JD-based resume Markdown, LaTeX/PDF output, role-specific rewriting, unified file naming, or updates to template/main.tex and template/main.pdf without inventing facts.
---

# Resume Role Tailor

## Overview

Generate role-specific resume versions from the source files in this project.
Select the closest baseline, preserve factual accuracy, and rewrite the summary, project bullets, internship bullets, skills, and ordering to match the target role.

The default deliverables are:

- a role-specific Markdown resume
- an optional compiled LaTeX PDF based on `template/main.tex`

Prefer asking the user to fill [`references/input-template.md`](references/input-template.md) when the request is under-specified.

## Workflow

1. Read the target input first.

If the user provides incomplete requirements, ask them to fill [`references/input-template.md`](references/input-template.md).

Extract:

- role title
- company name or company type
- industry
- seniority
- JD keywords
- output style
- must-emphasize and must-avoid points

2. Read the source files in [`references/source-files.md`](references/source-files.md).

Use the closest existing baseline instead of starting from scratch unless the user explicitly wants a full rewrite.

3. Choose the starting baseline.

- Use the product-oriented baseline for AI PM, product, intelligent interaction, solution, or platform roles.
- Use the screening baseline for concise HR screening, ATS, or keyword-first output.
- Use the general baseline for balanced, fuller, general-purpose output.
- If only `baseline.md` exists, treat it as the authoritative source and rewrite from it.

4. Rewrite only what increases match quality.

Prioritize:

- summary / personal advantages
- project selection and bullet order
- internship bullet order
- skills and keywords
- section ordering
- title wording

Do not change:

- school, degree, dates, or credential facts
- company names and internship dates
- papers, awards, contact information
- metrics or achievements unless they already exist in source files or the user provides them

5. Apply the rewrite rules in [`references/rewrite-rules.md`](references/rewrite-rules.md).

Keep the resume factual, concise, and targeted. Prefer stronger ordering and phrasing over adding unsupported claims.

6. Write the role-specific Markdown output.

Default filename pattern:

- `<candidate-name>_<target-role>.md`

Use the exact target role from the user/JD when it is short and filesystem-safe. If needed, normalize only unsafe filename characters (`\\ / : * ? " < > |`) to `-`; do not translate or embellish the role name.

7. Update the LaTeX resume and compile the PDF when the user asks for PDF output, a complete resume package, or mentions `template/main.pdf`.

Use `../../template/main.tex` as the LaTeX target unless the user provides another path. Preserve the current layout style unless the user asks for visual changes. After editing, run from `../../template`:

```powershell
xelatex -interaction=nonstopmode main.tex
```

Run a second time if LaTeX asks for a rerun. Confirm exit code 0 before saying the PDF is generated.

8. Save/copy the compiled PDF using the same base name as the Markdown output.

Default filename pattern:

- `<candidate-name>_<target-role>.pdf`

If `template/main.pdf` is the compiled artifact, keep it as the working build output and also create the role-named PDF copy in `outputs/` unless the user requests another output directory.

## Input Template

Use this exact collection format when gathering requirements:

- Candidate name
- Role title
- Company name
- JD or key requirements
- Output style
- Must-emphasize points
- Must-avoid points
- Output file name

The ready-to-send template lives in [`references/input-template.md`](references/input-template.md).

## Output Standard

Default to concise Chinese unless the user asks for another language.

- Keep the summary / personal advantages section to 3 to 5 lines.
- Keep bullets concrete and action-oriented.
- Front-load role-relevant keywords in the first half of the resume.
- Produce Markdown first.
- If PDF output is requested, use the Markdown as the content source and place the same facts, ordering, and emphasis into `../../template/main.tex`.

If the role is product-oriented, emphasize:

- AI understanding plus product expression
- user needs
- cross-functional collaboration
- prototype work
- communication and delivery

If the role is technical or research-oriented, emphasize:

- data pipeline
- model experiments
- engineering implementation
- environment setup
- papers or research outputs

If the role is screening-oriented:

- shorten wording
- increase keyword density
- avoid long narrative paragraphs

## Guardrails

- Do not fabricate metrics, tools, responsibilities, or outcomes.
- Do not add experience outside the source files unless the user explicitly provides it.
- Do not overuse generic adjectives.
- Do not produce bloated summaries; compress instead.
- When source files conflict, prefer the most recent user-confirmed source or ask the user only if the conflict materially affects accuracy.
- Do not publish generated resumes containing personal information unless the user explicitly confirms the repository is private or the content is anonymized.

## Markdown to PDF Template

Treat the generated Markdown file as the content source of truth for the final resume package. Do not directly render the Markdown to PDF.

To create the PDF, map the Markdown sections and bullets into the existing LaTeX template:

- Template source: `../../template/main.tex`
- Build output: `../../template/main.pdf`
- Compiler command: `xelatex -interaction=nonstopmode main.tex` from `../../template`

Preserve the current LaTeX layout, spacing, and section style unless the user asks for visual changes. Markdown and LaTeX/PDF must contain the same role-tailored facts, ordering, and emphasis.

## Filename Rules

Default base name: `<candidate-name>_<target-role>`.

Apply the same base name to every generated deliverable:

- Markdown: `<base>.md`
- PDF: `<base>.pdf`
- Keep `template/main.tex` and `template/main.pdf` as editable/build artifacts unless the user explicitly asks to rename or move them.

Examples:

- role `AI产品经理实习生` -> `张三_AI产品经理实习生.md` and `.pdf`
- role `机器人感知算法实习生` -> `张三_机器人感知算法实习生.md` and `.pdf`

## Quick Mapping

- "帮我投 AI 产品经理" -> use a product-oriented rewrite
- "做一个更容易过筛的版本" -> use a concise screening rewrite
- "按这个 JD 重写简历" -> choose the closest baseline, then rewrite summary, selected bullets, and skills around the JD
- "保守一点，不要太花" -> keep the structure stable and only tighten language
- "突出团队协作和推进能力" -> strengthen summary, leadership/collaboration evidence, and product-side bullets

## References

- Source file map: [`references/source-files.md`](references/source-files.md)
- Rewrite rules: [`references/rewrite-rules.md`](references/rewrite-rules.md)
- Input template: [`references/input-template.md`](references/input-template.md)
