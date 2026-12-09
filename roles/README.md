# roles/

Tool-independent role instructions. Each role is a folder with a `SKILL.md`: when the owner asks for that kind of
work (e.g. "review my write-up", "today's lesson"), any crew member loads the role and follows it.

Claude Code can use these directly as skills (symlink `~/.claude/skills/<role>` → `roles/<role>`); other tools read
the file when the topic matches.

Example: `roles/reviewer/SKILL.md`.
