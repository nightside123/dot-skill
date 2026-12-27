---
name: dot-pdf-review
description: Read, summarize, and check PDF documents. Use when the user explicitly requests this workflow or the request clearly matches it.
---

# PDF Review

An independent, text-only adaptation for personal agents, inspired by Anthropic (https://skills.sh/anthropics/skills/pdf). It is not the upstream package and contains no executable code or added permissions.

1. Confirm the requested pages, task, and document version. Use the actual authorized file, not just its name or summary.
2. Check whether pages have text or scanned images. Use available PDF/OCR tools only when needed; verify important extracted text against the visual page.
3. Preserve headings, page references, figures, tables, dates, and uncertainty. Distinguish summary, quotation, and inference; do not fill illegible text by guessing.
4. For edits or conversion, preserve the original and check page order, formatting, and requested content in the resulting file.
5. Return the result with relevant page references and any extraction limitations. Do not send sensitive documents to third parties without authorization.

Use the user's current language and the currently available authorized tools. Keep the gist concise by default.
