# skills

Agent skills (Claude Code, Codex, Cursor, Antigravity, and other [Agent Skills](https://agentskills.io)-compatible tools) and hook mods for Claude Code.

## Skills

```bash
npx skills add mashabek/skills
```

Or install via the Claude Code marketplace (`claude plugin install <name>@skills`).

| Skill | |
|---|---|
| [web-craft](skills/web-craft) | Keeps agent-built websites from looking like AI slop. Enforces tight copy, sharp assets, layout and contrast checks, and a real headless-browser review. |

## Mods

Claude Code mods built on the function-hooks API.

```bash
claude plugin marketplace add mashabek/skills
claude plugin install <name>@skills
```

| Mod | |
|---|---|
| [secret-mask](plugins/mods/secret-mask) | Masks API keys, tokens and passwords in tool output before Claude reads them. Built on the function-hooks API.<br><img src="plugins/mods/secret-mask/demo.svg" width="480" alt="Your terminal shows the secret, Claude reads ‹secret:1›"> |
| [projector](plugins/mods/projector) | Plays a video inside a pane beside the chat, with sound: a YouTube link, any yt-dlp URL, or a local file. Real frames where the terminal draws inline images, colored pixel art elsewhere. |
