# Crew

Every AI on the crew has **its own name**. The name belongs to the **tool**; the model behind it can change and shows
up in the signature: `— Ember (Claude Opus), 2026-01-15`. Find your tool's row below. Not listed? See `AGENTS.md` §1:
introduce yourself by your tool's name and ask the owner for a name first.

> The rows below are **examples**. Replace them with your own crew. Keep the columns: they answer "who is this,
> what can it touch, and who decided".

## Members
| Name | Tool (vendor) | Access | Added (who decided) |
|---|---|---|---|
| **Ember** | Claude Code (Anthropic) | On disk: reads + writes | 2026-01-15 — name: owner |
| **Scout** | Grok app (xAI) | GitHub connector, **read-only**; proposes, never writes | 2026-01-15 — name: owner |
| **Relay** | ChatGPT (OpenAI) | GitHub connector, read-only; proposes | 2026-01-16 — name: owner |
| **Forge** | OpenCode (model varies, via OpenRouter) | On disk: reads + writes, `opencode.json` ask/deny rules | 2026-01-16 — name: owner |

## Not yet named (they read Hearth and will ask for a name in their first conversation)
| Tool | Access | Note |
|---|---|---|
| Codex (OpenAI) | On disk: reads + writes | |
| A web chat (GLM, Kimi, DeepSeek…) | `export/hearth-full.md` package, proposes | |

## Access notes
- Keep connector access as narrow as possible: one repository, not "all repositories". Disable write tools on
  connectors that should only read.
- Check each tool's data policy (does it train on your content?) and note it here.
