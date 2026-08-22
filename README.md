# flo_claude_plugins

A personal [Claude Code plugin marketplace](https://code.claude.com/docs/en/discover-plugins) — a curated catalog of skills and plugins, ready to install with one command each.

## Add this marketplace

```
/plugin marketplace add Flo500/flo_claude_plugins
```

Then install anything below with:

```
/plugin install <name>@flo-claude-plugins
```

## Catalog

| Plugin | What it does | Source |
| --- | --- | --- |
| `impeccable` | Design fluency for frontend dev — 23 commands and anti-pattern detection so AI-built UI stops looking generic. | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| `taste-skill` | Frontend design taste skills (brutalist, minimalist, soft, redesign, stitch...) against AI "slop". | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| `superpowers` | Core skills library: TDD, debugging, collaboration patterns, proven dev techniques. | [obra/superpowers](https://github.com/obra/superpowers) |
| `grill-me` | Matt Pocock's 25-skill bundle: grilling/planning interviews, spec/ticket flows, TDD, code review, domain modelling. | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `codex` | Official OpenAI plugin — run Codex from inside Claude Code for reviews, audits, and task delegation. | [openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc) |
| `security-guidance` | Anthropic's official security review plugin: pattern checks on edits, LLM diff review, agentic commit review. | [anthropics/claude-plugins-official](https://code.claude.com/docs/en/security-guidance) |
| `example-skills` | Anthropic's official example Agent Skills bundle, including Skill Creator (interactive skill builder). | [anthropics/skills](https://github.com/anthropics/skills) |
| `firecrawl` | Turn any website into clean, LLM-ready markdown or structured data; scrape, crawl, search. | [firecrawl.dev](https://firecrawl.dev) |
| `playwright` | Browser automation and end-to-end testing MCP server by Microsoft. | [playwright.dev](https://playwright.dev) |
| `hyperframes` | HeyGen's HyperFrames — write HTML, render video, with animation/caption/voiceover support. | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) |
| `claude-mem` | Persistent memory across sessions — compresses session activity and re-injects relevant context later. | [docs.claude-mem.ai](https://docs.claude-mem.ai) |
| `ponytail` | Lazy-senior-dev mode: forces the simplest, shortest solution — YAGNI, stdlib first, no unrequested abstractions. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `caveman` | Ultra-compressed communication mode to cut output tokens while keeping technical accuracy. | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) |

## Not installable through this marketplace

A couple of the requested tools don't ship as a native Claude Code plugin (no `.claude-plugin/plugin.json`), so they can't be added via `/plugin install`. Install them directly instead:

- **huashu-design** ([alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design)) — HTML-native design skill. Install with:
  ```
  npx skills add alchaincyf/huashu-design
  ```
