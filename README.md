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
| `ponytail` | Lazy-senior-dev mode: forces the simplest, shortest solution — YAGNI, stdlib first, no unrequested abstractions. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `caveman` | Ultra-compressed communication mode to cut output tokens while keeping technical accuracy. | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) |

## Meine eigenen Skills

| Plugin | Was es macht |
| --- | --- |
| `skill-advisor` | Fragt zu Beginn jeder Sitzung, welcher Skill zur Aufgabe passt, und nutzt ihn erst nach deiner Zustimmung. Siehe unten. |
| `road-trip-planner` | Mehrtägige Roadtrips: geprüfte Fahrzeiten, Google-Maps-Links, Leaflet-HTML-Guide, Packliste, Budget. |

## Weitere installierte Plugins (aus Anthropics offiziellen Katalogen)

| Plugin | Was es macht | Quelle |
| --- | --- | --- |
| `sales` | Calls vorbereiten, Accounts recherchieren, Deals und Pipeline prüfen, Forecast schreiben. | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) |
| `marketing` | Content erstellen, Kampagnen planen, Performance auswerten. | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) |
| `design` | Design-Kritik, Design-Systeme, UX-Texte, Barrierefreiheit, Dev-Handoff. | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) |
| `small-business` | Fertige Abläufe für kleine Unternehmen (Buchhaltung, Lohn, Leads, Content). | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) |
| `cowork-plugin-management` | Eigene Plugins erstellen und anpassen. | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) |
| `pdf-viewer` | PDFs ansehen, markieren, ausfüllen und unterschreiben. | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) |
| `brand-voice` | Markenrichtlinien aus vorhandenem Material ableiten und anwenden (Tribe AI). | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) |
| `figma` | Figma-MCP-Server plus Skills für Design-to-Code, Code-to-Design, FigJam, Slides. | [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) |
| `canva` | Canva-Designs erstellen, bearbeiten, prüfen, für Social Media anpassen. | [canva-sdks/canva-skills](https://github.com/canva-sdks/canva-skills) |
| `frontend-design` | Anthropics Frontend-Design-Skill. | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) |
| `telegram` | Telegram-Kanal für Claude Code. | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) |
| `unity` | Unitys offizielles Plugin für Spieleentwicklung. | [Unity-Technologies/unity-agent-plugin](https://github.com/Unity-Technologies/unity-agent-plugin) |
| `unreal-engine-skills-for-claude-code` | Unreal Editor per MCP steuern. | [EpicGames/unreal-engine-skills-for-claude-code-plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) |
| `meshy-3d-agent` | 3D-Modelle, Texturen, Rigging und 3D-Druck mit Meshy AI. | [meshy-dev/meshy-3d-agent](https://github.com/meshy-dev/meshy-3d-agent) |

## Not installable through this marketplace

A couple of the requested tools don't ship as a native Claude Code plugin (no `.claude-plugin/plugin.json`), so they can't be added via `/plugin install`. Install them directly instead:

- **huashu-design** ([alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design)) — HTML-native design skill. Install with:
  ```
  npx skills add alchaincyf/huashu-design
  ```

- **claude-mem** ([docs.claude-mem.ai](https://docs.claude-mem.ai)) and **claude-security** ([anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)) — names starting with `claude-` are reserved for Anthropic, so a personal marketplace can't list them. Install claude-security from the official catalog: `/plugin install claude-security@claude-plugins-official`.
- **ui-design** (UX Pilot) — installed as a project skill in `.claude/skills/ui-design` of this repo via `npx skills add uxpilot-ai/frontend-design-skill`. Needs the UX Pilot MCP server.
- **law-student** and **social-media-skills** — installed in Claude from the Anthropic plugin directory; no public source repository was found, so install them there.
- **Anthropic's built-in skills** (docx, xlsx, pptx, pdf, canvas-design, skill-creator, …) — come with Claude; the public versions are in `example-skills` above.

## Skill-Berater: bei jeder Sitzung nach dem passenden Skill fragen

Das Plugin `skill-advisor` gibt Claude zu Beginn jeder Sitzung die feste Vorgabe:

1. Vor der ersten Aufgabe die 1–3 passendsten Skills heraussuchen.
2. Per Auswahl-Frage fragen, welcher genutzt werden soll (immer mit Option „Ohne Skill“).
3. Einen Skill erst nach deiner Zustimmung laden. Bei einer neuen, andersartigen Aufgabe erneut fragen.

Aktivieren (einmal pro Rechner, gilt dann für alle Projekte):

```
/plugin marketplace add Flo500/flo_claude_plugins
/plugin install skill-advisor@flo-claude-plugins
```

In diesem Repo gilt die Vorgabe zusätzlich über `CLAUDE.md`, also auch in Cloud-Sitzungen ohne installiertes Plugin.
