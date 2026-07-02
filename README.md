# to-agents-md

An [Agent Skill](https://agentskills.io) that interviews you to produce a high-quality `AGENTS.md` for your repository — the *constitution* of a Spec-Driven Development (SDD) workflow.

Works with Claude Code, Cursor, Codex, GitHub Copilot, and any agent that supports the Agent Skills specification.

## What it does

Instead of asking an LLM to "write an AGENTS.md" and getting a generic wall of text, this skill:

1. **Extracts before asking** — reads your repo (manifests, CI config, test setup) and any architecture decision docs you provide, then interviews you only about the gaps.
2. **Interviews in thematic blocks** — stack → testing → repo structure → workflow → engineering principles → prohibitions. A few questions at a time, and it pushes back on vague answers ("test things well" is not a testing standard).
3. **Polices scope** — feature descriptions don't belong in a constitution. The skill applies a litmus test and redirects spec material to where it belongs.
4. **Drafts for your review** before writing anything, then generates a concise `AGENTS.md` (~100–200 lines) and, optionally, a one-line `CLAUDE.md` pointing to it.

Supports both **greenfield** (new repo, full interview) and **brownfield** (existing repo, infer first, ask less) modes.

## The core idea

> If a statement is still true after 10 new features ship, it belongs in `AGENTS.md`. If it changes with the next feature, it belongs in a spec.

`AGENTS.md` should be the small, stable set of facts and principles any coding agent loads before touching your code: how to run tests, what the conventions are, what the agent must never do. A constitution polluted with feature descriptions goes stale immediately — and once one line is stale, agents (rightly) stop trusting the whole file.

> **Note:** this makes the skill deliberately opinionated. The broader AGENTS.md ecosystem is more permissive, and plenty of working files mix in feature context. If you prefer that style, this skill will politely argue with you.

## Install

```bash
# skills.sh CLI
npx skills add HiIamZeref/to-agents-md

# or GitHub CLI (v2.90+)
gh skill install HiIamZeref/to-agents-md
```

## Use

Just ask your agent, in any language:

- "Create an AGENTS.md for this repo"
- "Bootstrap this new project for AI-assisted development"
- "Set up a project constitution"

## What's in this repo

```
skills/to-agents-md/   the installable skill (SKILL.md + annotated example)
evals/                 test cases used to validate the skill's behavior
```

## License

MIT
