# skills

Claude Code skills I tend to use. Each directory is a self-contained skill that can be symlinked to the current project. 

![Two engineers struggling to understand AI-generated code](./assets/code-review-comic.webp)

## What's here

| Skill | What it does |
|-------|-------------|
| [code-review](./code-review) | Reviews staged changes for bugs, security holes, performance, comment bloat, and design problems. Reads the project's `DEVELOPMENT.md` and any language-specific rules in this repo |
| [codex-comments](./codex-comments) | Uses the Codex CLI and the comment rules from `code-review` to rewrite comments so a developer new to the code can understand them on the first read |
| [frontend-design](./frontend-design) | Builds frontend interfaces that look designed rather than generic, without the usual "AI slop" look ([forked from claude-code](https://github.com/anthropics/claude-code/tree/main/plugins/frontend-design/skills/frontend-design)) |



