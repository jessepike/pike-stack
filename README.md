# pike-stack

Agent skills I use every day, cleaned up so anyone can drop them into Claude Code, Codex, or any agent harness that reads `SKILL.md` files.

## Skills

| Skill | Say | What it does |
| --- | --- | --- |
| `attention-first-uiux` | "attention-first", "build a page", "dashboard" | Light-theme, attention-first design system (80% portable CSS/token base, 20% project accent layer) built for calm arrival, spotlight-and-dim focus, three-level progressive disclosure, and role-based views. |
| `intent-alignment` | "intent alignment", "governing intent" | Establishes, checks, or reconciles a compact `intent.md` before planning or building, with explicit human acceptance and AI readiness gates so agents stop drifting or inventing scope. |
| `thinking-partner` | "thinking partner", "architecture mode", "critic mode" | Direct collaborative reasoning mode: answer first, commit to one recommendation, write in plain full sentences, and stay easy to interrupt across five work modes (`architecture`, `builder`, `executive`, `brainstorm`, `critic`). |

## Install

```bash
git clone https://github.com/jessepike/pike-stack
cp -R pike-stack/skills/* ~/.claude/skills/   # Claude Code
cp -R pike-stack/skills/* ~/.codex/skills/    # Codex
cp -R pike-stack/skills/* ~/.agents/skills/   # Antigravity / shared agent skills
```

Or copy only the skill folders you want. Each skill is self-contained and has no runtime dependencies.

## Make them yours

Treat these as starting points. Keep your personal writing voice or project-specific defaults in your own `CLAUDE.md` or `AGENTS.md`, and keep the 20% visual overrides for `attention-first-uiux` inside each project's CSS so you can pull updates cleanly.

## License

[MIT](LICENSE)
