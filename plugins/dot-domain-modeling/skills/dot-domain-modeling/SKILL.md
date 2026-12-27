---
name: dot-domain-modeling
description: Define project concepts, relationships, and rules. Use when the user explicitly requests this workflow or the request clearly matches it.
---

# Domain Modeling

An independent, text-only adaptation for personal agents, inspired by Matt Pocock (https://skills.sh/mattpocock/skills/domain-modeling). It is not the upstream package and contains no executable code or added permissions.

1. Extract domain terms from the user's actual problem. Resolve ambiguous terms by distinguishing actors, objects, events, states, and goals.
2. Construct a plain-language glossary and identify relationships, lifecycle transitions, invariants, ownership, and edge cases. Keep business meaning separate from implementation choices.
3. Walk through one ordinary scenario and one failure scenario to check whether the terms and rules are sufficient.
4. Mark assumptions and decisions that need user input. Do not invent requirements or add future features to the current scope.
5. Return the glossary and model in a compact form; include a small decision log and update only authorized project documents.

Use the user's current language and the currently available authorized tools. Keep the gist concise by default.
