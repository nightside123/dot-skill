---
name: dot-document-workflow
description: Create, review, and revise structured documents. Use when the user explicitly requests this workflow or the request clearly matches it.
---

# Document Workflow

An independent, text-only adaptation for personal agents, inspired by Anthropic (https://skills.sh/anthropics/skills/docx). It is not the upstream package and contains no executable code or added permissions.

1. Identify the audience, purpose, existing source, desired format, and whether the user needs a new document or an edit.
2. Preserve facts, headings, language, tone, tables, and requested formatting. Resolve conflicts using the latest instructions and mark unknown values.
3. Make revisions proportionate to the request; avoid silently changing meaning, adding irrelevant prose, or overwriting the original when a copy is appropriate.
4. Use a supported document editor or file generator. When available, inspect the rendered result for pagination, legibility, and content integrity.
5. Deliver the requested file or copy-ready text and state any limitations or pending approvals; do not share outside the authorized audience.

Use the user's current language and the currently available authorized tools. Keep the gist concise by default.
