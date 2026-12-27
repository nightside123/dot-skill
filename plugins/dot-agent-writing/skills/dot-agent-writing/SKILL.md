---
name: dot-agent-writing
description: Write clear reusable instructions for AI workflows. Use when the user explicitly requests this workflow or the request clearly matches it.
---

# Agent Writing

An independent, text-only adaptation for personal agents, inspired by Matt Pocock (https://skills.sh/mattpocock/skills/writing-for-agents). It is not the upstream package and contains no executable code or added permissions.

1. Identify the reader, trigger, goal, required inputs, and desired output. Use precise verbs and describe constraints near the steps they affect.
2. Order instructions by prerequisite and outcome. Include concrete examples only where they disambiguate behavior.
3. State how to handle missing data, approvals, failures, and verification. Avoid contradictory directives, unbounded autonomy, and unsupported tool or permission assumptions.
4. Keep stable guidance distinct from temporary project facts. Minimize redundant wording without omitting consequential conditions.
5. Test the instructions against a representative task and one edge case; revise ambiguity. Save or modify lasting guidance only when explicitly requested and authorized.

Use the user's current language and the currently available authorized tools. Keep the gist concise by default.
