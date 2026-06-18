# Source Files

Use these files as the authoritative starting materials for resume generation in this workspace.

## Core Baseline

- `../../baseline.md`
  Main resume source. It should contain only user-confirmed facts. The repository version is anonymized and should be replaced locally before generating a real resume.

## LaTeX Template

- `../../template/main.tex`
  Editable LaTeX resume source and default PDF template. After generating the role-specific Markdown, transfer the selected content into this template when the user asks for PDF output, template updates, or `main.pdf`.

- `../../template/settings.tex`
  Shared LaTeX packages, fonts, spacing, and color configuration.

- `../../template/main.pdf`
  Local build artifact generated from `main.tex`. Compile with `xelatex -interaction=nonstopmode main.tex` from `../../template`, then copy/rename to the role-specific filename when requested. Do not commit this file if it contains real personal data.

## Outputs

- `../../outputs/`
  Recommended destination for generated Markdown and PDF resumes. Create this directory locally when needed. Generated outputs are intentionally ignored by git.

## Practical Selection Rules

- Prefer the baseline that already matches the target role.
- Only merge content across baselines when it improves fit and does not introduce contradictions.
- If the user asks for "update all resumes", apply the same factual update across all local markdown baselines.
- If a file contains private contact details, photos, or school/company-specific identifiers, keep it local and do not publish it to a public repository.
