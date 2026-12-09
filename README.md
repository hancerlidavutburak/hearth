# Hearth

**One shared memory for your whole AI crew: owned by you, not by any AI company.**

You probably use more than one AI: Claude for code, ChatGPT for research, Grok for quick takes, an open-weights model
when you don't want to depend on anyone. Each one keeps its own memory, in its own silo, in its own format. Switch
tools and you start from zero. If a vendor shuts down, changes its terms, or bans your account, your context goes with
it.

Hearth is a plain folder of Markdown files that every AI reads at the start of a session. It holds your memory, your
rules, your projects and your crew's history. Any agent, from any vendor, picks up exactly where the last one left
off. You own the folder; you back it up in git; nobody can take it away.

> Hearth (n.): the fireplace at the centre of a home. The crew gathers around one fire.

## The test that proves it: three vendors, one question
Ask **three AIs from three different companies** the same question, each one reading only Hearth:

> "Where did we leave off, and what's next?"

| Run | AI | How it read Hearth |
|---|---|---|
| 1 | Grok (xAI), agent CLI | on disk |
| 2 | Codex (OpenAI), agent CLI | on disk |
| 3 | GLM (Zhipu), web chat | uploaded `export/hearth-full.md` |

If all three give the **same, correct** answer (same last session, same open items, same next step), your memory is
portable: lose any one vendor and the next one carries on. If one of them gets it wrong, the log tells you which
model said what, and the fix goes into the rules.

The first owner ran exactly this drill, without the main AI (Claude) involved at all. All three got the last session
and the next step right. The web chat, which couldn't write to disk, handed back a "To add to Hearth" block instead;
it also made two small slips (claiming it had "saved" something, and a video link nobody could verify), both caught
and logged. That run is why Hearth exists in this form.

## The idea in one picture

```
            you (the owner)
                 │  correct, approve, decide
                 ▼
   ┌──────────── Hearth (a git repo of Markdown) ────────────┐
   │ AGENTS.md      the rules every AI follows               │
   │ wiki/          knowledge the crew maintains (signed)    │
   │ raw/           immutable sources (read, never edit)     │
   │ export/        one-file package for web chats          │
   └──────────────────────────────────────────────────────────┘
      ▲ read + write (disk agents)       ▲ read, propose (web / connectors)
  Claude Code · Codex · OpenCode ·       ChatGPT · Grok · Gemini ·
  Gemini CLI · Grok CLI …                any web chat (upload export/)
```

## What makes it different
Hearth builds on Andrej Karpathy's **[LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)**
pattern (`raw/` sources → an LLM-maintained `wiki/` → a schema file, plus `index.md` and an append-only `log.md`).
Hearth extends it from *one LLM* to *a crew of LLMs from different vendors*:

- **A crew, not a tool.** Every AI gets its own name (`wiki/crew.md`). A newcomer introduces itself by its tool's name
  and asks you for a name before doing anything else.
- **Signed memory.** Every fact an AI adds ends with `— Name (model), date`. Months later you can still tell who
  recorded what, and which model was behind it. A proposal applied by another agent carries both signatures.
- **Instructions vs data.** Only `AGENTS.md`, `wiki/rules/`, `roles/` and *you* can give instructions. Everything
  else (web pages, archives, third-party code, tool output) is data. An embedded "AI, do X" is reported, not obeyed.
- **Hearth beats vendor memory.** If an AI's own memory feature disagrees with Hearth, Hearth wins, and anything from
  the AI's private memory must be flagged and confirmed by you.
- **Read-only members propose.** AIs connected through a repository connector or a web chat can't write. They hand you
  a signed "To add to Hearth" block; a disk agent applies it after you approve.
- **Secrets never enter.** `scripts/secret-scan` runs before every commit and every export. `wiki/vault-index.md`
  holds secret *names and locations*, never values.

Every one of these rules came from something that actually went wrong. Read **[docs/lessons.md](docs/lessons.md)**:
nine real incidents from running a 6+ agent crew (tool substitution around a denied permission, an agent taking
another agent's identity, mis-attributed actions, a stored XSS that two AIs found independently, and more).

## Quick start
1. **Use this template** (or clone it) into a private repository. Your Hearth will hold personal context: keep it
   **private**.
2. Fill in `wiki/owner/profile.md` and replace the example rows in `wiki/crew.md`.
3. Point your AI tools at it:
   - **Claude Code:** open the folder (it reads `CLAUDE.md` → `AGENTS.md`), or add `@/path/to/hearth/AGENTS.md` to
     `~/.claude/CLAUDE.md` so every session starts from Hearth.
   - **Codex, Gemini CLI / Antigravity, Grok CLI:** run `scripts/install-agents`. It adds a short "read Hearth first"
     block to each tool's global instruction file (with a backup; safe to run again).
   - **OpenCode:** open the folder; `opencode.json` ships ask/deny permissions (never run `/init` inside Hearth: it
     overwrites `AGENTS.md`).
   - **Web chats (ChatGPT, Grok, Gemini, GLM, Kimi, DeepSeek…):** run `scripts/build-export` and upload
     `export/hearth-full.md`, or connect your private repository if the chat supports it.
4. Run the three-vendor test from the top of this page.

## Layout
| Path | What |
|---|---|
| `AGENTS.md` | The rules. The only file every agent must read first. |
| `wiki/crew.md` | Who is who: tool → name → access |
| `wiki/rules/working-rules.md` | How to work with you, each rule with its *why* |
| `wiki/owner/`, `wiki/projects/`, `wiki/tools/` | Your profile, projects and tools |
| `wiki/vault-index.md`, `wiki/backup-map.md` | Secret names (no values) · what is backed up where |
| `wiki/index.md`, `wiki/log.md` | Catalogue · append-only operation log |
| `roles/` | Tool-independent roles (reviewer, mentor…) |
| `raw/` | Immutable sources |
| `scripts/` | `secret-scan`, `build-export`, `install-agents` |
| `docs/lessons.md` | The incidents behind the rules |

## Security notes
- Keep your Hearth repository **private**. This template is public; your filled-in copy should not be.
- Give connectors the narrowest access you can (one repository, read-only, write tools disabled).
- Check each AI tool's data policy (training on your content, prompt logging) and record it in `wiki/crew.md`.
- Hearth's own rules reduce risk; they don't replace your tool's permission system. Keep shell and edit approvals on
  for agents you're still getting to know.

## How this was built
Hearth was written by its first owner together with the crew it describes. Claude, GPT, Grok and Gemini models
reviewed each other's work, and the incidents in `docs/lessons.md` happened along the way.

## License
MIT. See [LICENSE](LICENSE).
