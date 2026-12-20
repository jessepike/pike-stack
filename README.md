# pike-stack

Three portable agent skills for Claude Code, Codex, and any harness that loads `SKILL.md` files. No runtime dependencies, no build step, and no MCP servers required.

Most agent workflows break in the same three places: interfaces come out looking like generic dark-mode dashboards, agents drift off-goal or invent requirements mid-build, and live design discussions drown in hedged walls of text. Each skill here targets one of those failure modes directly.

## Included skills

| Skill | Trigger phrases | What it does |
| --- | --- | --- |
| [`attention-first-uiux`](skills/attention-first-uiux/SKILL.md) | "attention-first", "build a page", "dashboard" | Light-theme UI/UX system split into an 80% reusable CSS/token base and a 20% project accent layer. Enforces calm initial screens, spotlight-and-dim focus, three-level progressive disclosure, and role-specific views. |
| [`intent-alignment`](skills/intent-alignment/SKILL.md) | "intent alignment", "governing intent" | Establishes, checks, or reconciles a compact `intent.md` before planning or coding. Separates outcomes from solutions and requires explicit human acceptance plus an independent AI readiness check before work begins. |
| [`thinking-partner`](skills/thinking-partner/SKILL.md) | "thinking partner", "architecture mode", "critic mode" | Direct collaborative reasoning mode. Puts the conclusion first, commits to one recommendation instead of listing balanced options, writes in plain full sentences, and supports five work modes (`architecture`, `builder`, `executive`, `brainstorm`, `critic`). |

## Repository layout

```text
skills/
  attention-first-uiux/
    SKILL.md
    assets/attention-first-base.css
    assets/design-tokens.json
    references/principles.md
  intent-alignment/
    SKILL.md
    agents/openai.yaml
    assets/governing-intent-template.md
  thinking-partner/
    SKILL.md
```

## Install

Clone the repo and copy all three skills (or whichever ones you want) into your harness skills directory:

```bash
git clone https://github.com/jessepike/pike-stack.git

# Claude Code
cp -R pike-stack/skills/* ~/.claude/skills/

# Codex
cp -R pike-stack/skills/* ~/.codex/skills/

# Shared / Antigravity skills directory
cp -R pike-stack/skills/* ~/.agents/skills/
```

## Customizing without merge pain

Keep these files as a clean baseline and put personal preferences in your own global `CLAUDE.md` or `AGENTS.md`. For `attention-first-uiux`, leave `attention-first-base.css` untouched and override only the project accent tokens (`--accent`, `--accent-hover`, `--accent-soft`, `--accent-border`, `--hero-bg`) in a small `:root` block inside each project.

## Feedback

Take what helps and edit the rest to fit how you work. If one of these breaks down on a real project or you spot a tighter pattern, open an issue or send a PR.

## License

[MIT](LICENSE)
