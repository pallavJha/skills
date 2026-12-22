# skills

Claude Code skills I tend to use. Each directory is a self-contained skill that can be symlinked to the current project. 

![Two engineers struggling to understand AI-generated code](./assets/code-review-comic.webp)

| Skill | What it does |
|-------|-------------|
| [code-review](./code-review) | Reviews staged changes for bugs, security issues, performance problems, and code that’s hard to follow. It checks the changes against your project’s `DEVELOPMENT.md` and the rules for each language. |
| [codex-comments](./codex-comments) | Runs Codex to rewrite comments in staged changes or files you name. It splits crowded sentences and keeps details that explain the code, such as when a fallback applies. |
| [frontend-design](./frontend-design) | Builds web pages and components, including their layout, typography, and colors. Forked from the [Claude Code frontend-design skill](https://github.com/anthropics/claude-code/tree/main/plugins/frontend-design/skills/frontend-design). |

![A developer finally understands a comment after reading the code. A colleague suggests trying codex-comments.](./assets/code-comment-breakthrough.webp)
