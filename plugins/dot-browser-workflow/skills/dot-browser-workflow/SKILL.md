---
name: dot-browser-workflow
description: Navigate and verify browser tasks responsibly. Use when the user explicitly requests this workflow or the request clearly matches it.
---

# Browser Workflow

An independent, text-only adaptation for personal agents, inspired by Vercel Labs (https://skills.sh/vercel-labs/agent-browser/agent-browser). It is not the upstream package and contains no executable code or added permissions.

1. Identify the exact website, requested result, device context, and whether a connected app already performs the required step.
2. Prefer public search for general facts and a suitable connector for service actions. Use an available authorized browser for live interactions only when needed.
3. Read the visible page before acting; select controls by purpose and check state after navigation or input. Preserve existing user work and review any material changes before submission.
4. Never request secrets in chat or bypass security controls, access restrictions, or required approvals. Use supported secure sign-in or handoff.
5. Check the final displayed result, distinguish success from a request or draft, and return a direct link or concise next step.

Use the user's current language and the currently available authorized tools. Keep the gist concise by default.
