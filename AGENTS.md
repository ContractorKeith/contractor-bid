# Repo instructions for Codex and other non-Claude agents

**All repo instructions live in [CLAUDE.md](CLAUDE.md). Read that file in full and follow it.** Where it says "Claude", read it as "you" (the agent working in this repo). Everything else — operating rules, standard pipeline, bid tracker rules, review checklist — applies verbatim regardless of which agent you are.

Do not maintain a separate copy of the instructions here. A single source of truth prevents the two files from drifting apart.

Non-Claude notes:

- The `@~/.claude/rules-python/*.md` import lines at the bottom of CLAUDE.md are Claude Code syntax. If your harness doesn't expand them, read those files directly — they are plain markdown coding/testing/security rules for this Python repo.
- Skill files referenced as `skills/<name>/SKILL.md` are plain markdown — read the SKILL.md and follow it as a prompt, even without a native skill-invocation mechanism.
