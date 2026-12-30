# Skills

A curated collection of reusable AI agent skills for Antigravity, Claude Code, Cursor, Codex, and compatible coding agents.

## Available Skills

| Skill | Description | Demo / Assets |
| --- | --- | --- |
| [`cloudflare-motion-spacing`](./skills/cloudflare-motion-spacing/) | Universal spacing, gap rhythm, and smooth Expo-Out / Spatial-Glide motion design system empirically distilled from live `cloudflare.com` measurements. 100% brand-color agnostic. | [SKILL.md](./skills/cloudflare-motion-spacing/SKILL.md) · [CSS](./skills/cloudflare-motion-spacing/assets/cloudflare-motion-spacing.css) · [Demo](./skills/cloudflare-motion-spacing/demo/index.html) |

## Repository Structure

Each skill lives in its own self-contained folder under `skills/`:

```text
.
├── LICENSE
├── README.md
└── skills/
    └── cloudflare-motion-spacing/
        ├── SKILL.md
        ├── README.md
        ├── assets/
        ├── demo/
        ├── references/
        └── research/
```

## Installation

### Agent Skills CLI (Claude Code, Cursor, Codex & compatible agents)

```bash
# Install all skills or choose interactively
npx skills add imforxy/skills

# Install a specific skill
npx skills add imforxy/skills --skill cloudflare-motion-spacing
```

### Antigravity

Clone this repository and copy any skill folder into your global (`~/.gemini/config/skills/`) or project-local (`.agents/skills/`) skills directory:

```bash
git clone https://github.com/imforxy/skills.git
cp -r skills/skills/cloudflare-motion-spacing ~/.gemini/config/skills/cloudflare-motion-spacing
```

Then invoke it in chat with `/cloudflare-motion-spacing` or describe what you want in natural language.

## License

Licensed under the [Apache License 2.0](./LICENSE).
