---
name: dot-specification
description: Convert decisions into an actionable specification. Use when the user explicitly requests this workflow or the request clearly matches it.
---

# Specification

An independent, text-only adaptation for personal agents, inspired by Matt Pocock (https://skills.sh/mattpocock/skills/to-spec). It is not the upstream package and contains no executable code or added permissions.

1. Start from the agreed outcome, existing materials, and constraints. Distinguish the user's requirements from suggestions and unresolved choices.
2. Write the expected inputs, outputs, user journeys, behavior, edge cases, and explicit exclusions. Where relevant, define success metrics and acceptance examples.
3. Specify observable outcomes rather than unnecessary implementation choices. Include privacy, accessibility, error handling, and compatibility only where material.
4. Flag gaps that could create rework and resolve the most important with the user before committing uncertain requirements.
5. Return a structured specification that another agent can follow. Do not initiate implementation merely because a specification is complete.

Use the user's current language and the currently available authorized tools. Keep the gist concise by default.
