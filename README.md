# Public Skills

Free agent skills from [Deck](https://getdeck.io) for product-led founders.

Each skill is a folder under `skills/` with a `SKILL.md`. They work with Claude Code, Codex, Cursor and other agents that support the open skills format.

## Skills

| Skill | What it does |
|---|---|
| [score-my-startup](skills/score-my-startup/SKILL.md) | Scores your startup 1-5 on the 9 traits shared by 16 of 2026's fastest-growing startups, finds your weakest one, and gives you the move to steal and one thing to do this week. Every claim is sourced. |

## Install

With [skills.sh](https://skills.sh):

```bash
npx skills add getdeck-io/skills --skill score-my-startup
```

Or copy the `skills/score-my-startup` folder into your agent's skills directory (for Claude Code: `~/.claude/skills/`).

Then ask your agent: "Score my startup."

---
Built by [Matt Teixeira](https://x.com/matt_teeixeira)

## License

MIT
