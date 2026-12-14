# Public Skills

Free agent skills from [Deck](https://getdeck.io) for product-led founders.

[Deck](https://getdeck.io) is an AI agent that increases customer lifetime value. It helps product-led teams decide what to build next from real customer evidence — bringing together customer signals, company context, competitor intelligence, and work already in flight — then prioritizes the highest-leverage opportunities, specs them for coding agents, and iterates after release.

Each skill is a folder under `skills/` with a `SKILL.md`. They work with Claude Code, Codex, Cursor and other agents that support the open skills format.

## Skills

| Skill | What it does |
|---|---|
| [score-my-startup](skills/score-my-startup/SKILL.md) | Scores your startup 1-5 on the 9 traits shared by 16 of 2026's fastest-growing startups, finds your weakest one, and gives you the move to steal and one thing to do this week. Every claim is sourced. |
| [ai-first-ideation](skills/ai-first-ideation/SKILL.md) | Generates AI-first product ideas grounded in your real customer evidence — ways AI does the work instead of another dashboard. Each idea gets how it works, outcome vs today, evidence, risks and an effort estimate. |
| [xQc-megacooking](skills/xQc-megacooking/SKILL.md) | Rewrites a normal, polite, or underspecified prompt (`/xQc-megacooking [your prompt]`) into an xQc-style high-leverage prompt that keeps every real requirement and adds his parallelization, sharp scope, vibe, and quality bar. |
| [elon-musk-perspective](skills/elon-musk-perspective/SKILL.md) | Pressure-tests a cost, product or strategy question through Elon Musk's thinking: 5 mental models, 8 decision heuristics and the five-step algorithm, with research before answers. English translation of [elon-musk-skill](https://github.com/alchaincyf/elon-musk-skill) by Huashu (花叔). |
| [biggest-constraint](skills/biggest-constraint/SKILL.md) | Finds the one bottleneck limiting your growth from financial, business and product metrics, then works backwards from the goal to what to stop, what to start and whose time to free up. Built to run weekly. |

## Install

With [skills.sh](https://skills.sh):

```bash
npx skills add getdeck-io/skills --skill score-my-startup
npx skills add getdeck-io/skills --skill ai-first-ideation
npx skills add getdeck-io/skills --skill xQc-megacooking
npx skills add getdeck-io/skills --skill elon-musk-perspective
npx skills add getdeck-io/skills --skill biggest-constraint
```

Or copy a folder from `skills/` into your agent's skills directory (for Claude Code: `~/.claude/skills/`).

Then ask your agent: "Score my startup.", paste customer evidence and ask how AI could fix it, run `/xQc-megacooking` with a normal prompt, ask "What's the idiot index on this?", or ask "What's our biggest constraint?"

---
Built by [Matt Teixeira](https://x.com/matt_teeixeira)

## License

MIT
