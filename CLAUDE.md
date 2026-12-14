# CLAUDE.md

This repo is the Mintlify site for docs.retailed.io. The Data API docs now live on the website at `/datasources/docs`; this site is retired once its redirects are applied in Cloudflare.

## Working skills

Four skills from [mattpocock/skills](https://github.com/mattpocock/skills) live in `.claude/skills/`. Read the skill's `SKILL.md` before you use it:

| Situation | Skill |
|---|---|
| Hard bug or slowdown: reproduce, prove the cause, then fix | `diagnosing-bugs` |
| Every fix or feature: failing test first, then the code | `tdd` |
| Long session, or work moving to another agent | `handoff` |
| Writing prompts, skills, routines, AGENTS.md or CLAUDE.md | `writing-for-agents` |

Repo rules on top of them:

- `tdd`: when Guillaume is away, write the seams you test in the PR body and carry on instead of waiting for a confirmation. Its pointer to a `codebase-design` skill is optional; that skill is not vendored.
- `handoff`: it is user-invoked, so open `.claude/skills/handoff/SKILL.md` and follow it yourself when a session gets long. Claude project threads save the doc in `/mnt/project-files/handoffs/`, not the OS temp folder.
