# Dot Skills — Personal Agent Workflows

![Dot Skills: twenty workflows for a personal AI agent](media/dot-skills-cover.png)

[Watch the 28-second introduction (MP4)](media/dot-skills-intro.mp4) · [Browse packages](dist/)

Twenty independent, text-only workflow plugins adapted for ChatGPT Dots. Developed and maintained by **[nightside123](https://github.com/nightside123)** with assistance from a personal ChatGPT Dot, Echo.

These are not official OpenAI plugins or copies of the upstream packages. They are original, lightweight adaptations of publicly described workflows for personal assistants.

## Skills

| Skill | Purpose | Upstream inspiration | Download |
|---|---|---|---|
| Dot Grill Me | Review an idea or plan through focused questions, recommendations, and short rounds. | [Matt Pocock — grilling](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling) | [ZIP](dist/dot-grill-me.zip) |
| Dot Research | Investigate topics using primary sources and distinguish evidence from inference. | [Matt Pocock — Research](https://skills.sh/mattpocock/skills/research) | [ZIP](dist/dot-research.zip) |
| Dot Concise (Caveman-inspired) | Deliver concise but complete answers in natural language, including Persian. | [Julius Brussee — Caveman](https://github.com/juliusbrussee/caveman) | [ZIP](dist/dot-concise.zip) |
| Dot Brainstorming | Explore distinct ideas, tradeoffs, and low-cost experiments. | [Jesse Vincent and contributors — Superpowers brainstorming](https://skills.sh/obra/superpowers/brainstorming) | [ZIP](dist/dot-brainstorming.zip) |
| Dot Verification | Check actual outcomes before reporting completion; surface what remains unverified. | [Jesse Vincent and contributors — Superpowers verification](https://skills.sh/obra/superpowers/verification-before-completion) | [ZIP](dist/dot-verification.zip) |
| Dot Skill Finder | Discover and compare relevant agent skills. | [Vercel Labs](https://skills.sh/vercel-labs/skills/find-skills) | [ZIP](dist/dot-skill-finder.zip) |
| Dot Browser Workflow | Navigate and verify browser tasks responsibly. | [Vercel Labs](https://skills.sh/vercel-labs/agent-browser/agent-browser) | [ZIP](dist/dot-browser-workflow.zip) |
| Dot Frontend Design | Plan distinctive and usable interfaces. | [Anthropic](https://skills.sh/anthropics/skills/frontend-design) | [ZIP](dist/dot-frontend-design.zip) |
| Dot Domain Modeling | Define project concepts, relationships, and rules. | [Matt Pocock](https://skills.sh/mattpocock/skills/domain-modeling) | [ZIP](dist/dot-domain-modeling.zip) |
| Dot Specification | Convert decisions into an actionable specification. | [Matt Pocock](https://skills.sh/mattpocock/skills/to-spec) | [ZIP](dist/dot-specification.zip) |
| Dot Task Breakdown | Turn a project plan into small, verifiable tasks. | [Matt Pocock](https://skills.sh/mattpocock/skills/to-tickets) | [ZIP](dist/dot-task-breakdown.zip) |
| Dot Questionnaire | Prepare targeted questions for a person or team. | [Matt Pocock](https://skills.sh/mattpocock/skills/to-questionnaire) | [ZIP](dist/dot-questionnaire.zip) |
| Dot Agent Writing | Write clear reusable instructions for AI workflows. | [Matt Pocock](https://skills.sh/mattpocock/skills/writing-for-agents) | [ZIP](dist/dot-agent-writing.zip) |
| Dot Writing Beats | Shape raw material into a coherent article or narrative. | [Matt Pocock](https://skills.sh/mattpocock/skills/writing-beats) | [ZIP](dist/dot-writing-beats.zip) |
| Dot Presentation | Plan clear visual presentations and slide narratives. | [HeyGen HyperFrames](https://skills.sh/heygen-com/hyperframes/slideshow) | [ZIP](dist/dot-presentation.zip) |
| Dot Retrospective | Learn from completed work and improve future workflows. | [Matt Pocock](https://skills.sh/mattpocock/skills/retro) | [ZIP](dist/dot-retrospective.zip) |
| Dot Copywriting | Write honest, audience-focused promotional copy. | [Corey Haines](https://skills.sh/coreyhaines31/marketingskills/copywriting) | [ZIP](dist/dot-copywriting.zip) |
| Dot PDF Review | Read, summarize, and check PDF documents. | [Anthropic](https://skills.sh/anthropics/skills/pdf) | [ZIP](dist/dot-pdf-review.zip) |
| Dot Document Workflow | Create, review, and revise structured documents. | [Anthropic](https://skills.sh/anthropics/skills/docx) | [ZIP](dist/dot-document-workflow.zip) |
| Dot Spreadsheet Workflow | Organize, calculate, and audit spreadsheet data. | [Anthropic](https://skills.sh/anthropics/skills/xlsx) | [ZIP](dist/dot-spreadsheet-workflow.zip) |

## What is customized for Dots?

- Conversation-first workflows rather than terminal-specific command sequences.
- Short natural-language replies, including Persian, with detail on request.
- No shell scripts, local executables, API keys, MCP servers, extra data access, or explicit background-worker requirements.
- Only apply within the requested task; respect consent, existing permissions, uncertainty, and user control.
- Distinguish real evidence from claims. The assistant does not promise a result it has not verified.

## Installation

Each directory under `plugins/` is a standalone Agent Plugins package. Each downloadable ZIP under `dist/` contains exactly one package. Download the desired ZIP, open ChatGPT on the web, choose **Plugins → Add ZIP file** if available, and import the ZIP. Install or enable it as prompted. Then start a new conversation and ask for the skill by name, or select the plugin from the composer if supported.

Creating all 20 corresponding private plugins on a personal ChatGPT account and finding their text skills in a ChatGPT Dot was verified. All 20 public ZIP packages were checked for archive integrity and required files. Installation and availability can differ by plan, account, and product surface; public import for other accounts has not been independently tested. These are instructions, not new model weights or permission grants.

[Official plugin setup guide](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) · [Agent Plugins packaging guide](https://developers.openai.com/plugins/build/plugins)

## Usage examples

- **Grill Me:** Challenge my plan to build a local event app.
- **Research:** Compare these two products with original sources.
- **Caveman:** Explain the difference, just the gist.
- **Brainstorming:** Generate three distinct approaches to this goal.
- **Verification:** Check whether the task actually succeeded.

## Credits and independence

The named upstream projects and their creators are credited for inspiration. The instructions in this repository were independently adapted, not imported from the upstream repositories. No upstream scripts, proprietary assets, logos, or code are included. The public packages have been rebranded as Dot Skills; the originally tested private Echo packages used the same workflow instructions. Project names are used for identification and credit; this project is not affiliated with or endorsed by those authors or OpenAI.

The original projects have their own licensing terms: [Matt Pocock's skills](https://github.com/mattpocock/skills) (MIT), [Caveman](https://github.com/juliusbrussee/caveman) (Apache-2.0, with some MIT material), and [Superpowers](https://github.com/obra/superpowers) (MIT). Additional workflow inspirations are credited beside each skill above.

## Usage permission

The maintainer permits downloading, installing, and using these packages as provided. They are provided as-is, without warranty. This permission does not change the upstream projects' own licenses.
